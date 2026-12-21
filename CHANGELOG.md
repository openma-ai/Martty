# Changelog

All notable changes to this project are documented here. The project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.4] - 2026-12-21

### Added

- Composer shows ACP `AvailableCommand.input.hint` as muted ghost text after a
  bare `/command` (or `/command `), and **Tab** or a **right-click** in the
  input well inserts the hint as real text (selected). The slash / `@file`
  menus keep owning Tab while open; Escape hides the ghost without clearing
  the draft.
- `/add-dir <path>` appends a validated extra workspace root and opens a new
  session whose `session/new` carries the extended `additionalDirectories`
  list; the current session keeps its roots. A bare `/add-dir` lists the
  current extra roots. Agents that do not advertise
  `sessionCapabilities.additionalDirectories` are told so instead of
  receiving a request they cannot honor.

### Fixed

- Removed the withdrawn `agoragentic-acp` (`agoragentic-mcp@1.3.0`) entry from
  the bundled ACP Registry snapshot so offline or uncached launches no longer
  offer it (#182).
- Profile runner (`dsh --profile martty`) now resolves launcher `appExit` via
  Cordis 4.2's `Symbol.for('cordis.root')` / `ctx.get('appExit')` without
  reading uninjected `ctx.root`, fixing clean exit crashes under
  `@deepseek-ai/dsh >= 0.3.0-rc.4`.
- Non-DSH harnesses (e.g. pi via `@openma/pi-acp`) no longer show DSH-only
  status chips (`· standard · Workspace Write`): the preset / permission
  chips render only when the harness actually reports them (demo mode keeps
  its stock defaults). npx / npm stderr chatter (`npm warn exec … will be
  installed`, `npm warn deprecated …`) no longer leaks into the input dock;
  a first install shows a transient `Installing <pkg> <ver>…` status that
  clears once the agent answers (#170).
- Session tabs with untitled sessions now middle-ellipsize ids, so
  `session-1` and `session-2` stay distinguishable instead of both collapsing
  to `session-`. A still-running close confirmation hides the workspace/branch
  chip while armed so the full instruction fits the composer cap (#155).
- ACP sign-in: choosing a different auth method while another sign-in is
  pending now cancels the in-flight flow (including a hung OAuth request) and
  opens the chosen method's UI, instead of silently doing nothing. Composer
  text stays a draft while sign-in is pending and is never queued as a prompt;
  Esc cancels a pending sign-in. The auth picker starts on the first method
  (#168).

## [0.3.3] - 2026-10-17

### Compatibility

- Supported `@deepseek-ai/dsh` is now a floor, `>=0.1.7-rc.2`, declared as
  `engines.dsh` (read by dsh's plugin compatibility check); the exact-version
  `dsh.supported` list is gone. Newer dsh releases are attempted; a dsh newer
  than the newest tested (`0.2.1-rc.2`) only warns.
- Bundles `@openma/deepseek-harness-acp` `0.4.39`, which applies the
  same floor and feature-detects dsh 0.2.1's subagent teardown API.

### Added

- `martty --dsh <profile>` (also `npx martty --dsh <profile>`) attaches to the
  global dsh's profile after a version check; below the floor it falls back to
  the bundled harness with a dismissible notice.

### Fixed

- The published package no longer declares a `postinstall` script, so
  `dsh plugin add martty` installs under pnpm's strict build-script policy
  (`ERR_PNPM_IGNORED_BUILDS`). Global-install migration runs at the first
  launch instead; until then a fresh install exposes `martty-cli` only.
- `dsh --profile martty` on dsh 0.2.1 no longer leaves `tui-runner` and
  `tui-host-creator` pending. When the ACP plugin cannot run on the Host, the
  TUI starts and explains why (installed dsh, the floor or missing capability,
  and the options) instead of silent pending entries.

## [0.3.2] - 2026-10-17

### Compatibility

- Bundles `@openma/deepseek-harness-acp` `0.4.38` (stable; compatible range
  `>=0.4.38 <0.5.0`). Supported `@deepseek-ai/dsh`:
  `0.1.7-rc.2 || 0.2.0-rc.1 || 0.2.0-rc.2` (`npm/package.json` `dsh.supported`).
- The Pi entry launches `@openma/pi-acp@latest` (`0.1.8` at release time).

### Known issues

- ACP auth: choosing another method while an agent auth is pending does
  nothing, and a typed key falls into the prompt queue (#168).

### Changed

- Custom ACP agent definitions now live in `~/.oma/config.toml` `[[agents]]`
  rows (`command_override`/`args_override`/`label_override`/`enabled`/`env`),
  the same store Backchat uses, via `@openma/common`
  (`acp-harnesses/custom-agents`). Existing `settings.json` `harnesses[]`
  entries migrate into config.toml on first write and the legacy key is
  stripped; package version pins inside `args` (e.g. `@openma/pi-acp@beta`)
  are kept exactly as written instead of being rewritten to `@latest`.

### Fixed

- The Creator overlay no longer crashes on the bundled DeepSeek Harness
  (`0.2.0-rc.2`) with `ctx.agentPresets.standingKeyFor is not a function`. It
  now takes a scoped preset lease via `acquireScope`, which exists on every
  published `@deepseek-ai/dsh-agent-preset-registry`, and releases it when the
  overlay is disposed.
- The Creator overlay now activates on the bundled runtime: the preset roster
  fills in shortly after the overlay mounts, so `acquireScope` retries briefly
  on `agent-preset/not-found` (bounded by `scopeWaitMs`) instead of failing the
  entry on the first attempt.
- Agent stderr warnings are now visible in the TUI: warning/error lines from
  the spawned agent (e.g. "1 entry did not activate" and its RemoteError) show
  as a notice in the input dock, so a failed bundle entry is no longer silent.
- A failed ACP attach now shows the whole error: the status row keeps only the
  first line (an embedded newline could never render there), the agent stderr
  tail renders wrapped in the transcript instead of being hidden under the
  welcome banner, and `/status` shows the full message in a fenced block.
- `/status` and other client compositor commands now work after a failed ACP
  attach: the attach task no longer exits on a refused `initialize`, so
  diagnostics stay reachable. A prompt submitted in that state is held in the
  queue, and the queue header/tip says the attach failed instead of promising
  "send first"; prompts that do dispatch fail fast with
  `agent is not attached` instead of parking behind the dead peer.
- `/status` shows the dsh runtime the ACP agent actually booted
  (`- dsh · <version> via <source>`), reported by dsh-acp through
  `initialize` `agentCapabilities._meta.dsh.runtime`, so users can tell the
  bundled runtime from an explicit or plugin host.
- An agent that answers `initialize` with a refusal is now treated as
  attached instead of dead: a refusal declaring auth methods offers sign-in
  and holds prompts until `authenticate` settles, a non-auth refusal lets the
  next prompt attempt `session/new` inline, and only transport/process
  failures (the agent never answered) short-circuit prompts with
  `agent is not attached`. The refused attach is its own surface — `/status`
  reports `acp · refused` and the landing row says `initialize refused`; a
  queued prompt on a non-auth refusal is sent so `session/new` retries
  (reaching the inline retry from the real queue, not just directly), and
  the prompt's own Enter releases it — the reattach (initialize, then
  `session/new`, then `session/prompt`) needs no second keypress; while
  sign-in is pending the queue header and the submit tip say "sign-in
  needed" instead of "attach failed", and the refusal renders once — the
  needs-auth block no longer duplicates the attach notice.

### Added

- Declare the `@deepseek-ai/dsh` versions this release supports
  (`0.1.7-rc.2 || 0.2.0-rc.1 || 0.2.0-rc.2`) in `npm/package.json` `dsh.supported`
  and in the README, matching the range the bundled dsh-acp enforces. dsh
  runtime selection and compatibility checking remain entirely dsh-acp's
  job; Martty only displays the result.
- Check releases in CI before npm publish. A pull request lists pull requests
  merged since the previous tag without failing, and a version bump must keep
  the npm package, lockfile, and Cargo versions together. A `v*` tag must
  match those versions (and a README version pin, when one is written) and
  the generated GitHub release notes must name every pull request merged
  since the previous tag. Minor and major bumps need the `release:minor` or
  `release:major` label. `vX.Y.Z-beta.N` stays a prerelease of that core bump.
- Add a native `/fork` command. It appears enabled only when `initialize`
  reports `agentCapabilities.sessionCapabilities.fork` as an object, and it
  sends standard `session/fork` for the whole current session (`cwd` and
  `mcpServers`, aligned with `session/load`, no message id and no `_meta`).
  The new session opens as another tab. A harness command that reuses a
  builtin name, including `/model` and `/session`, stays in the `/` menu
  with the agent name as a prefix and is sent through as a prompt.
- Send repeatable `--add-dir` as standard ACP `additionalDirectories` on
  `session/new`, `session/load`, and `session/resume` only when initialize
  advertises `sessionCapabilities.additionalDirectories`. Agents that do not
  advertise it do not receive the field, and the TUI says the directories were
  not sent. The Pi catalog entry now launches `@openma/pi-acp@0.1.6`.
- Route Ctrl+Enter steering by the agent’s `initialize` `_meta`: the shared `_session/steering` extension when `_meta.steering.supported` is advertised (claude-agent-acp, codex-acp, DeepSeek Harness; `promptRequired` re-queues), MiniMax Code `mcode/session/steer` (text only; its `session/prompt` rejects concurrent turns), otherwise the legacy concurrent `session/prompt`. Stream sessions carry that `_meta` on `marttyConnection` so each connection keeps its own route. `scripts/mcode-steer.e2e.mjs` drives the real TUI against `mcode acp` (opt-in, uses model tokens).
- Add the org contribution guide (`CONTRIBUTING.md`), with Martty's toolchain,
  CI, and release steps, plus a pull request evidence template and a bug report
  template.
- Close an individual session tab three ways: `/close`, Ctrl+Shift+W (⌘W on
  macOS), or a click on the tab's × (background tabs too, without switching).
  A session that is still working — streaming, tool calls, an unanswered ask —
  asks once to confirm; the second close cancels the in-flight turn first.
  When `initialize` advertises `sessionCapabilities.close`, `session/close`
  goes on the wire so the agent cancels its work and frees the session;
  other agents keep the session server-side and it stays resumable through
  `session/resume` / `session/list`. Focus moves to the right neighbor,
  else the left; closing the last tab opens a fresh welcome session
  instead of ending on an empty strip.

### Changed

- Replace the composer's top-right `⛶` maximize button with a drag-to-resize
  top border (issue #147). Hovering the composer's top border highlights the
  whole cap line; dragging it up/down pins the well height within
  [auto default, ~5/8 of the main area], so the conversation always keeps at
  least the remaining 3/8. Terminals without a mouse use `ctrl+↑`/`ctrl+↓` to
  step the height (shrinking on the floor releases back to the auto height),
  and a pinned height re-clamps into the legal range when the terminal
  shrinks. The height is remembered per session tab.
- Launch the Pi catalog entry with `@openma/pi-acp@0.1.6` (was 0.1.4) for both
  the bundled snapshot and a refreshed ACP catalog. Official registry records
  stay untouched. 0.1.6 again writes model and thinking changes to pi's global
  defaults (`defaultProvider`, `defaultModel`, `defaultThinkingLevel`); Martty
  does not wrap or block that file.
- Depend on `@openma/deepseek-harness-acp` 0.4.37, which bundles DeepSeek
  Harness 0.2.0-rc.2 and `@earendil-works/pi-ai` 0.87.1. The development
  harness baseline moves to `@deepseek-ai/dsh` 0.2.0-rc.2 so profile installs
  exercise that same generation. Upstream adds fork sessions from an inclusive
  assistant message (deepseek-harness-acp #37).
- Use `deepseek-flash` as the built-in model default, demo catalog entry, and
  fallback picker id. Saved `deepseek-v4-flash` and
  `deepseek-v4-flash-vision-exp` selections on the official DeepSeek route,
  and dropped Moonshot `kimi-k2*` ids (`kimi-k2.5` and the older K2 previews),
  are rewritten to `deepseek-flash` or `kimi-k2.6` when startup configuration
  is resolved. The same ids stay unchanged on routes whose catalogs still
  list them.
- Remove the inline keyboard-shortcut hints glued to the composer footer
  chips; the footer now shows only the current values (agent preset,
  permission, approval, plan, model, effort). The composer dock's
  contextual hint row is also trimmed to the single mid-turn
  `esc interrupt` affordance — `⏎ send`, `⏎ queue`, `ctrl+⏎ steer`,
  `edit queue`, and the slash/shell/modal hints are no longer advertised
  there. The bindings themselves are unchanged and remain listed in
  `/keys` (#148).
- Rework ACP auth around the agent's `initialize.authMethods` and the ACP
  `logout` method (issue #160). **Behaviour change:** the client-side
  `/auth` command is removed — Martty has no client auth slash commands;
  every slash command is the agent's and passes through exactly as
  advertised in `availableCommands`. Authentication happens in the auth
  picker, opened on a `-32000` auth-required reply or with `ctrl+shift+l`.
  Each api-key method gets its own masked secret field (never sent to a
  different method), gateway methods collect base URL + key + optional
  provider name, env-var methods are reported rather than started, and
  terminal methods run a spec-compliant Terminal Auth: the TUI leaves the
  screen, runs the client's configured agent argv plus the method's
  advertised `_meta["terminal-auth"]` (or top-level) args/env — never an
  agent-supplied `command`, which could resolve to a missing or stale
  PATH binary — and on exit 0 respawns the agent and re-runs
  `initialize` —
  terminal methods are never sent to `authenticate`. When the agent
  declares `agentCapabilities.auth.logout`, the picker gains a
  "Log out / switch method" row that calls the ACP `logout` method and
  re-opens the picker; agents that do not declare it get no logout row.
  URL-mode elicitations are now declared and rendered inline (the link is
  shown, not opened, so it is safe on headless/SSH sessions). Auth and
  reconnect failures are visible notices — nothing typed while signed
  out is silently queued or sent as a substitute credential.
- Slash input that names no client command passes through to the agent
  instead of a client-side "unknown command" warning, so a typed `/login`
  reaches `session/prompt` and the agent's auth-required reply opens the
  picker. `ctrl+g` opens the auth picker everywhere `ctrl+shift+l`
  collapses to plain `ctrl+l` (tmux, legacy terminals); `ctrl+shift+l`
  still works. The TUI
  fully repaints when a Terminal Auth subprocess returns, and Ctrl-C
  during Terminal Auth cancels the login flow instead of quitting Martty.
  A prompt parked by an auth-required reply is retried once after
  sign-in and, if refused again, is discarded with a visible notice
  instead of stalling the session queue; a successful Terminal Auth
  credits the launched method by name in the credentials line.
  Closing the auth picker reports the skip so prompts held for a
  post-sign-in retry are dropped visibly instead of pinning the
  session; a prompt queued while sign-in is unresolved says "input is
  held until you sign in" rather than spinning on "contacting
  runtime", and Esc with no live turn still resolves queued and held
  prompts (the wire shows `session/cancel` and the drained sends).
  A typed `/login` or `/logout` is an ordinary prompt — it ships to
  the agent verbatim (the agent answers plainly, per the
  claude-agent-acp convention) and the picker still opens only on a
  real `auth_required` reply. Long auth-method names are ellipsized
  inside the picker's label column instead of overflowing into the
  type column. The picker no longer flashes on a signed-in startup —
  a form-capable or terminal-first method set is only a guess until a
  real `auth_required` reply proves sign-in is needed, so startup emits
  no `NeedsAuth` snapshot and never opens the picker on its own. While
  the auth picker is open, printable keys keep reaching the composer and
  Enter on a non-empty composer submits the typed prompt — composer text
  can no longer be swallowed into a credential field (the api-key form
  still opens only on an explicit empty-composer Enter). "Sign-in
  needed" notices resolve the advertised method's display name from its
  id instead of falling back to a bare "agent", a configured agent that
  advertises methods reports "ready" instead of "credential source not
  reported", and the stale "sign-in needed" notices are hidden once
  sign-in succeeds instead of sitting above the first turn. Snapshots
  raised by a real `auth_required` reply name the credential that
  failed — the method matching the provider the session's model runs
  on (or the launch provider before a session exists) — a lone
  advertised method names itself, and anything else stays generic
  rather than repeating the method last signed in with. An ACP
  `logout` names the signed-out credential the same way, and the
  credentials row no longer repeats its own label. Signing into a
  different account while the bound session's provider is dead now
  completes end to end: when the agent's own credential report no
  longer lists the session's provider, the session is rebound so the
  agent picks a workable model, and prompts held behind sign-in ride
  along to the replacement session instead of being refused into a
  discard on the old provider (issue #160).


### Fixed

- Install `martty` globally alongside or after the legacy
  `@openma/deepseek-harness-tui` package (#156) — in every state it can be
  in. The `martty` package (and the source `npm/package.json`, so `npm
  link`ed checkouts link as the same package and replace — or get replaced
  by — an installed `martty` in either order) declares only `martty-cli`, a
  bin name nothing else owns, so `npm install --global martty` can never
  fail with `EEXIST` (npm links bins before any lifecycle script, which
  also made every `martty`-owning legacy release — 0.2.14/0.2.20,
  `npm link`ed legacy checkouts — unblockable). A `postinstall` migration
  step then retires the legacy package's stale `martty`/`dsh-tui`/`dsb`
  links (third-party `dsh-tui` stays untouched), creates the `martty`
  command itself — a self-cleaning shim that, after `npm rm -g martty`,
  prints the reinstall hint once and removes itself instead of leaving a
  dead link — and detaches the legacy package's `bin` declarations so a
  later `npm rm -g @openma/deepseek-harness-tui` cannot take `martty` down
  with it. `martty` warns at launch while the legacy package remains —
  deferred to process exit on interactive terminals so the TUI cannot
  paint over it; with `--ignore-scripts`, the first `martty-cli` (or
  `npx martty`) launch runs the whole converge — retiring stale links,
  recreating `martty`, and sanitizing the legacy manifest.
- Quitting the TUI no longer loses the `session <id>` resume line: the
  post-quit TTY restore now leaves the alt screen with `?1047l` instead of
  re-emitting `?1049l`, whose extra cursor restore overwrote whatever the
  painter had just printed to the terminal.
- Fix the profile bundle inserts for the renamed package: `cordis.patch.yml`
  still pointed the four TUI plugin rows at
  `@openma/deepseek-harness-tui/<subpath>`, so a profile installing the
  `martty`-named package could not import them (`4 entries did not activate`
  in the Windows profile smoke). They now resolve `martty/<subpath>`.
- Show the pi harness as `pi-acp` everywhere its name appears (issue #158),
  dropping the old `Pi (OpenMA)` branding. The catalog entry keeps Martty's
  `@openma/pi-acp` recipe and now exposes its repository
  (`https://github.com/openma-ai/pi-acp`) on the picker's description line so
  it stays distinguishable from the official registry's unrelated unprefixed
  `pi-acp`. Saved configurations keep working; the stale `Pi (OpenMA)` label
  on a saved `pi-acp` entry reads as `pi-acp` while custom labels are kept.
- Keep each session's own model and thinking effort. Pi writes
  `session/set_config_option` into its global defaults, so the connection pool
  now records every session's config options and re-asserts them, in order,
  before forwarding that session's `session/prompt`. Sessions that only took
  the defaults no longer leak their settings into existing sessions either way.
- Resolve the built-in Pi harness as `@openma/pi-acp@latest` at runtime instead
  of the unprefixed public `pi-acp` or a version pinned into user settings, so
  harness upgrades never require a Martty release. Saved entries that pin any
  `pi-acp`/`@openma/pi-acp@<version>` spec are rewritten to follow `latest`.
- Share the configuration home with Backchat at `~/.oma` (`$DSH_HOME/.oma` when
  `DSH_HOME` is set; `MARTTY_HOME` and `OMA_HOME` still win explicitly). An
  existing `~/.martty` is migrated in place on first launch; the Rust session
  root falls back to `~/.martty` only when `~/.oma` does not exist.
- Surface upstream turn failures. A `session/prompt` rejection already showed
  the agent's error, and now pi's `_meta.pi` turn events do too: an empty
  assistant chunk carrying `stopReason: "error"` posts the real upstream reason
  (for example 429 or quota exhausted) as an error notice instead of a silent
  zero-response turn, and `auto_retry` notices no longer double-print as text.
- Render auto-retry status on a single updating line per attempt — attempt
  number, backoff delay, and the error that caused it — ending with either
  "Retry succeeded — resuming" or an explicit final failure naming the last
  error, instead of "Retry finished, resuming." after a failed sequence.
- Scope the session info overlay, status overlay, and model picker provider to
  the viewed tab: they now read the session's own model and the provider from
  its catalog, so a `/model` pick made on another tab no longer shows up as
  this session's provider or model, and `/effort` targets the viewed session.

## [0.3.1] - 2026-09-30

### Changed

- Publish each Martty native binary as a platform-specific npm package. The
  `martty` package now installs the matching binary through optional dependencies
  instead of downloading all five platforms.

### Fixed

- Sync the terminal's default background to the canvas color (`OSC 11`,
  restored with `OSC 111` on exit) so emulator-painted regions — the
  unusable sub-cell strip below the last row of a non-integer-height
  window, lines scrolled in by the emulator, areas restored by non-BCE
  erases — match the theme instead of reading as a gray band under the
  status bar on macOS terminals (#145). With `NO_COLOR` set the sync is
  suppressed entirely: the terminal's own default foreground/background
  pair stays in charge, so e.g. `--theme light` can no longer paint
  default-white text on a synced-white background.
- Prefer `@openma/pi-acp@0.1.3` for the Pi entry in both the bundled and refreshed ACP catalog; require Node.js 22.19 or newer for the npm package.
- Keep the session busy while a queued concurrent steer is still running.
- Seal startup text before the first prompt turn so pi-acp's first reply renders
  below the user prompt (#119).
- Delete moved Kitty image placements by image and placement id, preventing
  stacked icons, thumbnails, and pets.
- Honor the selected provider when model ids overlap, reconcile the status bar
  with the agent-reported model, and avoid duplicate provider names in the picker.
- Display running tool output from ACP content snapshots and terminal output
  deltas, including updates without a repeated status; keep the full output
  when a tool finishes. This restores live Bash and general tool text with
  current DeepSeek Harness ACP and other compatible agents.
- Refresh the bundled ACP Registry snapshot, including the current pi-acp
  entry, and update the embedded ACP adapter and development DSH baseline.

- Refresh the selected ACP session mode after a successful `session/set_mode`
  response, so Shift+Tab continues cycling with agents such as OpenCode that
  do not send a mode notification. Apply fallback configuration responses and
  report rejected changes instead of displaying success.

- Route structured ACP authentication failures to the owning session’s authentication panel and retry parked requests after authentication; omit connection metadata from prompt error text.
- Show DeepSeek’s icon from the installed Lobe SVG library when the ACP Registry has no entry, with offline rendering, versioned image caching and name fallback.

- Selecting a Harness in an empty session switches directly in the current tab without the default-saved reminder.

### Added

- Show the current tab’s Harness icon before the model, using Registry assets cached locally; fall back to its name while unavailable or on terminals without image support.

- A Chinese and English workflow article on trying Codex and Claude Code in one
  terminal interface, with a concrete task handoff and explicit context/account boundaries.
- Bilingual website guides for ACP Registry / Harness management and session tabs,
  resume, and message queues, linked from the homepage and docs navigation with
  localized search metadata and sitemap language alternates. Homepage commands now
  document Ctrl+Enter steering, Harness authentication, and tab navigation.
- Harness management through `/harness` and `martty harness`: official ACP
  Registry discovery, local command detection, saved recipes, configuration-only
  setup, default selection and new-session actions, and confirmed configuration/private-installation
  removal. Binary packages install into Martty-owned directories with SHA-256
  validation; shared caches, global programs, credentials and history are protected.
- Registry pickers open from a bundled snapshot or validated local cache immediately,
  then probe asynchronously. Installed/configured and downloadable entries are grouped;
  the default Harness stays first and can be selected again.
- Background-capable downloads with progress, bounded diagnostics, cancellation,
  completion notices and retry. Enter on completion saves the default and opens a
  new tab; Esc closes the panel. Removal dialogs support stepwise back navigation.
- CLI and TUI walkthroughs, README quick starts and screenshots.
- Plan progress uses an animated running marker and a distinct in-progress label.
- Theme selection previews in both picker surfaces without confirming:
  moving the highlight in the `/theme` dialog (↑/↓, pgup/pgdn, home/end,
  mouse wheel) or across the `/theme ` slash popup candidates immediately
  previews that palette on screen — stopped Theme Plugins preview from
  their registered token maps. Only Enter confirms and switches the theme
  (loading the owning Plugin and persisting the preference); Esc or moving
  the highlight off the row reverts to the confirmed theme.

### Fixed

- Isolate nested Harness runners from the outer `npm exec --package` / `--call` selection so local-package launches can start Codex and other npx Harnesses; replace stale session-creation progress after a failed start.

- Decouple Harness defaults from session lifetimes: `/harness` saves
  `defaultHarness`, and `/new` starts a session using that default, reusing an empty tab or opening a new tab after conversation activity. Enter
  after selection and `/harness <id> --new` use the same new-tab flow. Existing
  tabs retain their connection, history and settings; switching from an empty
  or later tab no longer clears old tabs or crashes on the next `/new` (#117).
- Isolate ACP requests, notifications, authentication and retries across Harness
  connections, including colliding session and RPC ids. Failed new-session
  requests retain their own tab and cannot take over another pending session.
- The embedded ACP adapter moves to `@openma/deepseek-harness-acp` 0.4.31,
  which carries DSH 0.1.5-rc.1 with session write ownership and keeps ACP
  events and question routing intact in Web hosts. The development and CI
  harness baseline moves to `@deepseek-ai/dsh` 0.1.5-rc.1 as well, so the
  profile install matrix exercises the same DSH generation the adapter ships.
- `/resume` works again after a DeepSeek Harness update to 0.1.5: the Host's
  `sessionPersistence` service now resolves `list()` to `{ header, revision }`
  snapshots and reads one stored log through `open(id, 'read')`, while the ACP
  adapter still filters rows by the row's own `cwd` and replays through the
  removed `inspect()`. The Host compatibility layer projects the older header
  row and `inspect()` surface back onto the live service for both
  `dsh --profile martty` and standalone launches, so the `/resume` picker
  opens and the chosen session resumes instead of silently listing nothing.
- Transcript wrapping, picker/status truncation and the composer layout mirror
  now measure grapheme clusters (via `UnicodeWidthStr`) instead of summing
  per-`char` widths. ZWJ family emoji, skin-tone modifiers and variation
  selectors stay on one line and no longer push a line past its pane budget
  (a family emoji counted as 6 cells instead of 2).
- A rejected `/model` or effort switch is reported instead of silently dropped:
  the agent's error lands in the owning session's transcript and the optimistic
  chip/effort reverts, while a successful switch folds the response's
  `configOptions` back even when the agent sends no notification.
- `settings.json` is written through a same-directory temp file plus rename
  (painter and compositor both write it), and a file that exists but cannot be
  parsed is quarantined as `settings.json.corrupt-<timestamp>` instead of being
  silently replaced with `{}` (which dropped theme/UI-preset/harness keys).
- A full queue shelf or input dock plus an expanded draft on a short terminal
  no longer overflows the frame and panics (`index outside of buffer`): the
  chrome stack compresses the optional dock rows, then the draft viewport, then
  the queue shelf before layout, and the composer's direct buffer writes are
  clipped to the frame as a fallback.
- ACP frames no longer corrupt multi-byte UTF-8 characters split across stream
  chunk boundaries. The mux now decodes with a `StringDecoder` (agent→TUI and
  TUI→agent), instead of decoding each chunk independently into U+FFFD.
- Markdown rendering no longer emits stray emoji/text variation selectors
  (`U+FE0F` / `U+FE0E`, e.g. the one that makes `⚠️` a black block): a terminal
  monospace font without the emoji glyph draws the orphaned selector as a tofu
  black block, so it is stripped to let the base glyph fall back to its
  always-renderable text form (issue #120).
- The scroll-position indicator beside the model chip now reads `↓ N` instead
  of an up-pointing triangle.
- The model chip in the meta row now uses the same muted color as the reasoning
  effort label beside it, instead of the brand accent.
- Website test modules no longer become public Astro routes that return HTTP 500.
- Authentication follows ACP responses, not browser completion or advertised
  methods. Pending, failed and successful login states are distinct; unknown
  credential sources are not labeled as API keys. Connection errors show the actual
  reason, structured data and captured stderr directly, with Enter to retry.
- Welcome runtime/model/effort follow the active Agent and session, including
  semantic ACP model and thought-level categories, without stale startup defaults.
- Harness setup/authentication allows twenty minutes; archive extraction allows
  ten minutes. Windows command discovery honors PATHEXT and uses cross-spawn.
  Registry npx/uvx recipes receive no implicit runner flags.
- Completed installs persist independently of runtime/session setup; older background
  jobs cannot overwrite newer configuration. CLI removal supports previews and
  private-resource cleanup, and source-checkout command arguments are validated.

### Added

- The `/agent`, `/effort`, `/model`, `/theme` and `/permission` pickers now
  open with the row that is actually in effect preselected and ✓-marked
  (issue #102): the effort picker follows the host-echoed effort (falling
  back to the model's advertised default), and the model picker follows
  the running model (explicit `/model` pick → last streamed model →
  configured default) instead of the config default. The inline
  argument-option lists typed next to `/model` and `/effort` behave the
  same way: they open on the effective model/effort, ✓-mark it, and list
  the effective model even when it is not in the host catalog.

- `↥` user-prompt jump button on the composer cap row, between the project
  path and the `⛶` expand glyph (issue #103): hovering highlights it and
  clicking scrolls the chat to the newest user prompt; each further click
  walks one prompt back, and the oldest prompt wraps to the newest again.
  The last-jumped position is remembered in memory only (never persisted),
  so the walk resumes where the previous click stopped; the cap row tip
  shows the current position (`user prompt k/n · newest first`). Text and
  image prompts both count as jump targets. Right after a jump the jumped
  prompt's rows are highlighted for 5 seconds like a picker's selected row
  (chip background wash with the text in the brand tone) and then restore
  to the ordinary bubble look.


- `/resume [n|id]` — a bare number lists the `n` most recent durable
  sessions in the resume picker (`/resume 10` → latest 10). Without a
  number the default is 50 (`/resume` ≡ `/resume 50`); anything that is
  not a number stays an id prefix for a direct resume. The cap applies to
  both the ACP `session/list` results and the local JSONL listing, and
  survives the `session/list`-unavailable fallback.

- Chinese coverage for every client-owned user-visible string: status-bar
  tips, transcript notices (turn end, session/plan/policy/approval facts,
  subagent labels, tool preview chrome), elicitation form validation
  errors, auth notices (sign-in hints, terminal-auth failures), the
  write-outside permission ask, and the composer/subagent chrome. ACP and
  plugin payloads stay authored by their owner. `Locale::trf` fills `{}`
  holes left-to-right for parameterized messages.

- `/close` closes the current session tab (issue #94): everything bound to
  the tab — transcript, composer draft, staged images, prompt queue, ACP
  asks, subagents — is discarded, and the ACP controller forgets the
  session's turn state so no queued follow-up is sent into the void.
  Local only: ACP has no session/close, so the server-side session
  survives and a running turn keeps settling (its result drops at the
  router); the session can be re-entered later with `/resume`. The last
  remaining tab cannot close. Closing a tab that is still awaiting its
  `session/new`·`resume` bind keeps the FIFO slot but marks it dead, so
  the late bind is forgotten instead of rebinding whatever tab is on
  screen.

- Everything the frame paints between the session tab strip and the
  composer stats dock is now bound to the viewed tab, not shared: the
  composer draft and its staged `[image n]` chips (plus the `@file`
  browser and the pinned/expanded composer height) park with their
  session like the queue already did, chat scroll position, the `/model`
  pick, the welcome banner, and the running-state meta row (elapsed
  timer + state note) survive a tab switch exactly as left, and a `!`
  shell command started on one session lands its result in that session's
  transcript even if the user switched tabs while it ran.

- `/session view` shows the session + runtime info popup, and
  `/session prev` / `/session next` switch to the previous/next session
  tab (issue #94) — the tab strip needs no mouse. Every route (click and
  command) shares one path that dismisses transient interactions and
  releases compositor overlays with their cancel events before parking
  the session. Overflowing tab bars show an overflow counter (`+N`).

### Changed

- Markdown body text is now single-tone by default: CJK and Latin/digit
  runs share one foreground color (`fg`) instead of the previous always-on
  CJK/Latin split. The two-tone look (Chinese on the muted body gray,
  English brighter) remains available as a deliberately quiet preference —
  no command or picker surface for now: set `markdownTone` to `"two"` in
  the UI settings file (settings.json, next to `themeMode`) to opt in. The
  choice applies everywhere markdown paints — assistant messages, tables,
  plugin slot content, and overlay/plan descriptions.

- Markdown tables wider than the chat width no longer truncate cells with
  an ellipsis. The transcript buffers each table block whole and re-lays
  it out: columns shrink proportionally (narrow columns keep their
  natural width, wide ones share what remains), and cell text soft-wraps
  across extra box rows — `│`-framed continuation lines, `├─┼─┤`
  junctions still between body rows — so every character stays readable.
  Source column alignment (`:---`/`---:`/`:---:`) survives the re-layout
  for cells that fit on one line, and tables inside blockquotes or list
  items keep their `>` marker / continuation indent on every frame line
  instead of being wrapped apart like prose. Tables that already fit the
  width are painted unchanged.

- `scripts/devlocalinstall.sh` now builds the shipped `release` Cargo
  profile (fat LTO, stripped) by default and swaps the built binary into
  the installed bundle under `dsh --profile <name>`;
  `DSH_TUI_CARGO_PROFILE=devlocal` opts back into the fast debug build
  loop when quick turnaround matters more than release fidelity.

### Fixed

- High CPU usage while multiple subagents stream into a long conversation:
  hidden subagent output no longer repaints the visible transcript, ordinary
  streaming redraws are paced, and event batches are bounded so painting and
  input keep progressing. Tool requests and user input still paint immediately.

- Bold Markdown table text now follows the selected body color mode while
  retaining its emphasis, fixing emphasized text appearing darker than
  surrounding text in single-tone mode, especially with the One theme.
- Fix `dsh --profile martty` startup against dsh 0.1.2 hosts: the embedded
  ACP plugin now resolves agent presets from a self-shipping
  `@deepseek-ai/dsh-agent-presets` instead of requiring the legacy
  `@deepseek-ai/dsh/config/agent-presets` layout removed in dsh 0.1.2-rc.1
  (bump `@openma/deepseek-harness-acp` to 0.4.29).
- Preserve queue selection and edits across session tabs, including pausing
  background delivery until an edit is saved or cancelled. Failed session
  configuration operations no longer mark a running prompt idle.
- Keep prompts and cancellations responsive while session creation, restore,
  configuration or plugin requests are pending. Configuration changes retain
  their order within a session; prompts and Send Now requests can run longer
  than the 120-second control-request deadline.
- Preserve replayed Plan and usage snapshots when session/load completes,
  and keep concurrent Send Now responses from overwriting turn statistics.
- Render code inside Markdown quotes with intact frames, newlines and
  indentation; preserve grapheme clusters during wrapping; keep exact-width
  table borders and deeply nested list content within the viewport.

- Multi-session state is now isolated end to end: background ACP updates no
  longer replace the visible tab's config, plan, stats, status, model/skill/
  permission catalogs, cancellation state, or `/resume` picker; stale prompt
  completions also cannot release a newer turn after a session is rebound.

- `dsh --profile martty` starts correctly with dsh 0.1.2: an intentional Client
  `SIGTERM` during the initial profile recompose no longer exits the replacement
  Host tree, and compatibility adapters cover the new scoped user-question and
  subagent model-selection Host services, the immutable session-event snapshot,
  and the Session-based permission projection used by `/new` and `/resume`.
  If a future bind fails, the ACP error is now shown instead of being discarded.

- Long-running ACP `terminal/*` commands now evict old output with an
  amortized buffer instead of shifting the full retained window for every
  small read. The bounded tail and UTF-8-safe output are unchanged, while
  high-volume command output avoids repeated near-limit memory copies.

- Code-review sweep (2026-09-03):

  - **Terminal output integrity** — `terminal/output` no longer corrupts
    multi-byte characters split across 4096-byte reads: partial UTF-8
    sequences are carried across chunks instead of being decoded per read
    into U+FFFD. Unknown terminal ids now return protocol errors for
    `output`/`wait`/`kill`/`release` instead of a fake success.
  - **Terminal Auth keystrokes** — the crossterm input reader parks during
    Terminal Auth (and stays parked until the auth subprocess exits), so
    the login child no longer loses keystrokes to the UI reader.
  - **Background tab errors** — a failed image prompt (no image support,
    spill failure, empty payload) now reports through the requesting
    session, so a parked tab's running badge can no longer stick forever
    while the error lands on the viewed tab. `PromptQueued` carries the
    session id and only settles that session.
  - **Persistent shell** — `!` commands run with stdin from `/dev/null` and
    a 120-second silence deadline: a command that used to eat the control
    stream (`!cat`) or hang silently now kills the shell and the next `!`
    restarts it, instead of wedging the single shell worker forever.
  - **Cross-tab bind state** — same-session `/resume` keeps a FIFO bind
    entry (a concurrent `/new` can no longer steal the bind and cross-wire
    tabs), and both resume paths release plugin overlays with their cancel
    events like a tab click does, instead of leaking them onto the new
    tab.
  - **Modal keys** — vim mode only intercepts keys when no modal is up:
    one Esc cancels a permission ask / picker / overlay while vim Insert
    is active, and normal-mode letters no longer land in a hidden composer
    under a modal.
  - **ACP turn lifecycle** — in-flight prompts carry a generation tag so a
    stale finish after `/close` + `/resume` can never clear the new turn's
    occupancy marker (no more double `session/prompt` per session), and a
    `session/cancel` racing an already-settling turn trusts the agent's
    stop reason instead of reporting a successful turn as interrupted.
  - **ACP robustness** — every request the command loop awaits gets a
    120s deadline (a hung agent can no longer freeze Interrupt/Shutdown);
    the queue/agents snapshots stay silent for agents that never
    negotiated `_dsh/cordis`; second and later sessions now update the
    mode catalog from their own `configOptions`; `file://` URIs are
    percent-encoded (spaces, `#`, `?`, CJK paths); and `terminal/create`
    asks through the permission overlay before running an agent-supplied
    command.
  - **Runtime writer deadlock** — the legacy transport's stdin writer is
    taken out of the shared slot while a write blocks, so a wedged child
    can no longer deadlock `kill()` or starve the frame reader; the
    reader's best-effort replies never block on the write path.
  - **Editing** — vim `O` lands the cursor on the new blank line above;
    explicit range kills and chip deletion ignore an active shift
    selection (an image chip can no longer survive as literal
    `[image n]` text with its attachment removed); the form editor
    deletes whole grapheme clusters and gives combining marks zero width;
    plain ctrl+c (not ctrl+shift+c) cancels elicitation forms.
  - **Transcript rendering** — `/clear` invalidates stale cell-index
    handles (shell results and steer echoes can no longer leak into a
    fresh transcript); 4+ backtick fences with literal ```` ``` ````
    content render as one frame; the composer input dock measures at its
    real width (pet inset included) so PLAN summaries are not truncated;
    collapsed shell output keeps the tail like tool output; the
    navigation rail trims its last section instead of overlapping the
    trailing actions; user-node and injected-context wrap budgets use
    display width; zero-width characters are consistent across the
    markdown paths; and the chat pane's selection snapshot is
    viewport-sized instead of cloning the whole scrollback every frame
    (long streaming sessions no longer allocate O(history) text per
    frame — hit-testing translates through the viewport anchor, and the
    render window borrows the assembled lines instead of copying them).
  - **npm packaging** — a corrupt `settings.json` no longer blocks boot
    (it is moved aside and settings restart fresh) and theme preferences
    are written atomically; `package-alias.mjs` skips `node_modules` and
    the lockfile, asserts source/alias version parity, and tells you how
    to replace a stale alias; `release.mjs` warns when a stale local
    `npm-martty` checkout would publish an old version; the painter exit
    path maps signals to 130/143/1 consistently, `MARTTY_BIN` falling
    back is announced, spawn failures print a diagnostic; shell scripts
    honor `CARGO_TARGET_DIR` in the local installer, tolerate `du`/`df`
    failures, clean stale `dist/*.tgz`, and use `mktemp` for diagnostics;
    the old-ACP install-matrix case skips when the registry is
    unreachable.

- The session tab strip now scrolls instead of cutting off: clicking the
  leftmost or rightmost visible tab switches to it **and** nudges the
  strip by one, so the adjacent tab appears — repeated edge clicks walk
  the mouse through every session tab in either direction. The window
  always keeps the live tab on screen: opening or switching to a session
  outside the window re-anchors the strip with it at the right edge, and
  once the tabs all fit again the strip snaps back to the head.

- The mouse wheel now scrolls an open picker dialog (the `/resume` session
  list, `/model`, `/mode`, …) instead of falling through to the chat
  behind it: one notch moves the selection exactly like one ↑/↓ press,
  clamping at the list ends. Permission asks floating above a picker take
  the wheel first, matching their keyboard priority.

- Picker dialogs own a stable viewport window now: ↑/↓ and the wheel
  sweep the highlight through the visible rows, and the window only
  scrolls once the selection leaves it — previously the window was
  re-pinned to the selection every frame, so keys after a wheel-scroll
  slid the whole list instead of moving the highlight, and the highlight
  stuck to a window edge instead of tracking the wheel. The scrollbar
  thumb also tracks the real scroll offset (rescaled onto the track), so
  it reaches the bottom at the deepest scroll instead of stalling a
  third of the way down.

- Background session subagents now receive their transcript updates and
  streamed deltas cleanly, rather than having non-root session facts dropped
  at the UI event router while parked.

- Permission and elicitation asks from subagents are routed to their owning
  session tab (badging the tab when parked) instead of defaulting to the
  live tab and cancelling any foreground ask already on screen.

- Closing a session (`/close`) now purges any auth-stalled prompts parked
  for that session, and prompt settlement always reports session idle state
  so a stall on one session never freezes queue dispatch on others.

- Local shell commands (`!cmd`) started on an unbound tab update their
  pending tracker when `SessionBound` arrives, ensuring command completion
  never hangs indefinitely.

- `list_sessions` now pre-sorts files by modified time before loading and
  parsing JSONL logs, bounding decompression work to the top 50 sessions.

- `/plan` (and host skill config actions that map onto ACP
  `session/set_config_option`) now addresses the **viewed** session: the
  command carries the session id, so toggling plan mode on an older tab
  no longer silently flips the most recently bound session's plan.

- Failures are now routed to the session they concern instead of always
  printing on the viewed tab: prompt/steer/config rejections and errors
  arrive as session-scoped events and land in the owning tab's own
  transcript (including parked tabs), while a parked session's
  `Send Now` settlement (`SteerSettled`) requeues into that session's
  FIFO even if the user switched away meanwhile.

- Auth stalls no longer misroute retries or lose payloads: a prompt that
  hits an auth error is parked **with its owning session** (a queue, so
  concurrent stalls on several sessions cannot overwrite each other), its
  tab settles like a finished turn, and the next successful sign-in (or
  any succeeding prompt) retries every stalled prompt into its own
  session — never into the fallback session. A stalled prompt whose tab
  was closed meanwhile is dropped instead of leaking into another
  conversation.

- Failed or auth-stalled `session/new`·`resume` requests no longer poison
  the bind FIFO: they emit a bind-failure event that drops the awaiting
  entry and tells its tab (which stays open), so the next successful bind
  lands on the tab that actually asked — including the startup race where
  the client's own `/new` overtakes the unrequested startup bind (the
  startup session now finds its original parked tab instead of hijacking
  the viewed one).

- An unbound tab's queued prompts are never burned: queue dispatch is
  gated on the session bind, so a rejection error cannot cascade-pop the
  whole FIFO through repeated unknown-session errors.

- `/resume` over ACP (`session/load`) no longer leaves the welcome banner
  covering the replayed transcript: the banner was only dismissed by the
  first prompt send (and by the local JSONL resume path), so resuming
  before ever sending a prompt hid every loaded message until the user
  typed and sent something. `resume_acp_session` (session/resume and the
  legacy session/load fallback) now dismisses the banner before the
  transcript streams in, like `resume_session` already did.

- Painter info popups (`/help`, `/keys`, `/session`, and the painter
  `/status` fallback) and the `/plugins` / `/cordis-plugins` inventory tree
  now follow their session across tabs like the ACP asks do: opening one,
  clicking another tab, and returning restores the popup exactly as left
  (scroll and tree selection included), instead of floating over the newly
  viewed session. Compositor-owned plugin overlays (the live `/status`
  view, plan views, select/slider modals) cannot ride along — they belong
  to the client Plugin runtime's single-overlay slot — so a tab switch
  cancels them with the same event Esc would send (the plugin releases its
  slot; shipped plugins have no cancel side effects). A plugin's later
  "overlay closed" ack no longer eats a painter popup restored by that
  switch.

- Session-bound ACP asks (permission and elicitation popups) now follow
  their session across tabs instead of floating over whatever session is on
  screen: an ask that arrives for a background session waits in that
  session's tab (marked with a `?` in the tab strip) and only shows when
  its own tab is viewed; switching away never cancels or answers it, and
  answering or Esc-ing it works from its own tab only. Two asks on
  different sessions no longer clobber each other (the displaced ask used
  to auto-cancel, silently denying the agent's tool call).

- The UI no longer freezes for minutes when an agent floods the connection
  with session updates — reproduced with dsh-acp's `session/load` replay of
  a long session, which re-emits every historical delta (a 10k-event log
  arrived as ~258k notifications / 1.4 GB and saturated the event loop.
  Two defenses: drained bursts of `session/update` notifications are now
  coalesced before application (adjacent text deltas of one message are
  concatenated; superseded bare `tool_call_update`s keep only the latest
  state — lossless for the final transcript), and the per-event
  queue/agents projection comparisons now use cheap fingerprints instead of
  full snapshot clones. The composer stays responsive while such a storm
  drains in the background.


- `/resume` now uses ACP `session/resume` when the agent advertises it, so long
  sessions can continue without replaying their full transcript into the TUI.
  Agents that only support the legacy `session/load` path keep working, and a
  rejected resume request falls back to load when that capability is available.

- `acpSessionStatus` now treats each standard ACP `session/prompt` response
  (success or error) as that request's terminal turn signal, returning to
  `idle` after every pending prompt and concurrent steer has settled. This
  keeps generic ACP V1 agents from leaving `/status` stuck on `starting` or
  `running` when they do not emit Martty's optional `session.status`
  extension; cancellation still waits for the original prompt response
  required by ACP V1 (issue #25).
- Prompt history now keeps browsing older/newer entries on repeated `↑`/`↓`
  presses after the first recall. In a non-empty draft, `↑` still moves by
  visual line until the cursor reaches the top, then stashes the draft and
  enters history; `↓` restores that draft after the newest history entry.
- macOS native-package staging now atomically replaces an existing executable,
  so repeated source-checkout builds do not leave a linked `martty` process
  killed by a stale Mach-O vnode signature cache.
- Slash-menu and `@file` black blocks (issue #83): scrolling the command
  candidate list (or the file browser) moved wide (CJK) glyphs and could
  orphan a trailing half-cell on the real screen while both ratatui
  buffers agreed the cell was unchanged, so the frame diff skipped it and
  the leftover half-glyph stayed as a black rectangle. Both popups now
  mark every cell for a full rewrite each frame, the same guard the
  transcript and review overlay already use (issue #38 class).
- `/agents` is now an on/off switch (issue #80): bare `/agents` toggles
  the Agent panel, `on`/`off` set it explicitly, and an agent id still
  selects that transcript. The panel also auto-closes once every subagent
  task has ended — a failed task keeps it visible, `/agents on` holds it
  open until the next batch starts, and the native no-Client-tree rail
  follows the same rule. Finishing the last task also clears an inline
  selection left open with ↓, which previously kept the expanded panel
  visible forever.
- Chinese command descriptions (issue #80): `vim`, `ui`,
  `cordis-plugins` and the built-in Client Plugin commands `agents`,
  `status`, `plan-view` now render in Chinese under `/lang zh`, and the
  `/plugins` description is corrected everywhere (it only shows Host
  plugin status — it cannot disable or re-enable plugins).
- Composer dock context gauge (issue #77): the percentage now uses the
  harness's `usage_update` readout (`used` = final prompt size, `size` =
  the real model window) instead of accumulating per-prompt usage over a
  model-name guess, which over-counted every step's full context and
  pegged at 100% early. Without an authoritative readout the gauge is
  hidden rather than guessed, and `stats-view` no longer depends on
  `acpSessionStatus`.
- Chinese locale gaps (issue #77): composer `ctrl+shift+a`/`shift+tab`
  hint labels (`steer`, `shell`), the run-state notes (starting runtime,
  cancelling, sending images/followups, queue paused) and the native
  agent rail (Agents/History/expand/close hints) now render in Chinese;
  the composer key hints also drop the brand accent and match the light
  tertiary tone of the stats dock readout.
- User-visible product strings say `martty` instead of the legacy
  `dsh-tui` name (quit/keys descriptions, welcome version row, auth
  hint); filesystem paths, settings file names, env vars and the
  `dsh-tui` compatibility alias are unchanged (issue #77).

- `/status` on runs without a Client tree (demo, standalone painter) now
  opens the same popup as `/keys`, `/help` and `/session` instead of pushing
  into the scrollback: directly after startup the transcript was hidden
  behind the welcome banner, so the command appeared to do nothing until a
  conversation dismissed the banner (issue #53).
- `ctrl+shift+k` (and vim `dd`) on the last line of the draft now
  removes the whole line — including its newline, so the line above
  becomes the last one — and lifts the cursor onto it; repeated presses
  keep deleting upward. Killing a middle line still merges the next
  line up (issue #63).
- Pasting multi-line text into the composer keeps its line structure
  instead of flattening every newline into a space; CRLF and CR-only
  line endings (iTerm2 et al.) are normalized to plain rows too
  (issue #54).
- IME candidate/composition popups (e.g. the first Chinese character typed
  into an empty composer) now anchor at the input caret again: the hidden
  hardware cursor is repositioned onto the painted caret cell after every
  frame instead of being left wherever the last diff write happened
  (issue #66).
- Table frames no longer show gaps in the vertical borders when a palette
  aliases `border` onto a body gray (Ayu: border == fg_secondary): the
  two-tone body pass no longer repaints box-drawing characters, so the
  hand-drawn `├─┼─┤` junction rows between table rows match the frame
  (issue #68).
- Scrolling the `/keys` popup or the chat transcript no longer leaves
  irregular black blocks on screen: orphan halves of wide (CJK) characters
  survived because the frame diff considered those cells unchanged; both
  scroll surfaces are now marked `CellDiffOption::AlwaysUpdate` so every
  drawn frame rewrites them (issue #38).
- Esc no longer freezes the TUI when the agent runtime closes its stdout but
  keeps running: the frame reader no longer holds the child lock across a
  blocking wait, so the hard interrupt can always SIGKILL it.
- A failed agent spawn (e.g. a missing `--agent` binary) no longer crashes
  the client process with an uncaught exception; the transport sees EOF and
  pending requests fail instead of hanging, and a later apply retries the
  spawn instead of reusing the dead child.
- Pressing space on an agent elicitation multi-select field with zero
  options no longer panics the TUI.
- Backspace/Delete with an active composer selection (shift+arrows, vim
  `x`/`X`) now delete the whole selection instead of a single character.
- `terminal/wait_for_exit` no longer hangs forever when the exit
  notification fires between the status check and the await (lost wakeup).
- Esc pressed with no in-flight turn no longer poisons the next prompt
  (whose result would be swallowed and misreported as interrupted).
- `--dump-frame` no longer swallows the following CLI flag when its
  optional `[WxH]` argument is omitted.
- Scrolling in the same event burst as jump-to-top no longer teleports the
  viewport from the top of the scrollback to just above the tail.
- Sending an image prompt on a transport without image support now reports
  an error and returns to idle instead of wedging in the Starting state
  with a queue that never drains.
- User message bubbles no longer overflow the chat pane by two cells, which
  clipped the last visible character of every wrapped CJK line.
- Review/info popups no longer repeat their title (issue #85): `/plan-view`
  moves the `Plan n/m` counter into the popup window title, and the
  in-body `## …` headings were dropped from `/plan-view`, `/keys`, `/help`,
  `/session` and `/status` — the popup border already names the window.


- The composer input now supports the mouse: left-click places the caret at
  the clicked character (blank space past the text snaps to the end), and
  left-drag selects a text span that is copied to the clipboard on release,
  with the highlight persisting until the next click or Esc. CJK/emoji
  double-width characters are handled cell-accurately: the caret splits a
  wide char at its midpoint and a drag covers it whole. Mouse actions never
  trigger submit, history recall or slash-completion selection.
- `Ctrl+U`, `Ctrl+K`, and the corresponding macOS line-kill shortcut now
  delete only to the current rendered line boundary instead of truncating the
  entire multiline composer draft.
- The composer caret no longer flickers while the transcript scrolls (agent
  streaming auto-follow, or scrolling yourself). The caret is now painted as
  a buffer cell — a steady reversed block that rides the frame diff — and
  the terminal's hardware cursor stays hidden for the whole session, instead
  of being hidden for the entire frame write (long during scroll redraws)
  and re-shown at frame end. Elicitation form fields use the same cell
  caret; the old hardware-cursor position and the redundant `▏` insert mark
  are gone. Frames still apply as one synchronized update (DECSET 2026).
- Image thumbnails and the pixel pet no longer re-send their whole PNG to
  the terminal on every move: each kitty image is transmitted once under its
  image id, and viewport scrolls (thumbnails) or composer-height changes and
  idle↔working toggles (pet) re-place it with a small `a=p` placement
  command, dropping the previous placement only after the new one exists so
  nothing blinks out mid-scroll. The pet's ~43KB sprite retransmit on every
  long-draft wrap boundary is gone. All kitty writers now share one set of
  protocol primitives, and the pet's screen anchor is recorded by the frame
  draw itself instead of being recomputed in main.

### Added

- Multi-session parallel management (issue #94): one ACP connection now
  drives several sessions concurrently. Once a second session exists, a
  native tab strip appears at the top — one tab per session with a running
  indicator (spinner on the viewed tab, `●` in the background) and a `✓`
  completion badge for sessions that finished while in the background;
  left-click a tab to switch. `/new` and `/resume` now park the current
  session instead of discarding it: switching back restores its transcript,
  prompt queue, modes, and subagent panels exactly as left, while background
  sessions keep folding their `session/update` events into their own
  transcripts (the event router also no longer lets foreign-session events
  leak into the viewed transcript). Prompts, steers, interrupts, and
  per-session queues are addressed by session id, so turns on different
  sessions run truly concurrently.
- `scripts/acp-multi-session.smoke.mjs`: opt-in smoke check that the
  spawned dsh-acp agent drives concurrent sessions over one ACP connection
  (consumes a small amount of model tokens; not part of `npm test`).

- Fast local build profile `devlocal` (debug codegen, incremental) for
  `scripts/devlocalinstall.sh`: the local install/build loop no longer
  pays the fat-LTO release build (`DSH_TUI_CARGO_PROFILE=release`
  restores the shipped config). The npm bundles keep the fat-LTO release
  config untouched.

- Standalone harness registry and discovery: `martty harness list` shows saved
  entries, the bundled DSH runtime, and executable `*-acp` / `*_acp` commands
  on `PATH`; `harness add` saves a named command and repeated arguments, while
  `harness use` persists the active entry in `$MARTTY_HOME/settings.json`.
  The built-in Client Plugin adds `/harness` and `/harness <id>` as the third
  entry point, using the native TUI single-select overlay and the same registry.
  Standalone startup now resolves `--agent` → `DSH_TUI_AGENT` → the saved
  `activeHarness` → the bundled default. Selection applies on the next launch,
  which creates a fresh ACP session; sessions never carry across Harnesses and
  profile-owned Host runtimes and sessions are unchanged.
- The `@file` mention browser now follows the typed query across the
  tree: the listing is live-filtered to matching names (exact > prefix >
  contains > subsequence, `../` always kept so a filtered view can back
  out), and when the filter leaves nothing in the current directory a
  bounded search (max 3 levels, skipping `.git`/`node_modules`/`target`-
  style trees) hops the browser to the closest entry and selects it —
  typing `@abc` jumps to `docs/abc_ref.md` without a path prefix, and
  continuing to type keeps the browser there. An empty match leaves the
  frame up with a no-match hint instead of hiding the menu.
- A mouse-only expand affordance now sits on the composer card's
  top-right frame border (issue #92): an always-visible `⛶` glyph that
  highlights on hover and pins the input to the amplified height (about
  5/8 of the main area) on click; clicking again restores the
  draft-following auto height. The glyph lives on the cap row, outside
  the text well, so a full draft never hides it. It has no key binding
  and never moves the caret.
- New gallery palette pack `tomorrow` (dark from Tomorrow Night
  Bright, light from Tomorrow), sourced from
  terminalcolors.com/themes/tomorrow. It registers at Client boot as a
  sibling `inject = ['tuiTheme']` row and `/theme tomorrow` covers it.
  Both terminalcolors variants export bright black as `#000000`
  (equal to the dark background, darker than the light foreground), so
  secondary text/border take the Tomorrow family's canonical comment
  tones (`#969896` dark / `#8e908c` light) and panel/chip take the
  selection background (`#424242` / `#d6d6d6`), following the
  solarized/everforest readability precedent.
- New gallery palette pack `one` (dark from One Dark, light from One
  Light), sourced from terminalcolors.com/themes/one. It registers at
  Client boot as a sibling `inject = ['tuiTheme']` row and `/theme one`
  covers it; dark/light follows the existing packs. Three adaptations
  in light mode, all sourced from the One family's canonical syntax
  tones because One Light's terminal export lacks them: secondary
  text/border take the comment gray (`#5c6370`) instead of collapsing
  onto `panel`'s `#bbbbbb` (which made picker dialog text unreadable),
  `warn` takes the orange constant tone (`#c18401`) instead of the
  export's pale tan (invisible as the approval dialog border on the
  panel), and `hint` takes the aqua tone (`#0184bc`) because the export
  maps cyan and green to the same swatch, colliding with `ok`. One
  Dark's inverted selection also makes the user bubble light-on-dark in
  dark mode and dark-on-light in light mode, straight from the source
  selection swatches.
- `@file` mentions in the composer (issue #62): typing `@` at a word
  boundary opens a workspace file browser (ratatui-explorer) above the
  input. The query's directory prefix descends as you type (`@src/m` opens
  `src/` and jumps to the first `ma*` entry), `↑/↓` move, `Tab`/`→` drill
  into a directory (rewriting the token to `@dir/`), `←` goes up, `Enter`
  picks (`@path`, `@"path with spaces"` quoted automatically, directories
  keep their trailing `/`), `Esc` dismisses the token until its text
  changes, and `ctrl+h` toggles hidden files and directories. Emails and
  URL hosts never trigger; the `@"…"` form allows
  spaces and keeps the quote open while drilling. The browser colors from
  the active theme tokens (panel/border/fg/brand/chip_bg), so palette
  packs and both UI presets apply.


- The light/dark theme mode (`ctrl+t`, `/theme toggle`) now persists to
  `settings.json` (`themeMode`) and is restored on the next launch; an
  explicit `--theme <dark|light>` flag still overrides it for that run
  (issue #63).
- A gallery palette saved via `/theme <id>` (ayu, iceberg, …) is
  re-activated on the next launch: the static gallery packs register with
  no owner, so the boot restore pass now activates the saved pick after
  they are all registered (dynamic packs were already restored by
  `tui-local-plugins`) (issue #63).
- Martty prints the live session id on stderr (`session <id>`) when the
  TUI exits, so a later `--session-id <id>` can resume the same
  conversation (issue #63).
- The dock bar no longer advertises `/keys` in the shortcut hints — the
  keymap lives in the tip banner and the `/keys` modal itself, and the
  empty state now stays quiet (issue #63).
- `/plugins` now renders the static Host plugin inventory as a two-level
  tree grouped by provider (npm scope) → plugin name, using the
  tui-tree-widget crate: every provider branch opens expanded by default,
  ↑/↓ move the selection, ←/→ or enter fold/unfold a branch, pgup/pgdn,
  home/end and the mouse wheel scroll, esc closes. Leaves keep the
  enabled/fiber-phase meta of the old flat picker (issue #49).

### Changed

- Transcript rendering now caches each cell's body lines and re-renders only
  the cells that actually changed (streaming deltas, tool results, width,
  theme or expansion drift). Spinner ticks and unchanged frames no longer
  re-parse the whole scrollback: measured ~12.6x faster idle frames and
  ~4.3x faster streaming frames on a seven-message markdown transcript,
  with the gap growing as the conversation grows.
- `/help` and `/session` now open the same popup dialog as `/keys` instead
  of pushing markdown into the scrollback; the transcript stays untouched
  (issue #49).
- Popup dialog bodies (keys/plan-view/status and friends) are indented one
  level from the border, and markdown wraps one level narrower so
  continuation lines stay aligned (issue #49).

## [0.2.24] - 2026-08-24

### Fixed

- TUI Client process now converts SIGTERM/SIGINT/SIGHUP into an orderly
  `process.exit`, so the Rust painter is always torn down (it is killed from
  the Client's `exit` hook). Previously the Host runner's SIGTERM terminated
  the Client without running `exit` listeners, orphaning the painter holding
  the TTY — shutdown appeared to hang until the terminal was closed.


### Added

- New gallery palette pack `kanagawa` (dark from Kanagawa Wave, light from
  Kanagawa Lotus), sourced from terminalcolors.com/themes/kanagawa. It
  registers at Client boot as a sibling insert row and is switchable via
  `/theme`.
- New gallery palette pack `catppuccin` (dark from Catppuccin Mocha, light
  from Catppuccin Latte), sourced from terminalcolors.com/themes/catppuccin.
  It registers at Client boot as a sibling insert row and is switchable via
  `/theme`.
- New gallery palette pack `ayu` (dark from Ayu, light from Ayu Light),
  sourced from terminalcolors.com/themes/ayu. It registers at Client boot
  as a sibling insert row and is switchable via `/theme`.
- New gallery palette packs `everforest`, `iceberg` and `solarized` (each with complete dark and light
  variant maps), sourced from terminalcolors.com/themes. They register at
  Client boot as sibling insert rows and are switchable via `/theme`.
- UI Presets now compose multiple UI Plugin contributions behind one
  persistent `/ui` choice. Builtin `default` (Martty) and `deepseek` presets
  each fill independent `welcome.hero` and `welcome.info` slots; dynamic
  Client Plugins can register additional compositions through `tuiPresets`.
- Bare `/ui` now opens a native preset selector. The composer also reserves
  the empty stats footer row until session usage arrives, avoiding a layout
  jump after the first response.
- The composer is now one rounded box: the cap row (`Tip` / plugin input
  dock / `·` workspace title) and the entire input surface (input well +
  meta row) share a single rounded rectangle, so the input text is fully
  enclosed by the frame. The cap is exactly one row — the plugin input
  dock (PLAN summary) wins the row over the tip line whenever both could
  appear, so PLAN + TIP never stack. The meta row (agent / permission /
  model chips) rides the box's bottom border (`╰⚙ … ╯`) instead of an
  inner row, so the box costs no extra rows and the input well is taller.
  The running-state glow now replaces the box's left border. Short
  terminals (below the cap threshold) keep the previous borderless
  composer.
- The composer stats dock is back: `conversation.composer.dock` (the
  `Cache hit` / token / TTFT readout) rides below the composer box on
  terminals tall enough, fed by the restored built-in `stats-view`
  Client Plugin; the `/liang` pet command and its pixel companion (kitty
  sprites + half-block fallback) are back too, perched inside the box's
  bottom-right corner. The `/logo` command stays removed — the banner is
  the Martty lockup.

### Fixed

- Switching `/ui` presets no longer returns an active conversation to the
  Welcome screen; preset slot updates now change only the Welcome content.
- `/theme` completion now matches its Theme Plugin picker, including stopped
  plugins that can be restored. Dark/light mode remains on `Ctrl+T`, which now
  also works while the Theme picker is open.

### Changed

- `/plan-view` 的审阅界面重做：`items` 型 plan 现在以单条 markdown 任务
  列表节点渲染（`## Plan · n/m` 标题、`- [x]`/`- [ ]` 状态框、进行中
  加粗、取消/失败删除线、priority 后缀），走完整 markdown 管线；审阅
  面板在宽终端上可扩到 2/3 屏宽（原 84 列封顶），滚动与关闭语义不变。

- The composer meta row now leads each chip with a small dot (`· Standard
  · Workspace Write …`) instead of emoji glyphs (`⚙ ⛨ ⚖ ⌁`); color still
  carries the meaning (full access turns warn).
- `/help`, `/session`, and `/keys` now share one output style: each
  renders through the transcript's markdown pipeline as `## name` with
  single-column markdown lists: one `- label · value` item per fact or
  binding, grouped by `###` for the keys map.
- `/session` shows the full turn profile folded from the same ACP facts
  as `acpSessionStats`: turns, steps, LLM vs tool time, TTFT average,
  and output throughput, with token counts compacted to K/M.
- New `/status` command: a compact single-list readout of the run state
  plus ACP facts (agent connection, authenticate state, session binding,
  server banner) and the key session facts (model, effort, agent,
  permission, plan, tokens, turns/steps, LLM/tool time, TTFT average,
  throughput). Live runs render it through the built-in `status-view`
  Client Plugin overlay: run-state facts come from the new
  `acpSessionStatus` Client service, and every token/turn/step/timing
  figure comes from `acpSessionStats.current()` — the same snapshot the
  composer stats dock renders, so the two readouts can never drift apart.
  The Rust painter no longer reads its own transcript accumulators for
  `/status` (a lean fallback keeps demo/standalone runs working with
  run-state facts only); `/session` keeps the full runtime detail, and
  both show the reasoning effort when set.

### Fixed

- The bundled ACP runtime is now `0.4.17-beta.0`, where ACP profiles own
  their complete `agent-presets` and `cordis-host-runner` service closure.
  Permission switching and command execution therefore stay compatible
  across current dsh hosts without a TUI-side host monkeypatch.
- The plan review window (the ACP elicitation form the agent opens with
  `exit_plan_mode`) now renders the plan markdown through the full markdown
  pipeline instead of truncating raw source lines: headings lose their `#`,
  task-list checkboxes become `✓`/`○` status glyphs, tables and code blocks
  keep their layout. The detail pane scrolls with PageUp/PageDown/End and
  the mouse wheel, the stored offset is normalized to the visible content so
  scrolling back up works after `End` (previously it stayed pinned at the
  bottom), and the Approve / Keep planning answers stay pinned below the
  pane; the title bar hints the scroll keys when the plan overflows it.
- The plan review (`/plan-view`) task list no longer reads as raw markdown:
  `- [x]` / `- [ ]` checkboxes render as status glyphs (`✓` in the ok color
  for completed items, `○` in the caption color for open ones) through the
  full markdown pipeline — the same applies to task lists in agent replies.
  Continuation lines keep hanging under the shorter glyph prefix.
- The plugin view overlay scrolls with the mouse wheel (previously wheel
  silently scrolled the chat underneath), and arrow keys scroll even when
  the terminal reports them with modifier bits (kitty keyboard protocol).
  `End` jumps to the bottom and overscroll clamps to the last content row
  instead of showing blank space; the title bar now hints
  `↑↓/wheel scroll · esc close`.
- Local `!` commands now share one shell for the lifetime of the TUI session,
  so working-directory changes, exported variables, and other shell state
  persist across invocations. Commands remain client-local and start in the
  configured workspace.
- Linux x64 packages now ship a statically linked musl binary instead of a
  binary tied to the Ubuntu 24.04 glibc version. Release CI verifies the ELF
  artifact has no dynamic program interpreter and runs it on Ubuntu 20.04
  before packaging it.
- Every picker (`/resume`, model, mode, theme, permission, subagent, auth,
  plugin) now scrolls when the rows overflow the terminal: the visible
  window follows the selection instead of clipping the tail out of reach,
  and an inline scrollbar appears in a gutter column inside the popup's
  right edge, leaving the rounded border intact. `page up`/`page down`
  jump a screenful and `home`/`end` pin to the first/last row; `↑`/`↓`
  keep wrapping. The selected row is now highlighted across its full width
  (soft chip background behind marker, label, meta and the row tail — the
  meta text steps up from caption gray on the highlighted row) instead of
  only the label column. The picker viewport now comes from ratatui's own
  `Table`/`TableState` (selection column, full-row highlight, and
  follow-window scrolling), replacing the separate `tui-widget-list`
  dependency.

### Changed

- The startup banner now shows the **Martty** lockup (figlet `ansi_shadow`
  block logo on wide terminals, degrading to the small figlet variant and
  then plain text) tinted with the brand belly tone, and the hero line
  shows the project URL `https://martty.sh` instead of the old whale +
  slogan. The TUI's block-ASCII whale art and its generator
  (`src/logo_data.rs`, `scripts/gen_logo.py`) were removed; the website's
  own whale visualization keeps its data.

- `/keys` is no longer a hand-written text wall: the shortcut map is now
  derived from the keymap table (`src/input/keymap.rs`) and rendered as
  markdown through the transcript's markdown pipeline — one GFM
  box-drawing table per group (`send · interrupt`, `scroll · navigate`,
  `edit · readline`, `app shortcuts`, `mouse`) with `[empty]`/`[typing]`
  context tags for dual-use keys and platform-appropriate chord spellings
  (⌘/⌥ vs ctrl). Notices gained a markdown render path (`/keys` is the
  first consumer); tables truncate with an ellipsis on narrow terminals
  instead of breaking mid-line. Anti-drift tests assert every `Action` is
  documented and that every displayed chord resolves back to its action
  through `classify()`; previously undocumented bindings (`ctrl+q`,
  `shift+enter`, `shift+tab`, `ctrl+v`, …) are now listed. `/help` stays
  the command overview; `/keys` is the complete key map.
- `/resume` picker rows now lead with the session's human handle — the
  harness-generated `session/title` (falling back to the first real prompt)
  — instead of the full UUID; the meta column carries the 8-char id prefix,
  relative age and turn count, and the picker title shows how many sessions
  are listed. Label and id columns use fixed display widths (CJK-aware) so
  rows align vertically. ACP `session/list` rows are enriched with the same
  local summaries (turns, age, prompt) when the session log is on disk.
- Markdown rendering now runs on `tui-markdown` (pulldown-cmark) instead of a
  hand-rolled line scanner: proper CommonMark + GFM parsing (nested lists,
  reference links, footnotes, task lists, definition lists, math delimiters)
  with the DeepSeek palette mapped through a custom `StyleSheet`. The CJK /
  Latin two-tone body coloring, hanging list/quote indents, full-width rules,
  and box-drawing tables are kept, now with a `├─┼─┤` junction between every
  pair of table body rows; tables wider than the viewport now
  truncate with an ellipsis instead of re-wrapping cells, fenced code blocks
  render as framed boxes with a language label on the top edge, all code
  (blocks and inline spans) uses upright light gray on a lighter panel
  background, and image syntax renders as `[img] alt (url)`.

### Added

- Added an internal Creator Host overlay to the TUI package. It overlays
  `tui-plugin-development` onto the shipped `cordis` preset's standing scope
  without copying the preset, publishing another package, or using ACP for
  skill loading.

### Documentation

- Reworked the repository and npm README mastheads around the centered
  DeepSeek logo, product name, concise positioning, and a consistent badge row.

## [0.2.1] - 2026-08-14

### Fixed

- `dsh-tui --help` now names `ctrl+o` as the expand-output shortcut instead of
  the retired `ctrl+e` binding.

### Documentation

- Expanded the repository and npm READMEs to cover the current host-skill,
  multi-image, Markdown, input, run-state, and tool-view features.

[0.2.1]: https://github.com/openma-ai/deepseek-harness-tui/releases/tag/v0.2.1

## [0.2.0] - 2026-08-14

### Added

- Host skills in the slash menu (plugin mode): the runner's new `tui/skills`
  lists user-invocable skills through the same lens as the Web gateway's
  `skill.list` (preset-scoped registry, `isUserInvocable` filter); entries
  merge after the builtins (builtins shadow a colliding name), picking one
  lands the literal `/name ` and enter ships the line as an ordinary prompt
  — dsh-tool-skill's pre-step boundary injects the body host-side. The
  catalog refreshes on `/new` and `/mode`.
- Multi-image staging (grok-style): paste/`/image`/`/clip` stage up to 8
  images as literal `[image n]` tokens living *inline in the draft text* —
  rendered as chips (no icon), edited like text: backspace/delete on a chip
  cuts the whole token and un-stages that image, kills/history-recall
  reconcile the tray to surviving tokens. Hovering a chip (or parking the
  cursor on one) pops a grok-style preview: kitty thumbnail plus
  name/dimensions/size/type. Send order = token order; tokens strip out of
  the caption. The slash-command popup is capped at 12 rows with a
  selection-following scroll window and a position indicator.
- macOS physical-modifier rescue (grok-build's CoreGraphics side channel):
  bare arrows/backspace arriving while ⌘/⌥ is held get their modifier
  restored, so `⌘←`-style chords work in every terminal, kitty protocol or
  not.
- `DSH_TUI_KEYDEBUG=1` echoes each delivered key event in the tip row.

### Changed

- Input handling decoupled into `src/input/` (CG probe · normalizer · pure
  `keymap` table · line editor) and `src/attachments.rs` (tray model + strip
  geometry), all unit-tested; `App::handle_key` is now a thin dispatcher.
- OS-aware bindings: `⌘←/⌘→/⌘↑/⌘↓/⌘⌫`, `⌥←/⌥→/⌥⌫` (macOS),
  `ctrl+←/→/⌫` (linux/windows), full readline set (`^a/^e/^b/^f/^k/^u/^w`),
  expand-all moved `^e`→`^o`, `^u/^d` scroll only on an empty draft, unbound
  chords no longer type their base letter.
- Run state (`● idle` / spinner + phase + elapsed + queue depth) moved out
  of the composer to the transcript's always-last line, hugging the newest
  message (hidden on the landing banner); the composer meta row keeps only
  the mode chips, which now render cached workspace facts immediately.
- Measured accent vocabulary over the neutral base (“minimal, not
  monotone”): green for success/liveness (idle dot, finished tools, clean
  shell exits), amber for attention (queued, warnings, danger permission),
  gray-blue `hint` for informational text — the tip banner body and skill
  entries in the slash menu. Red stays errors-only; DeepSeek blue stays
  brand/actions.
- `!` local-shell blocks render as terminal cards: status glyph + a
  `$ cmd` chip header, output on full-width `code_bg` rows behind a
  gray-blue gutter, `exit N` in the error accent. Stale “ctrl+e” expand
  hints now say ctrl+o.
- The model chip now shows a fresh `/model` pick immediately: precedence is
  explicit pick → last streamed model → configured default (the pick defers
  back to the stream once a turn realizes it; `/resume` trusts the replayed
  stream).
- Mode facts (agent preset · permission · approval · effort) cache per
  workspace in `<session_root>/dsh-tui-modes.json`: chips and pickers show
  the last-known values on launch, `/new` inherits them, live host events
  overwrite and re-save. `plan` never carries over.
- Composer reorganized: the draft sits on top and a single bottom meta row
  carries run state · agent preset · permission (with its `⇧⇥` cycle hint)
  · approval/plan · contextual shortcuts · model · reasoning effort. The
  static shortcut-hints row is gone; the contextual hints are a state
  machine over (run state × draft): `⏎ send`/`⏎ command`/`⏎ shell` when
  typing idle, `esc interrupt` while running, `⏎ queue · ^x send now · esc
  interrupt` while running with a draft, and `^. keys` (new ctrl+.
  binding → `/keys`) when idle and empty.
- The tip banner fuses its rounded cap with the text row (`╭ Tip · … ─╮`,
  title-in-border): rounded corners kept, one row total.
- Image prompts now send every staged image as content blocks of one
  prompt (`tui/attach-image` per image, then a single `session/prompt`).

[0.2.0]: https://github.com/openma-ai/deepseek-harness-tui/releases/tag/v0.2.0

## [0.1.3] - 2026-08-14

### Fixed

- `dsh plugin add` no longer warns about missing `@deepseek-ai/*` peers. The
  runner imports host packages from the running `dsh` (`$DSH_HOME/profiles/node_modules`)
  instead of reinstalling them into the profile, and ships its own JSON-RPC
  transport because `dsh-sdk-protocol` is not on that fallback graph.

[0.1.3]: https://github.com/openma-ai/deepseek-harness-tui/releases/tag/v0.1.3

## [0.1.2] - 2026-08-14

### Fixed

- Closing the TUI no longer crashes the host Node process with unhandled
  `write EPIPE` on the JSON-RPC extra fds. The runner now treats those pipe
  errors as non-fatal, matching the stock SDK client, and skips flushing a
  pipe the native binary already closed.

[0.1.2]: https://github.com/openma-ai/deepseek-harness-tui/releases/tag/v0.1.2

## [0.1.1] - 2026-08-14

### Fixed

- The dsh profile runner is now ESM. A CommonJS runner that `require()`d the
  host's ESM packages raced Cordis's parallel `import()` and crashed Node 24
  with `ERR_REQUIRE_ESM_RACE_CONDITION` on `dsh --profile tui`.

[0.1.1]: https://github.com/openma-ai/deepseek-harness-tui/releases/tag/v0.1.1

## [0.1.0] - 2026-08-14

### Added

- Terminal-native DeepSeek Harness client built with Rust and ratatui.
- dsh profile bundle and standalone SDK JSON-RPC runtime modes.
- Streaming reasoning, tool calls, subagent activity, usage, and durable session
  resume.
- Host model, agent preset, permission preset, and plan-mode controls.
- Dark and light themes, mouse selection, routed clipboard support, and the
  optional `/liang` pixel companion.
- Native npm binaries for macOS arm64, macOS x64, Linux x64, and Windows x64.
- Tag-driven npm Trusted Publishing with provenance and GitHub Releases.

### Changed

- Installation now uses the unqualified npm package name and resolves through
  the `latest` dist-tag.
- Project and npm documentation now lead with quick start, supported platforms,
  runtime-mode differences, and troubleshooting.

[0.1.0]: https://github.com/openma-ai/deepseek-harness-tui/releases/tag/v0.1.0
