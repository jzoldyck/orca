# Orca Enterprise Security Surface Audit

Audit of the `jzoldyck/orca` codebase (branch `enterprise/hardened` target) covering outbound network traffic, external cloud exposure, network socket binding, high-risk local capabilities, and a minimal-diff **Thin Hardened Fork** design using a single `ENTERPRISE_OFFLINE_BUILD` policy flag.

> All file paths and line numbers are verified against the current repository state.

---

## 1. Outbound Traffic

### 1.1 Telemetry (PostHog)
- **Main-process only**: Renderer bundles no PostHog SDK (`src/renderer/src/diagnostics/telemetry/telemetry.ts:2`).
- **Endpoint & transport**: `src/main/telemetry/posthog-transport.ts:93-104` initializes `posthog-node` with `host: 'https://us.i.posthog.com'`, `disableGeoip: true`, and `credentials: 'omit'`.
- **Compile-time & runtime gates**:
  - `electron.vite.config.ts:40-56,229-235` and `src/types/build-constants.d.ts:1-8` inject `ORCA_BUILD_IDENTITY` (`'stable' | 'rc' | null`) and `ORCA_POSTHOG_WRITE_KEY`. Unofficial/contributor builds substitute literal `null`.
  - `src/main/telemetry/client.ts:47` sets `const TELEMETRY_ENABLED = true`; `:50-61` computes `IS_OFFICIAL_BUILD`; `:75-94` (`initTelemetry`) returns early unless `TELEMETRY_ENABLED && IS_OFFICIAL_BUILD && BUILD_IDENTITY !== null && WRITE_KEY !== null`; `:164-174` (`isTelemetryEnabled`) checks both flags and runtime consent.
  - `src/main/telemetry/consent.ts:52-70` (`resolveEnvOverride`) disables transmission when `getActiveManagedPolicy()?.disableTelemetry === true`, `getActiveTeamCapabilities()?.teamPolicy?.disableTelemetry === true`, `DO_NOT_TRACK`, `ORCA_TELEMETRY_DISABLED`, or any CI env var (`CI`, `GITHUB_ACTIONS`, etc.) is set.

### 1.2 Local Stats & GitHub Star-Nag
- **Local stats**: `src/main/stats/collector.ts:17-20,58-61` (`StatsCollector`) aggregates agent spawn counts and durations locally in `<userData>/orca-stats.json` with no direct outbound upload.
- **Star-nag probe**: `src/main/star-nag/service.ts:57-60` listens to `StatsCollector.onAgentStarted` and invokes `checkOrcaStarred()` (`src/main/github/client/fetch/orca-star.ts:5,41-56`), which runs `gh api --include user/starred/stablyai/orca` via the host's `gh` CLI.

### 1.3 Crashpad / Crash-Reporter & Diagnostic Bundle Upload
- **Crashpad minidumps**: `src/main/crash-reporting/capture/crashpad-capture.ts:47-53` calls `crashReporter.start({ uploadToServer: false, ignoreSystemCrashHandler: false, compress: false })`. Minidumps remain local and are never auto-uploaded. Worker-thread crash annotations (`src/main/worker-threads/worker-thread-diagnostics.ts:197-199`, `src/main/worker-threads/reader-request-annotator.ts:31`) attach metadata only to those local dumps.
- **Diagnostic bundle upload (user-initiated)**: `src/main/observability/diagnostic-upload-endpoint.ts:1-30` resolves `ORCA_DIAGNOSTICS_TOKEN_URL` (compile-time define or `process.env.ORCA_DIAGNOSTICS_TOKEN_URL` in unpackaged builds). `src/main/observability/diagnostic-bundle-upload.ts:34-80` (`uploadBundle`) POSTs up to 4 MiB of NDJSON logs to the token endpoint and the returned `upload_url` (validated to match the token endpoint host and HTTPS).

### 1.4 Rollout Flags & Nudge Campaigns
- **Campaign poll**: `src/main/updater/nudges/nudge-campaign.ts:11-26` (`fetchNudge`) calls `net.fetch('https://orca.dev/whats-new/nudge.json')` with a 5s timeout and passes the JSON payload to `recordRolloutPayload(json)`.
- **Rollout flag evaluation**: `src/main/updater/rollout/rollout-flags.ts:18-42,148-160` defines `ROLLOUT_FLAG_NAMES` (e.g., `mac-menu-bar-helper`, `shared-codex-servers`, `journal-stored-output-writes`, `journal-text-tail-writes`, `legacy-journal-delete`) and `resolveRolloutFlag()`, bucketing installs via `SHA-256("${name}:${installId}")` against server-supplied `state` / `percent` / version ranges.

### 1.5 Auto-Updater & Agent CLI Updater
- **App auto-updater**:
  - `src/main/updater/lifecycle/updater-setup.ts:197-199,228-232` gates `electron-updater` on `app.isPackaged` and sets the release feed URL to `https://github.com/stablyai/orca/releases/latest/download`.
  - `src/main/updater/lifecycle/updater-scheduling.ts:19-120` schedules background `autoUpdater.checkForUpdates()` calls, gated by `areBackgroundUpdateChecksEnabled()` and `isTeamUpdatesDisabled()`.
  - `src/main/updater/lifecycle/updater-status.ts:11-34` and `src/main/updater/releases/updater-release-policy.ts:31-40` centralize update policy (`isTeamUpdatesDisabled`, `getEffectiveAutomaticUpdateMode`).
  - Supporting release/changelog fetches: `src/main/updater/releases/updater-changelog.ts:13,28-34` (`https://orca.dev/whats-new/changelog.json`), `src/main/updater/releases/updater-release-builds.ts:32,111,168` (`api.github.com` / `github.com`), `src/main/updater/releases/updater-release-feed-fetch.ts:7` (`releases.atom`), and `src/main/updater/releases/updater-latest-stable-release.ts:12` (`releases/latest`).
- **Agent CLI update checks**:
  - `src/main/agent-cli-update/agent-cli-latest-release.ts:19-21,85,90` fetches latest versions from `https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json`, `https://registry.npmjs.org/...`, `https://api.github.com/repos/...`, and Antigravity's Cloud Run manifest URL.
  - `src/main/agent-cli-update/agent-cli-model-requirements.ts:15` fetches `https://raw.githubusercontent.com/stablyai/orca/main/src/main/agent-cli-update/agent-cli-model-requirements.json`.

---

## 2. External Exposure

| Surface | Primary Files & Lines | Mechanism & Endpoints |
| :--- | :--- | :--- |
| **Remote Pairing** | `src/main/runtime/rpc/server/pairing/mobile-pairing-offer-mint.ts:94-100`<br>`src/main/runtime/rpc/server/pairing/pairing-offer-prerequisites.ts:26-64`<br>`src/main/runtime/rpc/server/runtime-rpc-network-exposure.ts:18-65` | Mints pairing offers/QR codes; `ensureNetworkExposure()` widens a loopback WebSocket server to `0.0.0.0` when pairing over LAN/network. |
| **Mobile Push** | `src/main/runtime/push/push-gateway-origin.ts:3-5`<br>`src/main/runtime/push/push-gateway-client.ts:67-80` | `resolvePushGatewayOrigin` defaults to `https://push.onorca.dev` (override: `ORCA_PUSH_GATEWAY_URL`). `PushGatewayClient` registers devices and sends alert/badge payloads. |
| **Cloud Relay & Auth** | `src/main/orca-profiles/cloud-auth/profile-cloud-auth-config.ts:26-28,40-100`<br>`src/main/runtime/mobile-cloud-relay/relay-network-routes.ts:12-52`<br>`src/main/runtime/mobile-cloud-relay/region-selection/relay-region-preference-reader.ts:6-14` | Auth defaults to `https://login.onorca.dev`; relay director defaults to `https://relay.onorca.dev` (managed devices ignore env overrides). Maintains persistent relay control/data WebSockets and region latency probes. |
| **`skills share`** | `src/cli/skills/skill-sharing.ts:50-77`<br>`src/main/skills/cloud/skill-cloud-auth.ts:13-49`<br>`src/main/skills/cloud/skill-cloud-package-service.ts:37-100` | `SkillCloudService.publish()` uploads skill package archives to `/v1/skill-packages/uploads` on the Artifacts API (`https://share.onorca.dev`) and signed object-storage policy URLs. |
| **Public `artifacts`** | `src/main/artifacts/artifact-cloud-config.ts:3,13-34`<br>`src/main/artifacts/artifact-publisher.ts:77-100` | `PRODUCTION_ARTIFACTS_API_URL = 'https://share.onorca.dev'` (env `ORCA_ARTIFACTS_API_URL` restricted to `onorca.dev`, `orca.dev`, or loopback in dev). `ArtifactPublisher.share()` publishes user artifacts. |
| **Composio & Cloud Webhooks** | `src/main/composio/composio-api.ts:31,66-80`<br>`src/main/composio/composio-events-ingress.ts:15-49`<br>`src/main/webhooks/webhook-cloud-routes.ts:44-95`<br>`src/main/webhooks/webhook-host-service.ts:48-80` | `ComposioApi` calls `https://backend.composio.dev/api/v3.1` with the owner's project key. `WebhookHostService` and `ComposioIngressStore` mint cloud webhooks and dispatch incoming webhook payloads to bot automations. |

---

## 3. Network Binding (`0.0.0.0`, `--bind`, `--refuse-public`)

### 3.1 All `0.0.0.0` Bind Locations
1. **`orca serve` supervisor default**: `src/shared/remote-runtime/serve-supervisor/orcad-serve-argv.ts:39-47` (`orcadServeArgs`) defaults `bindHost = '0.0.0.0'` when `--bind` is omitted.
2. **Runtime RPC WebSocket constant**: `src/main/runtime/rpc/server/runtime-rpc-pairing-types.ts:27` defines `WS_BIND_HOST_ALL_INTERFACES = '0.0.0.0'`.
3. **Initial WebSocket bind resolution**: `src/main/runtime/rpc/server/runtime-rpc-lifecycle.ts:179-191` (`resolveInitialWebSocketBindHost`) returns `WS_BIND_HOST_ALL_INTERFACES` if `exposeNetworkByDefault` is true or any previously connected device has `pairingReach === 'network'`; otherwise it returns `WS_BIND_HOST_LOOPBACK` (`127.0.0.1`).
4. **Dynamic pairing widen**: `src/main/runtime/rpc/server/runtime-rpc-network-exposure.ts:8-10,39-65` (`widenWebSocketBind`) stops the loopback WebSocket transport and restarts it on `WS_BIND_HOST_ALL_INTERFACES` (`0.0.0.0`) when network pairing is initiated (unless `pinnedBindHost` is set).
5. **Transport listener**: `src/main/runtime/rpc/transports/websocket/ws-transport.ts:235` executes `httpServer.listen(port, this.host, ...)`.
6. **Raw `orcad` default**: `src/shared/remote-runtime/orcad-lifecycle/orcad-bind-address.ts:4-5,13-37` (`resolveOrcadBindHost`) defaults standalone `orcad` to `ORCAD_LOOPBACK_BIND_HOST = '127.0.0.1'`, requiring an explicit literal IP via `--bind` (hostnames and scoped IPv6 addresses are rejected).
7. **Other local listeners**: Internal HTTP/SOCKS/IPC servers (e.g., `src/main/orca-profiles/cloud-auth/loopback-callback.ts:62`, `src/main/bots/tool-relay/bot-tool-relay.ts:138`, `src/main/browser/cdp/transport/cdp-ws-proxy.ts:147`, `src/main/daemon/tool-relay-front/daemon-tool-relay-front.ts:115`) bind strictly to `'127.0.0.1'` or Unix domain sockets.

### 3.2 How `--bind` and `--refuse-public` Work
- **CLI Parsing & Validation**:
  - `src/cli/specs/serve.ts:9,32-33`, `src/main/startup/serve-launch/serve-options.ts:115-149`, and `src/main/orcad/serve-startup/orcad-command-arguments.ts:16-25,68-88` parse `--bind <ip>`, `--allow-public`, and `--refuse-public`.
  - `src/shared/remote-runtime/serve-supervisor/serve-option-validation.ts:15-39` rejects combining `--allow-public` with `--refuse-public`, and requires `--bind 0.0.0.0` (or no `--bind`) when `--mobile-pairing` is used.
- **Network Source Admission Policy**:
  - `src/main/runtime/rpc/server/serve-network-source-policy.ts:27-49,82-100` (`resolveServeNetworkSourcePolicy` & `createServeNetworkSourceGuard`) determines whether public IP clients are accepted:
    - Without `--refuse-public`, public IPs are **accepted** if `--allow-public` is passed, `--pairing-address` is a hostname/public IP, a paired device previously connected from a public IP (`allowPublicSources`), or pre-guard ("grandfathered") paired devices exist.
    - With `--refuse-public`, `resolveServeNetworkSourcePolicy` returns `{ kind: 'local-only', forced: true }` at `:35-37`, overriding all grandfathering, remembered sightings, and `--pairing-address` rules.
- **TCP-Level Enforcement**:
  - When policy resolves to `local-only`, `createServeNetworkSourceGuard` instantiates `PublicSourceRefusal` (`src/main/runtime/rpc/transports/websocket/source-admission/ws-network-source-guard.ts:11-39`).
  - `ws-transport.ts:243-250` runs `sourceGuard.admit(socket.remoteAddress)` on every TCP `connection` event **before** HTTP parsing or WebSocket upgrade, destroying any socket from a `public` IP not covered by `OnLinkPrefixes` (localhost, RFC1918/LAN, Tailscale `100.64.0.0/10` / `fd7a:115c:a1e0::/48`, and same-interface prefixes remain permitted).

---

## 4. High-Risk Capabilities

### 4.1 Computer Use
- **Implementation**: `src/main/computer/computer-sidecar.ts:46-80` exposes OS-level GUI automation (`listApps`, `launchApp`, `listWindows`, `getAppState`, `click`, `performSecondaryAction`, `scroll`, `drag`, etc.) through platform accessibility/input providers in a dedicated sidecar process.
- **Policy gate**: `src/main/computer/computer-team-policy.ts:5-12` (`assertTeamAllowsComputerUse`) only blocks Computer Use when cloud `teamCapabilities.flags[ORCA_CLOUD_TEAM_POLICY_FLAGS.computerUse] === false`. Unauthenticated/local profiles have Computer Use enabled by default.

### 4.2 Unsandboxed `plugin install` & Execution
- **Installation**: `src/main/plugins/cli/plugin-cli-install.ts:55-96` and `src/main/plugins/installation/plugin-install.ts:48-76` support installing plugins from `catalog`, arbitrary `git` URLs (using the host's Git credentials), and `local-path` directories.
- **Policy gates**: `src/main/plugins/installation/plugin-team-install-policy.ts:14-38` (`teamAllowsMemberPluginSource` / `assertTeamAllowsUncatalogedPlugin`) only restricts uncataloged/member sources when cloud team policy disables them. `src/main/plugins/development/plugin-dev-folders.ts:51-65` (`assertPluginSystemEnabled`) checks the local `isPluginSystemEnabled()` toggle.
- **Execution without OS sandbox**: `src/main/plugins/workers/parent-process/plugin-host-process.ts:53-62` spawns plugin workers via `child_process.fork(entryPath, [], { env: pluginWorkerEnv(), execArgv: [] })` (`ELECTRON_RUN_AS_NODE`). While parent environment secrets are scrubbed and `execArgv` is cleared, the worker process runs **unsandboxed** with the full filesystem, network, and process privileges of the Orca OS user.

### 4.3 External Connectors
- **Connector Cloud**: `src/main/connector-cloud/connector-origin.ts:5-9` (`DEFAULT_CONNECTOR_ORIGIN = 'https://connector.orca.dev'`, override `ORCA_CONNECTOR_URL`) and `src/main/connector-cloud/connector-cloud.ts:27-100` maintain persistent outbound polling and wake sockets for external integrations (Slack, GitHub, Linear, Google) and dispatch remote triggers/webhooks to local bot automations.
- **Composio**: `src/main/composio/composio-api.ts:31,66-80` (`https://backend.composio.dev/api/v3.1`) proxies third-party SaaS tool actions and webhook subscriptions using the owner's Composio project key.

---

## 5. Recommended Thin Hardened Fork Design (`ENTERPRISE_OFFLINE_BUILD`)

To keep `jzoldyck/orca` (`enterprise/hardened`) trivially rebaseable onto `upstream/main`, avoid deleting upstream subsystems or refactoring call sites. Instead, introduce **one compile-time/runtime flag** (`ENTERPRISE_OFFLINE_BUILD`) and wire 1–3 line guards into upstream's **existing centralized policy seams**.

### 5.1 Build Define & Central Policy Module
1. **`electron.vite.config.ts:40-56,229-235,248,257`** & **`src/types/build-constants.d.ts`** (1 edit block):
   - Define `ENTERPRISE_OFFLINE_BUILD: JSON.stringify(process.env.ENTERPRISE_OFFLINE_BUILD === '1')`.
   - When `ENTERPRISE_OFFLINE_BUILD === '1'`, force `ORCA_BUILD_IDENTITY`, `ORCA_POSTHOG_WRITE_KEY`, and `ORCA_DIAGNOSTICS_TOKEN_URL` to literal `'null'` at build time so no release secrets can ever be bundled.
2. **New file `src/shared/enterprise/offline-policy.ts`** (zero merge conflicts):
   - Export `isEnterpriseOfflineBuild(): boolean` returning `true` when the compile-time `ENTERPRISE_OFFLINE_BUILD` constant is `true` (optionally also checking `process.env.ORCA_ENTERPRISE_OFFLINE === '1'` for unpackaged/CLI verification).

### 5.2 Minimal Insertion Points

| Domain | Exact Insertion Point | Guard Behavior when `isEnterpriseOfflineBuild()` is `true` |
| :--- | :--- | :--- |
| **Telemetry** | `src/main/telemetry/client.ts:92`<br>`src/main/telemetry/consent.ts:53` | Early-return in `initTelemetry()` and return `{ effective: 'disabled', reason: 'orca_disabled' }` in `resolveEnvOverride()`. |
| **Auto-Updater & Nudges** | `src/main/updater/releases/updater-release-policy.ts:31`<br>`src/main/updater/nudges/nudge-campaign.ts:11`<br>`src/main/updater/releases/updater-changelog.ts:28` | `isTeamUpdatesDisabled()` returns `true` (automatically disables background checks, menu checks, and nudges). `fetchNudge()` and `fetchChangelog()` immediately return `null`. |
| **Agent CLI Updates** | `src/main/agent-cli-update/agent-cli-latest-release.ts` | Short-circuit remote registry/GitHub/npm fetches to return `null`. |
| **Cloud Auth & Relay** | `src/main/orca-profiles/cloud-auth/profile-cloud-auth-config.ts:44` | Return `{ configured: false, setupMessage: 'Cloud sign-in is disabled in offline enterprise builds.' }` — disables OAuth, Relay Director, and Connector token minting at the root. |
| **Artifacts & `skills share`** | `src/main/artifacts/artifact-cloud-config.ts:13` | Throw an offline-policy error in `resolveArtifactCloudApiUrl()`, blocking both `ArtifactPublisher` and `SkillCloudService`. |
| **Mobile Push** | `src/main/runtime/push/push-gateway-client.ts` (or `push-dispatcher.ts`) | Short-circuit registration and send calls as no-ops. |
| **Connectors & Composio** | `src/main/connector-cloud/connector-cloud.ts:89`<br>`src/main/composio/composio-api.ts:72` | `ConnectorCloud.connect()` returns immediately; `ComposioApi.call()` throws an offline-policy error. |
| **Network Binding (`0.0.0.0` / `--refuse-public`)** | `src/shared/remote-runtime/serve-supervisor/orcad-serve-argv.ts:42`<br>`src/main/runtime/rpc/server/runtime-rpc-lifecycle.ts:179`<br>`src/main/runtime/rpc/server/runtime-rpc-network-exposure.ts:18`<br>`src/main/runtime/rpc/server/serve-network-source-policy.ts:35` | Default `orcadServeArgs` `bindHost` to `'127.0.0.1'`; force `resolveInitialWebSocketBindHost()` to `WS_BIND_HOST_LOOPBACK`; no-op `ensureNetworkExposure()` unless `pinnedBindHost` is explicitly set; force `resolveServeNetworkSourcePolicy()` to `{ kind: 'local-only', forced: true }` (`--refuse-public`). |
| **Computer Use** | `src/main/computer/computer-team-policy.ts:5` | `assertTeamAllowsComputerUse()` throws `RuntimeClientError('computer_use_disabled', ...)`. |
| **Unsandboxed Plugins** | `src/main/plugins/installation/plugin-team-install-policy.ts:14` | `teamAllowsMemberPluginSource()` returns `false` (blocks `git` and `local-path` plugin installs; optionally gate `assertPluginSystemEnabled()` in `src/main/plugins/development/plugin-dev-folders.ts:51` to disable all plugins). |
