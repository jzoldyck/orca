# Headless `orcad` Server & Web Client Build Guide

This document describes how to build, package, and run the headless Orca server (`orcad`, `ORCA_SERVE_RUNTIME=orcad`) and browser web client (`out/web`) without Electron, X11, or desktop GUI dependencies.

---

## 1. Workspace & Package Structure

The repository uses a `pnpm` workspace defined in `pnpm-workspace.yaml`:

- **Root package (`orca`)**: Main desktop/server/CLI TypeScript sources under `src/main/`, `src/renderer/`, `src/cli/`, and `src/shared/`.
- **Workspace packages (`src/packages/*`)**:
  - `@orca/process-host` (`src/packages/process-host`): Shared process execution helpers required by build scripts and runtime entry points. Built via `pnpm run build:packages` (`config/scripts/workspace-package-build/build-workspace-packages.mjs`).
- **Native modules (`native/`)**:
  - `journal-file-lock` and `provider-exec` (`orca-provider-exec`): C/C++ helpers compiled during `orcad` prebuild generation.
  - `orca-terminal-host` and `orca-sidecar`: Rust crates used only by the standalone Bun-compiled `build:orcad:bun` target.
  - `native/windows-*`: Windows-only workspace packages.
- **Mobile workspace (`mobile/`)**: Intentionally excluded from the root `pnpm-workspace.yaml` (uses its own `mobile/pnpm-lock.yaml` and `node_modules`). `pnpm run build:mobile-web` produces `out/mobile-web/manifest.json`, which `build:orcad` stages into `out/orcad/mobile-web`.

---

## 2. Build Commands (No Electron / No GUI)

### Prerequisites

1. **Node.js**: Major version `24` (pinned runtime for `orcad` packaging is `v24.22.3` in `src/shared/node-runtime/node-runtime-pin.ts`).
2. **pnpm**: `12.18.0` (specified in `package.json` `packageManager`).
3. **Native C++ toolchain** (for `node-pty`, `journal-file-lock`, `orca-provider-exec`):
   - Linux: `python3`, `make`, `g++` (`build-essential`).
4. **Skip Electron binary download** in headless environments:
   ```sh
   export ELECTRON_SKIP_BINARY_DOWNLOAD=1
   ```

### Step-by-Step Build

1. **Install dependencies**:

   ```sh
   ELECTRON_SKIP_BINARY_DOWNLOAD=1 pnpm install --frozen-lockfile
   pnpm -C mobile install --frozen-lockfile
   ```

2. **Build workspace packages**:

   ```sh
   pnpm run build:packages
   ```

3. **Build the web client bundle (`out/web/`)**:

   ```sh
   pnpm run build:web
   ```
   - Runs `build:packages`, `vite build --config vite.web.config.ts`, and `verify-web-build.mjs`.
   - Outputs `out/web/web-index.html`, `out/web/assets/`, `out/web/cmaps/`, `out/web/standard_fonts/`, and `out/web/wasm/`.
   - Uses relative `./` asset paths so the bundle works behind reverse-proxy path prefixes.

4. **Build the mobile web bundle (`out/mobile-web/`)** _(required by `build:orcad`)_:

   ```sh
   pnpm run build:mobile-web
   ```

5. **Build headless `orcad` (`out/orcad/` + `out/runtimes/`)**:

   ```sh
   pnpm run build:orcad
   ```
   - Executes `config/scripts/orcad-distribution/prebuilds/build-orcad-node.mjs` and `build-orcad.mjs`.
   - Compiles patched `node-pty` (`config/patches/node-pty@1.1.0.patch`, N-API 8), `journal-file-lock`, and `orca-provider-exec`, verifying the Linux `glibc >= 2.28` floor.
   - Places the pinned Node `v24.22.3` binary at `out/runtimes/node-<sha256>/node` (sibling to `out/orcad/`).
   - Bundles `out/orcad/index.js` (launcher), `out/orcad/orcad.js` (server), `out/orcad/cli.js`, 27 forked child worker scripts (`ORCAD_CHILD_ENTRY_POINTS`), `@parcel/watcher`, `@vscode/ripgrep-universal`, `agent-browser`, and `out/orcad/mobile-web`.
   - Fails the build if any module in `orcad.js` or its child entries imports `electron`, `electron/*`, or `node:sqlite`, and runs `node out/orcad/orcad.js --orcad-smoke-load-check`.

6. **Optional: Build the standalone CLI (`out/cli/index.js`)**:
   ```sh
   pnpm run build:cli
   ```

### Alternative: Standalone Bun Binary (`build:orcad:bun`)

`pnpm run build:orcad:bun` compiles a single-file executable at `out/orcad-bun/orcad` via `bun build --compile` (Bun `1.3.14` per `config/.bun-version`). In addition to `out/mobile-web/`, this target requires a Rust toolchain (`cargo`) or prebuilt `ORCAD_RUST_BIN_DIR` binaries for `orca-terminal-host` and `orca-sidecar`.

---

## 3. Runtime Dependencies & Environment

### Runtime Requirements

- **Node.js `24`** (`assertOrcadServerRuntime()` rejects Node `< 24`; when launched via `out/orcad/index.js`, the launcher hands off to the pinned `v24.22.3` binary in `../runtimes/node-<sha256>/node`).
- **Linux shared libraries (glibc targets)**: `glibc >= 2.28`, `libstdc++` (`GLIBCXX_3.4.25`), `libutil.so.1`, `libpthread`.
- **No Electron / X11 / DinD**: Headless `orcad` requires zero GUI or display server packages.
- **OMP CLI (`omp`)**: `@oh-my-pi/pi-coding-agent` (`can1357/oh-my-pi`) installed on `PATH` for agent execution.

### Key Environment Variables & CLI Flags

| Variable / Flag            | Purpose                                                                                                                                                                                 |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ORCA_SERVE_RUNTIME=orcad` | Forces `orca serve` CLI to run the headless `orcad` runtime instead of the Electron server.                                                                                             |
| `ORCA_USER_DATA=<dir>`     | Profile, state, logs, and instance lock directory (defaults to `$XDG_DATA_HOME/Orca` or `~/.orca`).                                                                                     |
| `ORCA_INSTANCE_ID=<id>`    | Unique per-pod/VM identifier. When the value changes from the stored identity, `orcad` rotates its pairing identity and clears paired devices so cloned images never share credentials. |
| `--bind <ip>`              | Bind address (defaults to `127.0.0.1`; use `0.0.0.0` in containers behind an ingress/service).                                                                                          |
| `--port <n>`               | WebSocket/HTTP port (`0`–`65535`; defaults to `6768`).                                                                                                                                  |
| `--web-client-root <dir>`  | Directory containing `web-index.html` (e.g., `/opt/orca/web`) to serve the browser client over HTTP.                                                                                    |
| `--refuse-public`          | Refuses connections from public IP addresses even if older pairings or remembered public connections exist (allows loopback, LAN, and Tailscale/RFC1918/CGNAT).                         |
| `--no-pairing`             | Suppresses creating a client pairing offer at startup.                                                                                                                                  |
| `--json`                   | Emits a single readiness JSON line to `stdout` (`runtimeId`, pairing/WS info, and `health`).                                                                                            |

---

## 4. Healthcheck & Readiness Endpoints

`orcad`'s `WebSocketTransport` (`src/main/runtime/rpc/transports/websocket/ws-transport.ts`) runs a single `node:http` + `ws` server on `--port`:

- **No dedicated `/health` or `/healthz` JSON route**: Plain HTTP requests are handled by `static-web-client-handler.ts`:
  - **With `--web-client-root` configured**: `GET /web-index.html`, `GET /`, `GET /index.html` (and `HEAD`) return **`HTTP 200`** (`text/html; charset=utf-8`).
  - **Without `--web-client-root`**: All plain HTTP requests return **`HTTP 404`** (`answerWithoutWebClient`) immediately so callers do not hang.
- **Startup terminal daemon self-test (`--json`)**: `orcad-health.ts` probes the terminal daemon Unix socket (`checkDaemonHealthWithCoverage`) and reports `health.terminalDaemon.selfTest.ok` (`verdict: "healthy"`) in the `--json` readiness payload.
- **Container / Kubernetes probes**:
  - When serving `--web-client-root`: `HTTP GET /web-index.html` on port `6768` expecting `200`.
  - Without `--web-client-root`: TCP socket probe on port `6768`.

---

## 5. Build Verification Status

Verified on `linux-arm64-glibc` (Node `v24.14.1`, `pnpm 12.18.0`, `bun 1.3.14`, `gcc 13.3.0`, `python 3.12.3`, no `cargo`):

| Command                     | Status                             | Observed Output / Notes                                                                                                                                                                                           |
| --------------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pnpm run build:web`        | **Passed**                         | Built `out/web/` (19,250 modules in 6.92s) and passed `verify-web-build.mjs`.                                                                                                                                     |
| `pnpm run build:cli`        | **Passed**                         | Typechecked 5,772 files with 0 errors and verified `out/cli/index.js`.                                                                                                                                            |
| `pnpm run build:orcad`      | **Partial (blocked on `mobile/`)** | Compiled patched `node-pty`, `journal-file-lock`, and `orca-provider-exec` and passed the `glibc 2.28` floor check, then exited at `stageOrcadMobileWebBundle` because `out/mobile-web/manifest.json` was absent. |
| `pnpm run build:mobile-web` | **Prerequisite needed**            | Exited with `mobile/ dependencies are not installed; run pnpm -C mobile install --frozen-lockfile`.                                                                                                               |
| `pnpm run build:orcad:bun`  | **Not run**                        | Requires `cargo` (Rust toolchain) or prebuilt `ORCAD_RUST_BIN_DIR` binaries for `orca-terminal-host` and `orca-sidecar`.                                                                                          |
