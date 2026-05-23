# ForgeRun

ForgeRun is a private, one-user deployment dashboard for local Node projects. Upload a project ZIP, let ForgeRun extract it into `projects/`, detect `package.json`, install dependencies, build, start the app on a local port, and stream build/runtime logs back into the dashboard.

This is a local MVP. It is not a public hosting platform yet.

## Features

- Upload project ZIP files
- Extract into managed `projects/` workspaces
- Detect Node projects from `package.json`
- Run install, build, start, stop, restart, and delete actions
- Assign local app ports from `4100-4999`
- Show live-polled build and runtime logs
- Store project metadata in local JSON under `data/`
- Store per-project environment variables locally
- Keep an Ollama provider boundary ready for future local model-backed apps

## Requirements

- Node.js 18 or newer
- npm

Uploaded projects can use `npm`, `yarn`, or `pnpm`, but that package manager must be installed on the host if the uploaded project lockfile requires it.

## Run Locally

```bash
npm install
npm run dev
```

Open the dashboard at:

```text
http://127.0.0.1:5173
```

The API server listens on:

```text
http://127.0.0.1:8787
```

## Production-Style Local Run

```bash
npm run build
npm start
```

Then open:

```text
http://127.0.0.1:8787
```

## Project ZIP Expectations

ForgeRun looks for a `package.json` at the ZIP root, inside a single top-level folder, or within the first few nested folders. The detected project receives these commands:

- Install: `npm install`, `yarn install --non-interactive`, or `pnpm install`
- Build: package script `build`, when present
- Start: package script `start`, or a fallback `server.js`, `index.js`, or `app.js`

At runtime ForgeRun sets:

- `HOST=127.0.0.1`
- `PORT=<assigned local port>`
- `FORGERUN=1`
- `FORGERUN_PORT=<assigned local port>`

## Local Data

ForgeRun writes local state into these folders:

- `projects/` extracted apps
- `uploads/` source ZIP archives
- `logs/` build and runtime logs
- `data/projects.json` project metadata and env values

These paths are ignored by Git. Environment values are stored in local JSON for the MVP; use encrypted storage or an OS secret manager before broadening access.

## Security Boundary

ForgeRun currently runs uploaded project scripts directly on your host with `child_process`. Treat uploaded ZIPs as trusted local code only.

Before multi-user or public use, add Docker or another sandbox, per-project OS users, CPU/memory limits, filesystem isolation, network policy, authentication, audit logging, and secret encryption.

Public URLs are intentionally disabled in this MVP. Keep `FORGERUN_HOST` and `FORGERUN_APP_HOST` bound to `127.0.0.1` unless you have added sandboxing and access control.

## Configuration

Optional environment variables:

```text
FORGERUN_HOST=127.0.0.1
FORGERUN_PORT=8787
FORGERUN_APP_HOST=127.0.0.1
FORGERUN_APP_PORT_START=4100
FORGERUN_APP_PORT_END=4999
FORGERUN_UPLOAD_LIMIT_BYTES=262144000
OLLAMA_HOST=http://127.0.0.1:11434
```

## Future Ollama Support

`server/providers/ollama.js` is a placeholder provider boundary. The next step is to add Ollama health checks, model selection, and app templates that wire local model endpoints into uploaded projects through environment variables.
