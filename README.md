# opencode-supacode

OpenCode plugin that reports turn completion back to Supacode.

## What it does

When OpenCode runs inside a Supacode-managed terminal, this plugin:

- sends `busy = 1` when the session becomes busy
- sends `busy = 0` when the session becomes idle
- sends a `Stop` notification with the last assistant text on turn completion

If the Supacode environment variables are not present, the plugin becomes a no-op.

## How it works

Supacode injects these environment variables into managed terminals:

- `SUPACODE_SOCKET_PATH`
- `SUPACODE_WORKTREE_ID`
- `SUPACODE_TAB_ID`
- `SUPACODE_SURFACE_ID`

The plugin uses OpenCode's plugin `event` hook to watch:

- `session.status`
- `session.idle`
- `message.part.updated`

It then forwards matching state over Supacode's Unix domain socket.

## Install

Installation is currently manual.

If you want this plugin published to npm for config-based installation, open an issue on this repository.

### Project-local plugin

Create a symlink into your repo's plugin directory:

```bash
mkdir -p .opencode/plugins
ln -s /absolute/path/to/opencode-supacode/index.ts .opencode/plugins/supacode.ts
```

### Global plugin

```bash
mkdir -p ~/.config/opencode/plugins
ln -s /absolute/path/to/opencode-supacode/index.ts ~/.config/opencode/plugins/supacode.ts
```

Restart OpenCode after installing.

## Behavior notes

- Notification delivery is best-effort and intentionally silent on socket failures.
- Assistant text tracking prefers the final assistant message fetched on idle, with streamed text as a fallback.
- Notifications are sent on full turn completion only, matching the existing Supacode agent behavior.

## Development

```bash
npm install
npm run typecheck
```
