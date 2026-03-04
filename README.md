# openclaw-vibekanban

Embed [vibe-kanban](https://github.com/nichochar/vibe-kanban) as an iframe tab in the [openclaw](https://github.com/openclaw/openclaw) sidebar UI.

## Changes Summary

### Modified Files

| File | Change |
|------|--------|
| `openclaw/ui/src/ui/navigation.ts` | Added `"kanban"` to `Tab` type, `TAB_PATHS`, `iconForTab` (puzzle icon), and new `tools` tab group |
| `openclaw/ui/src/ui/app-render.ts` | Added iframe rendering for kanban tab (`http://localhost:3001`) |
| `openclaw/ui/src/i18n/locales/en.ts` | Added English labels: `nav.tools`, `tabs.kanban`, `subtitles.kanban` |
| `openclaw/ui/src/i18n/locales/zh-CN.ts` | Added Chinese labels: `nav.tools: "工具"`, `tabs.kanban: "看板"` |

### Architecture

```
openclaw UI (Lit, :5173)
  └── sidebar
        ├── Chat
        ├── Control (overview, channels, instances, sessions, usage, cron)
        ├── Agent (agents, skills, nodes)
        ├── Tools (kanban)  ← NEW
        │     └── <iframe src="http://localhost:3001" />
        └── Settings (config, debug, logs)

vibe-kanban (:3001 frontend, :3002 backend)
  └── React app loaded inside the iframe
```

## Prerequisites

- **Node.js** 22+
- **pnpm** (package manager)
- **Rust** toolchain (nightly) + `cargo-watch`

### Install Rust (if not installed)

```bash
# Use proxy if needed
export http_proxy=http://127.0.0.1:1087 https_proxy=http://127.0.0.1:1087

curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
cargo install cargo-watch
```

## Quick Start

### 1. Install dependencies

```bash
# openclaw UI
cd openclaw/ui && pnpm install

# vibe-kanban
cd ../../vibe-kanban && pnpm install
```

### 2. Start vibe-kanban (backend + frontend)

```bash
cd vibe-kanban
pnpm dev
```

This starts:
- Frontend on `http://localhost:3001`
- Backend on `http://localhost:3002`

### 3. Start openclaw UI

```bash
cd openclaw/ui
pnpm dev
```

This starts on `http://localhost:5173`.

### 4. Open in browser

1. Go to `http://localhost:5173`
2. In the sidebar, find the **Tools** group
3. Click **Kanban**
4. vibe-kanban loads inside the iframe

## Port Reference

| Service | Port |
|---------|------|
| openclaw UI (Vite) | 5173 |
| vibe-kanban frontend | 3001 |
| vibe-kanban backend | 3002 |
| vibe-kanban preview proxy | 3003 |
