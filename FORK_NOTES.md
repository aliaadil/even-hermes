# Fork notes (`aliaadil/even-hermes`)

This fork keeps the original `CocaKova/even-hermes` bridge behaviour while adding compatibility with:

- **Even Terminal 0.20.1** — matches its newer Codex `app-server` JSON schema
  (`initialize`, `account/read`, thread response envelopes, item shapes, notification timestamps,
  approval/clarify server-request params).
- **Hermes Agent v1.0.0+** — uses the dashboard WebSocket (`gateway.mode: "ws"`) with:
  - `session.list` in `stored` scope (with `picker: true`) so history is listed instead of only live sessions
  - `session.resume` without the removed `lazy` parameter
  - valid `session.create` sources (`gui` instead of `even-terminal`)
  - `prompt.submit` with a per-turn `submission_id`
  - `session.interrupt` with `execution_generation` (falling back to the legacy call)
  - transcript messages read from both `text` and `content`

It also defaults `providers.claude` and `providers.codex` to Hermes (`"hermes"`) when configured locally,
and hides Even Terminal's native `hermes` provider so it cannot be selected instead of the bridge
(Hermes is reached through Even Terminal's Codex and Claude provider slots).

## Keeping in sync with upstream

The `upstream` remote points at `https://github.com/CocaKova/even-hermes.git`.
To pull future upstream changes into this fork:

```bash
git fetch upstream
git merge upstream/main
npm test
```

Resolve any conflicts in `src/app-server.js` / `src/translate.js` with the compatibility changes above,
then restart the service:

```bash
systemctl --user restart even-hermes.service
```
