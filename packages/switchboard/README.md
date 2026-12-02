# Codex-Compatible Local Switchboard Source

Source snapshot: e5f757d8cdd810bbe625f9660129b6979d054ae2. License: repository AGPL-3.0-or-later.

This component supplies workflow model projection, native tool transport, capability fallback, cache/replay handling and supervised hot deployment for the local Nokiy stack. Codex retains its native thread, Goal, permission and UI ownership.

Typed intake validation rejections return correctable native-tool diagnostics without starting the host or worker. They do not report worker success or grant permissions; execution and identity checks remain in force.

Cross-generation observation preserves the original native handle only with exact dispatch provenance and paired running metadata. It is not an execution or permission grant and never launches a replacement session or replays the command.

Requires Node.js 22.15+ and Python 3.11+ for the host/tests. Install dependencies with `npm ci`. Most tests use offline fixtures. The AGY request-home test uses macOS Security to bind the login keychain. Run that test, `live-test`, `model-list-smoke` or service activation with a separately configured account and authorization.

No installation capability, admission manifest, credentials, runtime state or node_modules is included. config/nokiy-workflows.json is the published workflow topology, not a complete machine installation. On macOS, the Switchboard resolves account-owned configuration, LaunchAgents and runtime state from the current OS account's home directory. Provider helpers and credentials require separate setup. For xAI, set `SWITCHBOARD_GROK_HOME` or `GROK_HOME` to use an existing Grok state directory. The default is `~/.codex-multi/switchboard/runtime/grok`.

The operator-only external-latency diagnostic and tracked compiled Python caches were excluded. Source publication does not authorize a deployment, expose a network listener or modify the signed official App.
