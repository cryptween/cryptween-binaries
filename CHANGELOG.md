# Changelog

All notable changes to the Cryptween project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-20

### Added
- **Windows installer** (`Cryptween-Setup-<version>-win-x64.exe`): installs the app and the Cryptween local service (daemon), with its own Node runtime and the contracts, for the current user and without administrator rights. It checks the service port (8754 by default) and offers a free one when it is taken, starts the service when you sign in to Windows (scheduled task `\Cryptween\Daemon`) and starts it right away. Reinstalling keeps the port and the settings; uninstalling asks whether to delete the data, and keeps it by default. Silent install: `/S`, `/PORT=`, `/NOAUTOSTART`, `/NOSTART`, `/D=`
- The installed app finds the local service by itself: it reads its address and client token from `~/.cryptween/daemon.json`, written by the installer, and starts the service again when it stops. The service answers only this computer and only the Cryptween app
- **Beta installers** (built with `IS_BETA`): a page to change the sharing server and the identity provider (production prefilled) and an option, on by default, to accept exchange sandbox (testnet) accounts
- **Local service accounts**: before using the app you log in to the Cryptween local service or create an account (the first one is the admin). The password follows a policy shown as a live checklist. Password recovery without email: a recovery code shown once when the account is created, "Forgot your password?" on the login, change password and a new recovery code in the Account window, and a Users window where the admin resets passwords
- **Blockchain tab** with the wallet held by the local service: add a wallet (network, name, private key, optional RPC), register it on the blockchain and see its balance and user contract. The private key goes straight to the service; the app never stores it. Collective, Market and Trading Rooms open when the wallet is registered
- **Market structure from the Cryptween server**: the Market Structure window reads the readings computed by the server, with when they were computed and why one is delayed, partial or unavailable, instead of calling the exchanges (`MARKET_STRUCTURE_SOURCE=direct` keeps the local engines; their futures data can come from the server too, `MARKET_STRUCTURE_DERIVATIVES_SOURCE`)
- **Licenses and services** in the Blockchain tab, for a registered wallet: sub-tabs Licenses and Services. My licenses (activate, extend, renew an expired one, reset) and the public licenses; Buy license. A dialog shows the live price of the chosen months and services and the balance, asks to confirm the payment and waits for the transaction. The services are a list with a checkbox each. Prices are shown in the network's coin, as registered on the blockchain and paid by the transaction, and in USD at the coin's rate (the median of several public sources, read by the daemon); the rate and its sources are shown too. The local daemon reads the contracts and sends the transactions; it refuses a price above the confirmed one
- **Horizon and intent of positions**: the daemon tags every position with its horizon (short, medium, long term, or no expiry) and intent (directional or hedge). Portfolio shows them as columns, next to the pattern
- **General and individual trading rooms**: each shared position is in its general room (type, pattern, symbol) and in an individual room (plus horizon and intent), each with its own MAV, risk, sentiment and conversation. A balance (`COIN`) has only the general room. The Trading Rooms list starts with the general rooms: the "+" of each one opens its individual rooms, with a dot when they have unread messages, and a filter shows all, general or individual; the list of assets to watch also starts with the general ones. The Intelligence Map shows either the general or the individual rooms as bars
- `src/shared/positionRoom.ts`: one place for the room key, the server routes, the conversation name, the pattern direction and the readable labels of patterns, horizons and intents

- **Following on the blockchain**: the Following tab reads who you follow from your contract on the blockchain. Following a trader, editing the nickname and unfollowing are transactions paid by the wallet, and the dialogs say so. The daemon reads the summaries of that list
- **Plans in the Following tab**: without a plan it says so and offers to buy one, to activate the one bought or to renew the expired one. The basic plan shows "Following 2 of 3" and that its list of traders stays the same for 24 hours: a trader followed in the place of another one starts when the list is renewed, and the tab says when, before and after the change. Pro has no limit and no notice. The limits come from the summary server, never from the app
- Each followed trader without a summary says why: waits for the next list, does not let you see it, or is not sharing
- **Basic or Pro when buying a license**: the dialog groups the two plans of each feature, with their limits, and takes only one of them. "Upgrade to Pro" adds it to the running license for the time it has left, and the dialog says that extending that license before it expires pays for both plans
- **Watch without sharing** in the Collective Layer: read the summaries of the network, the general one and each exchange's, and the assets you choose, without sharing your positions. Without a plan it says so and offers to buy, activate or renew one. The basic plan takes a few assets, kept for 24 hours: an asset chosen in the place of another one shows when it starts. Pro reads all the assets. The choice is kept until "Stop watching"
- **Traders and followers of another blockchain**: "Follow a trader" and "Add a follower" ask for the blockchain where that wallet is registered, which can be different from yours. Each trader and follower shows its blockchain, and the same address on two blockchains is two traders. The first one you add on a blockchain takes two transactions, and the dialog says so
- **Stablecoin rooms explain their MAV** in the Intelligence Map: "Moving on its own" reads "Doesn't apply", and the card says why: the coin is pegged to a currency (the US dollar, the euro), so its price doesn't move on its own; "Who's in a hurry" still shows how fast traders move money into or out of it
- **Data permissions** (a button beside "Follow a trader" in the Following tab): who sees the summaries you share, in one sentence, the "Let anyone follow me" checkbox and, without it, "Manage followers" to add, edit and remove them. These permissions are always saved on the blockchain

### Changed
- **The daemon shares, also with the app closed**: the Cryptween daemon uploads the summary and the chosen positions, and goes on until you stop. The app finds what is being shared when it opens. Everything of the collective layer (aggregates, MAV, risk, sentiment, market) is read through the daemon: the app no longer talks to the sharing server nor to the identity provider
- **No limit of positions**: every position chosen is shared and reported (it was up to 200), and Pro reads any number of chosen assets (it was up to 500)
- Stopping the portfolio tracking no longer stops anyone's sharing: without current data nothing is uploaded after a few minutes, and it goes on by itself, with the same positions, when the tracking starts again
- Removing the wallet turns off its sharing, following and watching: added again, it starts with nothing on
- **The followed summaries come from the daemon**, all in one call. The app no longer asks the sharing server for them one by one, nor simulates them
- **The license is picked automatically**: sharing and following use the license the daemon selects for the wallet, its own or a public one, instead of fixed license numbers. Without a valid license nothing is uploaded or read
- The services follow the blockchain: Follow Users and Follow Users Pro, Get Aggregates and Get Aggregates Pro. Follow strategies is out
- A wallet on polygon (blockchain id 0) no longer sees simulated numbers for the traders it follows
- **Following tab**: "Data permissions" and "Follow a trader" at the top, then the traders you follow. "Follow a trader" adds one trader at a time, each card has Edit and Unfollow, and the empty state explains what following shows and that each trader chooses who sees their summary. The "Manage Users" list editor and the "Stop Following" button are gone: the list lives on the blockchain now
- **One wallet per account**: the Blockchain tab no longer adds a second wallet or switches the active one. The wallet is the identity used to log in to the Cryptween servers; to use another one, remove it first
- **Blockchain tab**: the Account card shows the registered tag and the "Remove wallet" action; the separate Wallet card that repeated the address, the network and the tag is gone (it stays only for a wallet that cannot be shown as an account)
- **Login**: the password field warns when Caps Lock is on
- **Option patterns** `LONG_CALL`, `SHORT_CALL`, `LONG_PUT` and `SHORT_PUT` replace `CALL` and `PUT`. Intelligence Map bars point up for bets on the rise (`LONG`, `COIN`, `LONG_CALL`, `SHORT_PUT`) and down for bets on the fall (`SHORT`, `LONG_PUT`, `SHORT_CALL`)
- The positions upload sends only the exchange rows, with horizon and intent and the fields the sharing server accepts; the server builds the cross-exchange rows. Positions without both tags are not shared
- Global room totals (crowding, participation, conviction) and "Your Contribution" count general rooms only, so a position is not counted twice
- The choice of positions to share is unchanged: it covers every horizon and intent of the position
- The pattern badges of Portfolio and the share selection use one stylesheet (`styles/positionBadges.css`); they had different colours for the same classes
- **Portfolio from the Cryptween daemon**: exchanges, credentials and portfolio data (summaries, positions, aggregates) now come from the local daemon, which collects every exchange account automatically
- The exchange accounts panel lists the exchanges the daemon allows and builds the credential form from each exchange's schema (passphrase only where needed); saved secrets come back masked and must be typed again to change a credential
- Sandbox (exchange testnet) credentials are offered only when the local service accepts them: in development, or in a beta install with the option on (it says so in `/v1/health`)
- **Portfolio** shows every section from the start (total value and chart, cross-exchange summary, summary by exchange, positions and aggregates), empty until the data arrives; the key icon is now a labeled **Exchanges** button
- The sentiment of a trading room shows positive, negative and neutral and the message count for each timeframe, as the Collective tab does, instead of one fused score that was always about 0.33
- **Downloads**: each release publishes the Windows installer, the Windows portable zip (one more release, for older copies to update) and `checksums.txt`. Release candidates (tags `-rc<number>`) are published as pre-releases and never offered by the app's update check; the approved one becomes the final release with the same files, not rebuilt
- Start/Stop Tracking is shown only to the daemon admin and starts or stops collection for every user; other users see the tracking state. Exchange accounts can be changed while tracking runs
- Closing the app logs out of the daemon account: the session is kept in memory only, its refresh token is revoked on quit, and the session file of earlier versions is deleted
- The packaged app always uses the production configuration. `APP_ENV` and the beta profile are gone, and the build no longer writes `API_BASE_URL`, `IDP_BASE_URL` or `SIM_USE_*` into the packaged `.env`

### Fixed
- **Trading Rooms login with the wallet**: the first login of a wallet failed after registering it, because it reused the signature of the registration; each operation now has its own signature from the daemon. Every wallet was registered with the same email, so the chat server accepted only the first one; no email is sent now. The login error shows the reason given by the server or the daemon
- **Collective Layer without data**: when the collective values stop arriving, a notice at the top says since when and why. The collective totals never received read `—`, not `$0.00 (0 users)`
- The red buttons (Unfollow, Remove…) had no background: the `--color-error` they use was not defined
- A negative profit of a followed trader reads `-$20.00`, not `$-20.00`
- Secrets written to the packaged `.env` were cut at their first `$`; they are now written literally

### Removed
- `JWT_SECRET`, `API_BASE_URL`, `IDP_BASE_URL`, `SIM_BLOCKCHAIN_ID`, `SIM_USE_SHARING_SERVER`, `SIM_USE_IDP` and `UPLOAD_METRICS_ENABLED`: they were for the direct connection to the sharing server. The build needs no `JWT_SECRET` secret anymore
- `getUserAllExchangePosition` (unused) and the unused copy `docs/daemon.js`
- The mocked portfolio (`MOCK_PORTFOLIO_OPTION`, `MOCK_BEHAVIOUR_INTERVAL_MS`) and the Reset Portfolio button
- The in-app portfolio tracker and its locally stored exchange credentials (`ALLOW_TEST_CREDENTIALS` is gone too)
- **Beta mode**: the curated sharing allow-list (only spot and futures on BTC, ETH and BNB from Binance and Coinbase) and its notice in the Collective layer. Every position the daemon collects can now be shared, subject only to the minimum value (`MIN_SHARING_POSITION_USD`). `BETA_VERSION` and the unused `BETA_VERSION_SECRETS` are gone
- The "This is an early version" onboarding slide and the "Following is open in beta" notes
- **macOS and Linux packages**: they are not published until they have an installer with the local service, which the app needs
- The random wallet the app generated, and the old credential modal (`encodeWallet`, `betaVersionSecret`): the wallet is held by the local service
- The `@` tags of the `@lynah` bot (`@today`, `@last_week`, `@sentiment`, `@fear_greed`, `@help`...) in the trading rooms: the bot is now asked in plain language and takes the period and the data from the question. The `@lynah` help, the room banner, the message box and the Rooms tab show example questions instead. The room metrics still go with each `@lynah` message

## [0.2.0] - 2026-11-10

### Added
- **Portfolio tracking controls**: Start/Stop Tracking button in the Portfolio header, next to a key button that opens the exchange accounts panel
- **Portfolio value chart**: selectable time window (15m / 30m / 1h / 3h / 6h, default 1h)
- **Share all positions** option on the position selection screen
- **Trading Rooms categories**: conversations are classified by the chat server's `cryptween_type`; normal conversations go to "My Rooms" (owned) or "Cross Rooms", trading rooms stay under Cross-Exchange, Exchange Summaries and Positions
- Trading rooms the sharing server fails to update keep their last metrics, and are flagged "not updated" only after `TRADING_ROOM_STALE_AFTER_ERRORS` consecutive failed updates (default 3), so a momentary network failure is not reported. Each shared aggregate/summary tracks its consecutive errors (`errorCount`, `errorSince`), reset by the next good update
- Intelligence map bar tags show the instrument (SPOT, FUT, PERP, OPT…) next to the pattern, and the legend lists the abbreviations
- Mock portfolio simulates user behaviour (enter / increase / reduce / close / switch spot ↔ future) every `MOCK_BEHAVIOUR_INTERVAL_MS` (default 10 min)
- Shared logger for the main process and all renderers: console in development, errors only (rotated `main.log`) in the packaged app
- Runtime validation of IPC payloads (`ipcValidation.ts`); unknown exchanges are rejected
- Identity-provider connection errors are now shown to the user
- Per-message sentiment scores (positive / negative / neutral) in Trading Rooms chat bubbles
- Logout button in the Trading Rooms window, with a signed-out screen and "Sign in again"
- Trading room metrics refresh every 5 seconds, so the rooms window stays in sync with the daemon
- @lynah messages carry the room's current metrics (sentiment, and MAV for position rooms); new timeframe tags (`@last_N_*`, `@range_*`, `@date_*`)
- Sentiment and trading risk polled from their own sharing server endpoints, plus global MAV readings for summary rooms
- Beta sharing restricted to a curated set of positions, with a one-time notice in the Collective layer
- Minimum position value for sharing (`MIN_SHARING_POSITION_USD`, default $10), with a notice on the position selection screen
- Click a bar, the origin or an exchange on the MAV map to pin it to the metrics panel
- Comprehensive README.md with full documentation
- Shared React Error Boundary with a reload fallback across all four renderers
- Welcome image background for InsideNotSharing screen
- Previous button in onboarding slides for backward navigation
- Information tooltips on AccessBadge with hover explanations
- Balance metric to Collective Layer contribution summaries
- Beta clarification messages for Following feature across all screens
- Footnote support in LockedState component for contextual information

### Changed
- **Beta builds use the hosted servers by default**: the packaged beta now connects to the sharing server and the identity provider (`SIM_USE_SHARING_SERVER` / `SIM_USE_IDP`, default `true`), and `API_BASE_URL` / `IDP_BASE_URL` can be overridden from the packaged `.env`
- Trading rooms (`cryptween_type` 2) are listed only when the daemon has an updated aggregate or summary for them: a room the sharing server never answered (e.g. its first request failed) is not listed, instead of showing 0 participants and no metrics
- Stopping portfolio tracking also stops sharing and clears the position selection; the user chooses positions again after restarting tracking
- Stopping portfolio tracking clears summaries, positions, aggregates and history, so a restart never shows stale values
- The exchange accounts panel opens only while tracking is stopped; "Save & Connect" became "Save" and no longer starts tracking
- Sharing requires at least one position: "Share all positions" is disabled without positions, and "Launch Trading Rooms" is disabled until a position is shared
- The minimum position value is applied when sending, so positions that shrink below it stop being shared
- Market structure recomputes as soon as the shared symbol/type set changes, prunes pairs that stopped being shared, and isolates each product engine
- Intelligence map: bars are spaced evenly and thinned as they multiply, coloured by MAV only (grey without a reading); the summary legend section is now "Portfolio Origin"
- The MAV chart no longer moves with the mouse wheel or drag
- Trading rooms never show a trader's full blockchain address (alias or shortened login instead)
- Logout and New Room are icon buttons in the rooms list header
- Daemon summary history keeps the last 6 hours instead of the last 1000 entries
- In development the main process loads `.env.local` before `.env`, matching Vite
- Metrics/research upload is off by default (`UPLOAD_METRICS_ENABLED`), and queued metric events are capped at 1000
- "Your Contribution" is now the USD value of your shared positions over the collective value of the same rooms
- Capital flow direction comes from MAV D_flow; netFlow and simulated risk values were removed
- Portfolio Max Loss Span is shown as a dollar amount instead of a percentage
- The MAV awareness map is always shown on a bar's card, placed at (0, 0) until the server has a reading
- Production sharing and identity-provider endpoints now use HTTPS
- Chat message fallback polling runs only while the WebSocket is disconnected
- Revealed exchange secrets automatically hide after 15 seconds
- Daemon update loops now skip overlapping cycles; retained room and market data caches have capacity limits and evict stale entries
- Exchange API clients now share HTTP setup and rate-limit handling through `BaseExchangeClient`
- WebSocket reconnects now use bounded exponential backoff with jitter, connection/request timeouts, and cleanup of pending requests and listeners
- Script TypeScript configuration now enables strict checking
- Updated onboarding slide content with clearer messaging:
  - Slide 1: "A network built from real positions"
  - Slide 2: Enhanced privacy explanation
  - Slide 3: Data as signal concept
  - Slide 4: Beta version clarifications with simulated data notes
- Improved navigation buttons to text-only style (removed button borders)
- Following feature clarification: requires "other user permission" in full product
- Updated heading: "Your Contribution Baseline" → "Your Contribution Summary (Baseline)"
- Updated heading: "Collective vs Your Contribution" → "Collective Summary vs Your Contribution"
- Reduced metric box sizes in Collective Layer for single-row display (5 metrics)
- Chart and UI colors now use CSS variables for theme support

### Removed
- Mock trading rooms flow (`MOCK_TRADING_ROOMS_OPTION`, the `mock=true` window flag) and the daemon's in-memory chat rooms; trading rooms always run against the chat server

### Fixed
- Late server responses that arrive after sharing stopped no longer refill the shared layer
- Positions load in the Portfolio layer when the portfolio is mocked
- Trading Rooms window can be opened again when the user is not sharing positions
- Shared aggregates returned with an error field now appear in the Trading Rooms list
- Rooms the user was silently removed from (auto-removal) are dropped from the list; rooms the user was added to appear without a manual reload
- A message refused because the user left the room now says so instead of "check your connection"
- Market structure SPOT share used the previous snapshot total (0% on the first run)
- Mock portfolio position sizes are bounded, so behaviour changes can't compound into unrealistic totals
- Metric values are validated when the server returns nulls
- Logout clears the saved session only after the server-side logouts run, and no longer hangs on a dead socket
- MAV, sentiment and risk polling skip aggregates with no type/pattern/symbol (no more `///` 404 requests)
- Script symbol-fetch helper now returns successful responses and safely handles unknown errors
- Async portfolio, metrics, MAV, sentiment, and risk loops now catch failures and skip overlapping runs
- Exchange response parsers validate expected arrays, envelopes, row lengths, and finite numeric values before indexing
- Chat typing failures and fallback polling errors now emit diagnostics instead of being silently discarded
- Theme support: Removed hardcoded dark colors preventing light theme display
- LockedState component now properly supports theme switching
- Portfolio chart (Recharts) now uses theme-aware colors
- Chart tooltip colors adapt to current theme

### Security
- Auto-update downloads are bound to assets returned by the official release check, restricted to approved HTTPS hosts, size-limited, and SHA-256 verified before the temporary file is moved to its destination
- Persisted authentication sessions and exchange credentials use Electron `safeStorage` instead of plaintext renderer storage or portfolio cache data
- Production API and identity-provider traffic uses HTTPS
- Release checksums detect corruption but are not a substitute for a signed release manifest

### Technical
- **CI**: the release workflow runs the test suite (`npm test`) first; a failing test blocks the build and the release
- **CI**: the generated `.env` includes the server URLs, the sharing/IDP switches and the chat endpoints (`VITE_SOCKET_CONNECT`, `VITE_HTTP_CONNECT`, `VITE_ORGANIZATION_ID`), each overridable with a repository variable; the build fails if a chat endpoint is missing or points to localhost
- `*.tsbuildinfo` is no longer tracked
- Added focused regression tests for update integrity, daemon loops/cache eviction, WebSocket resilience, and the shared exchange client
- Vitest coverage now includes all TypeScript/TSX files under `src`
- Updated compatible dependency patches, including Axios, form-data, Moment, React Router, and Monaco/DOMPurify
- Runtime dependency audit is clear; remaining development/build-tool advisories require major-version migration

### Platform Notes
- Linux releases must run as a regular, non-root user so Chromium's sandbox can operate; do not launch with `--no-sandbox`. See [BUILD_AND_RELEASE.md](docs/BUILD_AND_RELEASE.md#app-refuses-to-start-as-root-on-linux).

## [0.1.1] - 2024

### Added
- **Onboarding System**: Multi-slide welcome experience with 4 informative slides
  - Navigation with Previous/Next buttons
  - Skip functionality on first slide
  - Beta context and data handling explanations
- **Theme Support**: Light and dark theme with seamless switching
  - CSS variables for all colors
  - Theme-aware components throughout the app
  - TopBar theme toggle
- **Access Level System**: Three-tier proportional access
  - Low Access (< 40%): Partial signal visibility
  - Medium Access (40-70%): Expanded data access
  - Full Access (> 70%): Complete collective intelligence
  - Interactive badges with hover tooltips explaining requirements
- **Following System**: Track other traders in the network
  - Add/remove followed users with nicknames
  - View real-time summary metrics for followed traders
  - Empty and active states with smooth transitions
  - Beta notice about permission requirements
- **Collective Layer Enhancements**:
  - Contribution baseline metrics (Balance, Equity, UPL, Delta BTC, Available Balance)
  - Comparison view: Your contribution vs collective totals
  - Percentage contribution calculations
  - Compact single-row metric display
  - Access level insights and recommendations
- **Daemon Integration**: Background service for data aggregation
  - Real-time position synchronization
  - Summary calculation and caching
  - Follow user tracking
  - Server communication layer
- **Credential System**: Secure authentication with password protection
  - Credential modal for login
  - LocalStorage caching for convenience
  - Access secret support
  - Wallet address validation

### Changed
- **Design System**: Refined brand identity
  - Primary Green (#3ECF8E) for actions and signals
  - Primary Blue (#3A4A6B) for structure and trust
  - Theme-aware backgrounds and surfaces
  - Inter font family throughout
- **State Management**: Improved global state with Context API
  - Three user states: OUTSIDE, INSIDE_NOT_SHARING, SHARING
  - Dynamic access level calculation
  - Persistent identity management
- **Position Selection**: Enhanced filtering and selection
  - Filter by exchange, symbol, pattern, and type
  - Bulk select/deselect actions
  - Real-time counter updates
  - Proportionality hints
- **Navigation**: Bottom tab system with lock states
  - Portfolio (always accessible)
  - Collective (gated by sharing)
  - Following (gated by network entry)
  - Rooms (gated by sharing)

### Technical
- **Multi-Window Architecture**: 
  - Main window (renderer)
  - Chat window (renderer_chat)
  - Trading Rooms (external module)
- **IPC Communication**: Electron bridge for cross-window messaging
- **Build System**:
  - Vite for fast development and building
  - TypeScript for type safety
  - electron-builder for packaging
- **Component Library**:
  - 15+ reusable UI components
  - 10+ screen components
  - Custom hooks for timing and state
  - Animated components for UX flow

## [0.1.0] - Initial Beta Release

### Added
- **Portfolio Management**: Private portfolio tracker
  - Real-time balance and equity tracking
  - Performance charts with Recharts
  - Multi-exchange position aggregation
  - Delta BTC calculations
- **Identity System**: Self-sovereign identity generation
  - Wallet-style addresses (0xA3F...91K format)
  - Animated wallet generation
  - No email or personal account required
- **Sharing Mechanics**: Voluntary position contribution
  - Select individual positions to share
  - Dynamic sharing percentage calculation
  - Access level tied to contribution
- **Collective Layer**: Aggregated trading intelligence
  - Shared position visualization
  - Collective summary metrics
  - Access-based data visibility
- **Trading Rooms**: External integration launcher
  - Separate Electron window
  - Access gated by sharing level
- **UX Flow**: Complete 9-phase user journey
  - Phase 1: App launch with timed hints
  - Phase 2: Locked state with contextual messaging
  - Phase 3: Identity creation with animation
  - Phase 4: Inside network (not sharing)
  - Phase 5: Position selection
  - Phase 6: Sharing activation with animation
  - Phase 7: Collective layer access
  - Phase 8: Trading rooms launcher
  - Phase 9: Following system

### Design
- Dark-themed UI with green and blue accents
- Smooth animations and transitions (200-300ms)
- Green glow effects for activity
- Blue tint for structural elements
- Card-based layout with 16px radius
- Button components with 12px radius

### Technical Stack
- **Frontend**: React 18 + TypeScript
- **Desktop**: Electron with IPC
- **Build**: Vite + electron-builder
- **Styling**: CSS with design tokens
- **Charts**: Recharts library
- **State**: Context API with custom hooks

---

## Release Notes Format

### Version Number Guidelines
- **Major** (X.0.0): Breaking changes or major feature releases
- **Minor** (0.X.0): New features, backwards compatible
- **Patch** (0.0.X): Bug fixes and minor improvements

### Change Categories
- **Added**: New features
- **Changed**: Changes to existing functionality
- **Deprecated**: Soon-to-be removed features
- **Removed**: Removed features
- **Fixed**: Bug fixes
- **Security**: Security improvements
- **Technical**: Internal technical changes
- **Design**: UI/UX improvements

---

**Note**: This is a beta version. Since 0.2.0 the beta build connects to the hosted sharing server, identity provider and chat server by default. Portfolio data can still be mocked (`MOCK_PORTFOLIO_OPTION`), beta sharing is limited to a curated set of positions, and identity is not yet backed by a real wallet.
