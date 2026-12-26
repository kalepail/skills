---
name: agent-browser-webauthn
description: Use agent-browser with Chrome DevTools Protocol virtual WebAuthn authenticators to test passkey, WebAuthn, Stellar smart account, wallet creation, wallet restore, and browser signing flows. Trigger when a browser test must run a passkey or WebAuthn ceremony, or when a task asks for virtual authenticators, Stellar Smart Account Kit browser tests, or agent-browser passkey automation. Do not use for browser flows without a passkey or WebAuthn ceremony—password logins and extension-wallet connects route to agent-browser alone. Do not use to write or review passkey or WebAuthn code when no browser run is requested.
---

# Agent Browser WebAuthn

Use this with `$agent-browser` when a browser test must create or authenticate a passkey. The bundled helper keeps one Chrome CDP WebAuthn virtual authenticator attached while one child command drives the whole UI flow.

## Workflow

1. Start a fresh `agent-browser` session for each full E2E.
2. Open the target page before attaching WebAuthn, so the helper can bind to the active tab's CDP `targetId`.
3. Set `WEBAUTHN_SKILL_DIR` to the absolute path of this skill's directory, the one that contains this `SKILL.md`.
4. Wrap the entire create -> restore -> connect -> reject -> sign driver in one helper invocation. Cleanup removes the authenticator and its credentials when the child exits, so never split ceremonies across helper runs.

```bash
WEBAUTHN_SKILL_DIR="/path/to/agent-browser-webauthn"
SESSION="passkey-e2e-$(date +%s)"
ARTIFACT_DIR="$(mktemp -d)"
unset AGENT_BROWSER_RESTORE AGENT_BROWSER_STATE AGENT_BROWSER_PROFILE
export SESSION WEBAUTHN_EVENTS_FILE="$ARTIFACT_DIR/webauthn.jsonl"
export WEBAUTHN_CONTROL_FILE="$ARTIFACT_DIR/webauthn-control.txt"
: >"$WEBAUTHN_CONTROL_FILE"

# Add --headed only when a desktop display or Xvfb is present (omit on headless Linux CI).
# Pass --ignore-https-errors when using a local self-signed HTTPS mock RPC.
agent-browser --session "$SESSION" --pin-tab open http://localhost:3000

node "$WEBAUTHN_SKILL_DIR/scripts/agent-browser-webauthn-helper.mjs" run \
  --session "$SESSION" --require-credential true --require-assertion true --timeout-ms 300000 -- bash -c '
    set -euo pipefail
    ab() { agent-browser --session "$SESSION" "$@"; }
    wait_ctrl() {
      local directive="$1" count="$2"
      until [ "$(grep -c "\"controlApplied\":\"$directive\"" "$WEBAUTHN_EVENTS_FILE" || true)" -ge "$count" ]; do sleep 0.1; done
    }

    ab find role button click --name "Create passkey" --exact
    ab wait --text "Connected"
    ab reload
    ab find role button click --name "Restore session" --exact
    ab wait --text "Restored"
    ab find role button click --name "Connect passkey" --exact
    ab wait --text "Connected"

    printf "uv:false\n" >"$WEBAUTHN_CONTROL_FILE"
    wait_ctrl "uv:false" 1
    ab find role button click --name "Connect passkey" --exact
    ab wait --text "rejected"
    printf "uv:true\n" >"$WEBAUTHN_CONTROL_FILE"
    wait_ctrl "uv:true" 1
    ab find role button click --name "Sign" --exact
    ab wait --text "Signed"
  '

grep -q '"event":"WebAuthn.credentialAdded"' "$WEBAUTHN_EVENTS_FILE"
grep -q '"event":"WebAuthn.credentialAsserted"' "$WEBAUTHN_EVENTS_FILE"
agent-browser --session "$SESSION" close
```

5. Adapt only the app URL, button names, and result text. Keep ceremony triggers as native `agent-browser click` or `find ... click` commands. Never use evaluated DOM `.click()`. Keep `--exact` on each `find role ... --name` click. Without it, the name match is a case-insensitive substring, so `"Sign"` also matches `"Design"` and `"Sign out"`. The command then clicks one match and reports no error. For `sr-only` radio/switch inputs wrapped in `<label>` elements, click via `find text "<label>" click --exact`.
6. Assert real app output after each operation. For Stellar Smart Account Kit or PasskeyKit, assert a `C...` contract id (or signed XDR / explicit transaction or funding error) and durable UI state rather than relying solely on transient toasts or a visible button click.
7. Require both credential events and inspect the final `WebAuthn.getCredentials` diagnostic. Always pass `--require-credential true` (and `--require-assertion true` when login/signing is tested). Without `--require-credential true`, the helper only warns and exits 0 when no virtual credential was observed.
8. Close the fresh session after smoke tests so virtual authenticators and IndexedDB state do not leak across runs.

## Important Details

- **Target binding & reload:** A reload keeps the same target. The helper resolves the active tab's `targetId` via `agent-browser tab --json` (or explicit `--target-id` / normalized `--url`), avoiding multi-tab trailing-slash misbinds. If a tab or page target is replaced, stop and run the whole flow again from a fresh session. Pass `--pin-tab` on `open` to make commands fail with `tab_gone` when the bound tab closes, instead of driving a different tab.
- **CSS / Astro View Transitions:** After soft navigations using `document.startViewTransition()` (such as Astro `<ClientRouter />`), `wait --text` can resolve while the `::view-transition` layer still intercepts pointer events (`elementsFromPoint` hits `HTML`), silently swallowing clicks on ceremony or submit buttons. Wait for the new URL and `!document.getAnimations().some(a => a.effect?.pseudoElement?.startsWith("::view-transition"))` before clicking.
- **Headless Linux & sandbox:** On displayless Linux hosts without Xvfb, `--headed` crashes Chrome (`Missing X server or $DISPLAY`); run headless directly. If Chrome for Testing fails under Ubuntu AppArmor with `No usable sandbox!`, install Google Chrome stable from Google's apt repository, which an AppArmor profile covers, and set agent-browser's `executablePath` to it. Do not pass `--no-sandbox`. Confirm with `agent-browser open chrome://sandbox`.
- **Localhost & Stellar RPC TLS:** Launch the site on `localhost` or HTTPS. WebAuthn requires a secure context; many passkey and smart-account SDKs reject raw `127.0.0.1` for RP-ID validation. `@stellar/stellar-sdk` `rpc.Server` also rejects `http://localhost` unless `allowHttp: true` is set in app code; for local mock RPC tests, serve the mock RPC over self-signed HTTPS on `localhost` and pass `--ignore-https-errors` to `agent-browser open`.
- **Virtual authenticator defaults:** The helper uses `WebAuthn.enable({enableUI:false})` and a CTAP2 internal authenticator with resident keys, user verification, and automatic presence. Run the helper with `help` to see the flags that override these defaults.
- **Diagnostics:** Setup diagnostics include the target id and authenticator id. Credential events, target detachments, and redacted `WebAuthn.getCredentials` output go to stderr or `WEBAUTHN_EVENTS_FILE` as JSONL; private key material is never logged.
- **Rejection testing (`WEBAUTHN_CONTROL_FILE`):** Write `uv:false` / `uv:true` (or `presence:false` / `presence:true` when an RP sets `userVerification: "discouraged"`) to `WEBAUTHN_CONTROL_FILE`. Optional tags (`uv:false #step4`) and `controlSeq` prevent stale matches when toggling more than once in one run; always wait for the Nth matching `controlApplied` event (or unique `controlTag`) before clicking. Unrecognized lines log `controlIgnored` instead of hanging silently.
- **Timeouts & remote CDP safety:** Setup, CDP calls, and the wrapped command have a 120-second timeout by default (`--timeout-ms` overrides). Remote CDP URLs are rejected unless `--allow-remote-cdp true` is passed deliberately, and only `ws://` / `wss://` URLs are accepted.
- **Clean session isolation:** Do not pass `--profile`, `--state`, or `--restore`. Unset `AGENT_BROWSER_RESTORE`, `AGENT_BROWSER_STATE`, and `AGENT_BROWSER_PROFILE`. These load old cookies, storage, or passkey state, so a pass no longer proves a fresh ceremony. If a session has stale passkey or IndexedDB state, close it. Do not try to repair it in place.
- **No secrets:** Do not put secrets in command arguments or page text assertions.

## Requirements

- `agent-browser` CLI.
- `$agent-browser` skill is recommended for current CLI workflow guidance but is not bundled automatically.
- Node.js 22 or newer, for the built-in `WebSocket` client used by the helper.

## Script

- `scripts/agent-browser-webauthn-helper.mjs` - wrap any command while a virtual authenticator is attached to the session.
- `scripts/agent-browser-webauthn-helper.test.mjs` - dependency-free CLI safety checks. After you change the helper, run `node "$WEBAUTHN_SKILL_DIR/scripts/agent-browser-webauthn-helper.test.mjs"`. The checks do not start a browser. Prove a helper change with one live run of the workflow recipe against a local passkey page.
