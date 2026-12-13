# Changelog

All notable changes to the Distinct VS Code extension are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).


## [0.12.10] - 2026-12-13

### Added

- **Send feedback** can attach logs, extension state, an image, or a file, and includes a **Bad completion** type.
- **Settings** includes an **AI service** section.

### Changed

- **Local services** check health every 30 seconds. Routine MCP health probes no longer fill the logs.
- **Settings** fields pinned by the environment show a lock and cannot be edited.
- **ORDER BY** completions work after **UNION**, **INTERSECT**, and **EXCEPT**.
- **Quoted table paths** (for example `` `project.dataset.` ``) list that dataset’s tables, and a typed prefix narrows them.
- **WINDOW** definitions complete columns the same way **OVER** does.
- **INSERT** column lists offer the target table’s columns.
- **CREATE TABLE ... AS** keeps the new table’s columns available in the next statement.
- Nested queries in **UPDATE** and **DELETE** complete the inner query’s columns first.
- A typed prefix such as `or` or `use` still matches names. A finished keyword such as `SELECT` or `FROM` followed by a space does not.
- Updated **bigquery-sql-completion** to **0.4.3** for the bundled SQL language server.

### Fixed

- **Schema sync** that hangs, is cancelled, or is still running after a restart shows **Schema sync stopped** (“Schema sync stopped. Run it again.”) in Schema Explorer and Table Info instead of staying in progress. The banner names the table. Starting another sync stops the one already running. A warehouse failure still shows as **Schema sync failed**.

## [0.12.9] - 2026-12-06

### Added

- **Column hover** in SQL editors shows the warehouse column description, data type, and categorical sample values when schema metadata is available.

### Changed

- **HAVING** completions now offer aliases from the query **SELECT** list.
- **JSON path** completion no longer suggests unrelated columns or functions when the cursor is on a JSON dot or `JSON_EXTRACT` path segment.
- Updated **bigquery-sql-completion** to **0.4.1** for the bundled SQL language server.

## [0.12.8] - 2026-12-06

### Changed

- Updated **bigquery-sql-completion** to **0.4.0** for the bundled SQL language server (completion engine and schema sync).

## [0.12.7] - 2026-12-06

### Changed

- **Sign-in is removed.** Local use has no account.
- **AI models** are two settings: `distinct.ai.textModel` and `distinct.ai.embeddingModel`.
- **Workspace file-search settings** are removed.
- **Team/hosted settings and MCP** are removed; the extension is local-install only with a single local MCP server.

### Fixed

- **Extension startup tests** pass again after activation and view-handler refactors.

## [0.12.6] - 2026-12-03

### Fixed

- **MCP BigQuery queries**: after you refresh Google application default credentials on the host, MCP `run_query` and dry-run pick up the new credentials without a manual restart — including one-time retry on credential errors, cache bust when the ADC file changes, and recreating `distinct-mcp` when the host ADC revision changes.

## [0.12.5] - 2026-12-01

### Fixed

- **Table Info**: validation for table-detail data works again with Zod v4, so column metadata loads instead of failing silently.
- **Schema sync**: syncing a table schema creates or updates the project, dataset, and table records first, so schema sync jobs no longer fail on missing relations.
- **Table Info startup**: faster knowledge fetch and fewer redundant auth checks when opening Table Info from Home.

### Changed

- **Webview initialization**: longer init timeout so slow extension host startup is less likely to flash a failure during Table Info and related views.

### Added

- **Developer / QA**: Tier 5 CDP end-to-end coverage for Table Info with a live BigQuery fixture (`npm run e2e:ui:tableinfo:dev`).

## [0.12.4] - 2026-12-01

### Added

- **SQL language service reliability**: completions and related features start more reliably because the SQL LSP is no longer blocked waiting on the context API.

### Fixed

- **Home page startup**: fewer init races so the home view and settings load more consistently on first open.
- **Container runtime logging**: corrected a logging typo in runtime status updates.

### Changed

- **Developer / QA**: expanded autonomous VS Code E2E harness (CDP UI scenarios, Docker forwarding, JSONL extension logs) for faster regression coverage before releases.

## [0.12.3] - 2026-11-30

### Added

- **Container Runtime** and **Container Logs** output channels: CLI resolution, phase transitions, streamed pull/compose stderr, and throttled compose log tails when service state changes.

### Fixed

- **Podman daemon reachability**: the daemon `info` probe no longer treats Podman’s JSON output as unreachable when the template probe fails.
- **Container runtime logging** calls use the dedicated runtime logger (fixes a bad `this._this._log` reference in status updates).

## [0.12.2] - 2026-11-26

### Fixed

- **Container runtime compose probe** uses the same CLI argument layout as runtime commands, so compose version checks no longer pass a double `compose` when probing Podman or custom CLIs.
- **Container CLI path** (`distinct.containerRuntime.cliPath`): when a configured path is rejected, DISTINCT logs the reason to the **Container Runtime** output channel instead of failing silently.

## [0.12.1] - 2026-11-24

### Fixed

- Register **`distinct.containerRuntime.cliPath`** in the Settings UI (restored after the 0.12.0 integration merge dropped the manifest entry).

## [0.12.0] - 2026-11-24

Minor release since **0.11.0**: runtime architecture strikes (shared contracts, `lib/mcp`, snapshot-first Home, centralized service endpoints) plus custom container CLI discovery.

### Added

- **`distinct.containerRuntime.cliPath`**: point DISTINCT at a specific Docker- or Podman-compatible CLI when auto-discovery is not enough.

### Changed

- **Home** and **Local services** status read from the **runtime snapshot** only — one source of truth instead of duplicate Context API polling.
- **MCP tool wiring** uses shared **`lib/mcp`** assets so individual-mode MCP stays aligned with container runtime layout.
- **Local service URLs** (Context API, MCP, SQL language server, AI runtime) come from a single endpoint map in the runtime snapshot.

### Fixed

- **SQL language server** health and completions use one TCP client path; duplicate LSP status checks are removed.
- **AI connection errors** from local services use a consistent, user-facing error shape across the extension UI.

## [0.11.0] - 2026-11-18

### Added

- **Individual MCP in Docker**: local MCP runs as a container with Streamable HTTP, so AI tools stay available without a separate stdio process.
- **AI runtime settings** on Home and in FTUE, with clearer connect-AI and **runtime snapshot** status while local services start.
- **AI service locality**: choose how AI credentials and routing work for local vs team setups.

### Changed

- **Local runtime orchestration**: Context API, MCP, SQL language server, and AI runtime are applied through a single snapshot-driven pipeline instead of ad hoc restarts.
- **AI completions and indexing** use the local **AI runtime** sidecar; legacy in-extension API key paths for those flows are removed.
- **Schema Explorer**, **Table Info**, and **Home** keep **AI accessible** table flags in sync immediately when you toggle them (no waiting on polling).

### Fixed

- **FTUE Connect AI** gating and context-ready flow align with the new runtime snapshot.
- Retired Gemini model defaults updated so connection tests surface actionable errors instead of opaque 404s.

## [0.10.2] - 2026-11-15

### Fixed

- **FTUE Context ready**: after connecting AI and recreating the local Context API with embeddings, the home page shows full runtime status instead of staying in limited mode.
- **FTUE startup**: **Context ready** no longer stays on “waiting”; startup progress dismisses once activation completes.
- **Table Info** and schema webviews: load without blocking on PocketBase realtime; staged startup with clearer handling when initialization is still in progress.

### Changed

- **Query-only FTUE**: simplified finish step when you are not setting up AI context.
- **Schema PocketBase**: smarter readiness checks before mounting schema webviews (container runtime only; host PocketBase binary removed).

## [0.10.1] - 2026-11-14

### Fixed

- **Marketplace package**: republish with the container-based local runtime (Docker Compose). Marketplace 0.10.0 shipped a pre-cutover host bundle; install **0.10.1** or newer for container startup.

## [0.10.0] - 2026-11-14

### Changed

- **Local services** run as version-pinned containers (schema PocketBase, Context API, SQL language server) supervised by Docker Compose instead of host binaries.

## [0.9.7] - 2026-05-28

### Fixed

- **Without sign-in**: datasets and the schema explorer load correctly; table edits and schema sync work when using the extension locally without an account.
- **Optional sign-in**: the local data layer stays stable across auth updates — no unnecessary rebuilds or race conditions when sign-in state changes.

## [0.9.6] - 2026-05-26

### Added

- **Optional sign-in**: use the extension without an account when allowed — run local queries, manage datasets, and use individual mode with data stored on your machine.
- **Send feedback** without signing in, with an optional contact email field when you want a reply.
- **Local MCP** for unsigned individual users (same local server as when signed in to an individual account).

### Changed

- **Signed-out** screen: when sign-in is optional, copy explains that local data and queries need no account; sign-in is presented as unlocking account features.
- **Home** and **Settings** are usable without sign-in when auth is not required; sign-in remains available from the header.
- Extension access follows a remote **access policy** (`extension_auth_required`) instead of always requiring sign-in on launch.

## [0.9.5] - 2026-05-19

### Changed

- Marketplace **README**: **About us** team section uses HTML layout with smaller photos (75px) and LinkedIn links with safe `rel` attributes for consistent marketplace rendering.

## [0.9.3] - 2026-05-19

### Changed

- Marketplace **README**: team photos use sized HTML images so they display at a consistent width in the marketplace listing.

## [0.9.2] - 2026-05-19

### Added

- **Pin tabs** in the data view: pin a result tab so rerunning a query opens a new tab instead of replacing the pinned one.

### Changed

- **Data grid**: smoother column sizing when switching tabs or showing the grid again (layout remeasurement when a panel becomes visible or active).
- **Select all** (Ctrl/Cmd+A) in the data grid: eligibility updates correctly when switching between dock panels.
- Marketplace **README**: **About us** section with team photos and LinkedIn links.

## [0.9.1] - 2026-05-19

### Added

- **Home** page: **Use AI** info box describing the `/distinct` skill and making tables accessible to agents.

### Changed

- **Home** page layout: navigation cards appear first; the **What can I do with DISTINCT?** tips section sits below with a clearer heading and a two-column grid.
- **Home** info boxes: refined styling and hover state; shortcut labels use consistent **Cmd** / **Ctrl** spelling on macOS.
- Marketplace **README** links to [distinct.sh](https://distinct.sh/) for more about the extension.

## [0.9.0] - 2026-05-17

This **minor** bump reflects a more **stable** extension build, released together with a **better website** for Distinct.

### Added

- **Data grid**: **select all** (Ctrl/Cmd+A), clearer **row selection** and copy for full-row selections, smoother **scroll** behavior, and faster row-height updates; **search** within a table's columns in the schema explorer.
- Shortcuts for **AI chat**: add the current table, paste the editor selection, and **fix SQL with the agent** from query errors or table info.

### Changed

- Clearer **signed-out** messaging and small **sign-in** improvements.
- Simpler **Home** extension settings and removal of the in-app **version update banner**.
- Marketplace **README** updated with new screenshots.

## [0.8.10] - 2026-05-15

### Added

- Guided **first-time experience** on the Home page with steps and a progress indicator.
- Option to **open the Home page when the extension starts** (toggle from Home).
- **Refresh datasets** from the settings page.
- **SQL completion settings** on the Home settings page (for example table names with project IDs and backticks), applied to the BigQuery language server.
- **Run** and **copy** actions for queries from the query UI.
- **Copy to clipboard** for knowledge items and for table identifiers in the schema explorer.
- **Table info banner** when refreshing table statistics hits your configured data scan limit, with a quick link to settings.

### Changed

- Updated **bigquery-sql-completion** to **0.3.2** with improved language server integration.
- **Charts** in the extension now use Recharts.
- **Long queries** are supported reliably (large SQL is stored so it is no longer limited by record size).
- **Vertex AI** connections use the **global** location as default if not set to ither location.
- Refined **usage analytics** (telemetry events and fields).
- Visual updates across the extension: colors, icons, search toggle, data view tabs, parameters panel, and schema explorer.
- **Data grid** behavior when tabs have a lot of rows and columns.
- **SQL parameters** panel redesigned for clearer editing.
- Updated the embedded **Distinct** BigQuery skill used by agent integrations.

### Fixed

- **Data view tabs**: warning export filename and sticky headers that are allways visible.

## [0.8.9] - 2026-05-09

### Added

- **Send feedback** from the Home page and from the Schema Explorer Actions panel (`distinct.openFeedback`), including a form for bug reports, feature requests, and general feedback when you're signed in.

## [0.8.8] - 2026-05-09

### Added

- Initial addition of LICENSE file for the VS Code extension.

## [0.8.6] - 2026-05-09

### Added

- Initial addition of README and CHANGELOG files for the VS Code extension as well as the Marketplace listing structure.

## [0.8.5] - 2026-05-09

### Added

- The start of this changelog.