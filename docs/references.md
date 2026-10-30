# Third-Party and AI-Generated Code References

| File | Source (URL, tool, or person) | What was used | Date |
| --- | --- | --- | --- |
| `server/package.json` | Student implementation | Configured ES module support and added `express-rate-limit` dependency | 2026-10-29 |
| `server/.env.example` | Student implementation | Updated `DATABASE_PATH` to `./data/banana.db` | 2026-10-29 |
| `server/.env` | Student implementation | Updated `DATABASE_PATH` to `./data/banana.db` while preserving secure random secret | 2026-10-29 |
| `.gitignore` | Student implementation | Added `data/` directory to git-ignored rules | 2026-10-29 |
| `server/config/index.js` | Student implementation | Environment configuration loader with fail-fast validation for `SESSION_SECRET` | 2026-10-29 |
| `server/db/schema.sql` | Student implementation | SQL schema defining `users` table with case-insensitive unique username and timestamps | 2026-10-29 |
| `server/db/index.js` | Student implementation | SQLite database initialization with `better-sqlite3`, auto-dir creation, foreign keys, and schema execution | 2026-10-29 |
| `server/db/db.js` | Student implementation | Re-exported database connection from `index.js` | 2026-10-29 |
| `server/middleware/requireLogin.js` | Student implementation | Authentication guard middleware returning 401 `{ error: "Not logged in" }` when unauthenticated | 2026-10-29 |
| `server/middleware/rateLimiters.js` | Student implementation | IP-based rate limiter middleware (10 requests per 15 minutes) for signup and login returning JSON 429 | 2026-10-29 |
| `server/controllers/authController.js` | Student implementation | Handlers for user signup (bcrypt cost 12), login (with dummy hash timing mitigation), logout, and getMe | 2026-10-29 |
| `server/routes/auth.js` | Student implementation | Auth router mounted at `/api/auth` with rate limiting, 415 Content-Type check, and route protection | 2026-10-29 |
| `server/app.js` | Student implementation | Express app setup with `express-session`, 2-hour cookie, MemoryStore, `/api/auth` routing, and error handlers | 2026-10-29 |
| `client/index.html` | Student implementation | Updated mount container to `#root` and loaded React entry point `/src/main.jsx` | 2026-10-29 |
| `client/src/api/auth.js` | Student implementation | Client fetch functions for `signup`, `login`, `logout`, and `getMe` using same-origin credentials | 2026-10-29 |
| `client/src/context/AuthContext.jsx` | Student implementation | React Context managing user authentication state and session hydration on initial load | 2026-10-29 |
| `client/src/hooks/useAuth.js` | Student implementation | React hook providing access to `AuthContext` | 2026-10-29 |
| `client/src/main.jsx` | Student implementation | Wrapped application root with `AuthProvider` | 2026-10-29 |
| `client/src/components/ProtectedRoute.jsx` | Student implementation | Route guard displaying loading state and redirecting unauthenticated users to `/login` | 2026-10-29 |
| `client/src/components/NavBar.jsx` | Student implementation | Navigation bar component with Home, Leaderboard, auth links, username, and Logout button | 2026-10-29 |
| `client/src/App.jsx` | Student implementation | Route configuration protecting `/puzzle` and `/game` and displaying `NavBar` across all pages | 2026-10-29 |
| `client/src/pages/LoginPage.jsx` | Student implementation | Controlled login form with input validation, error handling, autocomplete attributes, and redirect | 2026-10-29 |
| `client/src/pages/SignupPage.jsx` | Student implementation | Controlled signup form with input validation, error handling, autocomplete attributes, and redirect | 2026-10-29 |
| `client/src/pages/LandingPage.jsx` | Student implementation | Landing page component introducing Banana Arcade with navigation to login, signup, or gameplay | 2026-10-29 |
| `docs/references.md` | Student implementation | Documented external and Student implementation code contributions | 2026-10-29 |
| `Banana API` | [http://marcconrad.com/uob/banana/doc.php](http://marcconrad.com/uob/banana/doc.php) | Third-party banana puzzle generator API; subject to discontinuation without notice and non-commercial use only | 2026-10-30 |
| `server/.env.example` | Student implementation | Added Banana API URL and puzzle configuration defaults (`PUZZLE_TTL_SECONDS`, `PUZZLE_MAX_ATTEMPTS`, `BANANA_TIMEOUT_MS`) | 2026-10-30 |
| `server/.env` | Student implementation | Added Banana API URL and puzzle configuration environment variables | 2026-10-30 |
| `server/config/index.js` | Student implementation | Added URL parsing and positive integer validations for puzzle and Banana API settings | 2026-10-30 |
| `server/db/schema.sql` | Student implementation | Appended `puzzles` table definition with status check constraint, UUID primary key, foreign key, and user index | 2026-10-30 |
| `server/services/bananaService.js` | Student implementation | Implemented Banana API integration with built-in fetch, AbortController timeout, validation, and generic `BananaServiceError` | 2026-10-30 |
| `server/services/puzzleService.js` | Student implementation | Implemented puzzle lifecycle management (`createPuzzle`, transactional `checkAnswer`, `cleanupOldPuzzles`) | 2026-10-30 |
| `server/middleware/rateLimiters.js` | Student implementation | Added `puzzleLimiter` (20 requests per 10 mins keyed by `req.session.userId`) returning 429 JSON | 2026-10-30 |
| `server/middleware/requireLogin.js` | Student implementation | Added session userId synchronization to support both `req.session.userId` and `req.session.user.id` | 2026-10-30 |
| `server/middleware/requireJson.js` | Student implementation | Extracted shared middleware ensuring POST bodies provide `Content-Type: application/json` | 2026-10-30 |
| `server/controllers/authController.js` | Student implementation | Stored `req.session.userId` on signup and login | 2026-10-30 |
| `server/routes/auth.js` | Student implementation | Updated to import shared `requireJson` middleware | 2026-10-30 |
| `server/controllers/puzzleController.js` | Student implementation | Implemented HTTP controllers mapping puzzle service results to 201, 200, 400, 404, 409, 410 statuses | 2026-10-30 |
| `server/routes/puzzle.js` | Student implementation | Created puzzle router mounted at `/api/puzzle` with `requireLogin`, `puzzleLimiter`, and `requireJson` guards | 2026-10-30 |
| `server/app.js` | Student implementation | Mounted `/api/puzzle` router and mapped `BananaServiceError` to 502 with generic friendly message | 2026-10-30 |
| `server/package.json` | Student implementation | Added `"test": "node --test"` script | 2026-10-30 |
| `server/tests/puzzleService.test.js` | Student implementation | Automated unit tests covering correct, wrong, exhausted attempts, expired, other user, and duplicate answers using in-memory SQLite and mocked bananaService | 2026-10-30 |
| `client/src/api/puzzle.js` | Student implementation | Client API functions for `newPuzzle` and `submitAnswer` with error status attachment | 2026-10-30 |
| `client/src/pages/PuzzlePage.jsx` | Student implementation | Puzzle gate UI with countdown timer, single-digit input, StrictMode mount guard, all status states, and unlocked play game link | 2026-10-30 |
| `server/.env.example` | Student implementation | Added `PLAY_TOKEN_TTL_SECONDS=900` and `RUN_MAX_SECONDS=600` defaults | 2026-10-30 |
| `server/.env` | Student implementation | Configured `PLAY_TOKEN_TTL_SECONDS` and `RUN_MAX_SECONDS` environment variables | 2026-10-30 |
| `server/config/index.js` | Student implementation | Validated `PLAY_TOKEN_TTL_SECONDS` and `RUN_MAX_SECONDS` as positive integers at startup | 2026-10-30 |
| `server/db/schema.sql` | Student implementation | Appended `play_tokens` table with status constraint, foreign keys to users and puzzles, and user index | 2026-10-30 |
| `server/services/tokenService.js` | Student implementation | Implemented play token lifecycle (`createTokenForPuzzle`, `expireStaleTokens`, `countAvailable`, and atomic `startRun`) | 2026-10-30 |
| `server/services/puzzleService.js` | Student implementation | Integrated transactional play token issuance upon correct answer and returned `unlocked: true` flag | 2026-10-30 |
| `server/middleware/rateLimiters.js` | Student implementation | Added `gameLimiter` (10 requests per minute per user on POST /api/game/start) returning 429 JSON | 2026-10-30 |
| `server/controllers/gameController.js` | Student implementation | Implemented `getStatus` (available tokens) and `start` (spend token and return runId) HTTP controllers | 2026-10-30 |
| `server/routes/game.js` | Student implementation | Mounted `/api/game` router with `requireLogin`, `gameLimiter`, and `requireJson` protections | 2026-10-30 |
| `server/app.js` | Student implementation | Mounted `/api/game` router under Express `/api` pipeline | 2026-10-30 |
| `server/tests/puzzleService.test.js` | Student implementation | Updated test assertions to expect `unlocked: true` on correct answers | 2026-10-30 |
| `server/tests/tokenService.test.js` | Student implementation | Automated unit tests covering all token lifecycle behaviors and transaction guarantees | 2026-10-30 |
| `client/package.json` | Student implementation | Added `"test": "node --test"` script for client unit tests | 2026-10-30 |
| `client/src/events/emitter.js` | Student implementation | Implemented custom `EventEmitter` class with `on`, `off`, `emit`, and unsubscribe cleanup function | 2026-10-30 |
| `client/src/game/config.js` | Student implementation | Game configuration constants (dimensions, speeds, intervals, lives, frame caps, collision sizes) | 2026-10-30 |
| `client/src/game/collision.js` | Student implementation | Pure function `rectsOverlap` for 2D axis-aligned bounding box collision detection | 2026-10-30 |
| `client/src/game/input.js` | Student implementation | Input controller tracking keyboard (Arrows, A/D) and pointer/touch canvas drag with listener cleanup | 2026-10-30 |
| `client/src/game/entities.js` | Student implementation | Plain JS entity classes for `Basket` and `FallingItem` with bounds and physics updates | 2026-10-30 |
| `client/src/game/Game.js` | Student implementation | Plain JavaScript game engine running requestAnimationFrame loop, delta time capping, visibility pauses, event emissions, and canvas rendering (no external art, sounds, or game libraries) | 2026-10-30 |
| `client/tests/collision.test.js` | Student implementation | Unit tests verifying rectangle collision overlap, non-overlap, edge touching, and invalid bounds | 2026-10-30 |
| `client/tests/emitter.test.js` | Student implementation | Unit tests verifying event subscription, emission, payload delivery, off, and unsubscribe safety | 2026-10-30 |
| `client/src/api/game.js` | Student implementation | Client API functions for `getStatus` and `startGame` with HTTP status error attachment | 2026-10-30 |
| `client/src/components/GameCanvas.jsx` | Student implementation | Responsive canvas component mounting Game engine, StrictMode safe, rendering HUD from events | 2026-10-30 |
| `client/src/pages/GamePage.jsx` | Student implementation | Game lobby and active game page handling token availability, Start game action, game over stats, and navigation | 2026-10-30 |
| `server/package.json` | Student implementation | Added `helmet` dependency for secure HTTP headers | 2026-10-30 |
| `server/config/gameRules.js` | Student implementation | Server-side validation constants (`MIN_SPAWN_INTERVAL_MS`, `CATCHES_PER_LEVEL`) and `maxPlausibleScore` upper-bound function | 2026-10-30 |
| `server/services/scoreService.js` | Student implementation | Transactional `finishRun` with plausibility checks, audit logging, and `getLeaderboard` CTE query with tie-breaking | 2026-10-30 |
| `server/middleware/originCheck.js` | Student implementation | Defense-in-depth origin validation middleware for state-changing HTTP requests | 2026-10-30 |
| `server/controllers/gameController.js` | Student implementation | Added `finish` handler validating UUID and mapping outcome results to HTTP statuses | 2026-10-30 |
| `server/routes/game.js` | Student implementation | Added `POST /api/game/finish` with `requireJson` and `gameLimiter`, and added `Cache-Control: no-store` | 2026-10-30 |
| `server/routes/auth.js` | Student implementation | Added `Cache-Control: no-store` header to all authentication responses | 2026-10-30 |
| `server/controllers/leaderboardController.js` | Student implementation | Public leaderboard handler returning top 10 and session user rank with `Cache-Control: no-store` | 2026-10-30 |
| `server/routes/leaderboard.js` | Student implementation | Mounted public `/api/leaderboard` route | 2026-10-30 |
| `server/app.js` | Student implementation | Integrated `helmet()`, `originCheck`, reverse proxy comment, and mounted `/api/leaderboard` | 2026-10-30 |
| `docs/design/known-limitations.md` | Student implementation | Documented known architecture limitations and security boundaries | 2026-10-30 |
| `server/tests/scoreService.test.js` | Student implementation | Automated unit tests for `maxPlausibleScore`, `finishRun` checks, and `getLeaderboard` using in-memory SQLite and clock injection | 2026-10-30 |
| `client/src/api/game.js` | Student implementation | Added `finishGame` submitting only runId and score | 2026-10-30 |
| `client/src/api/leaderboard.js` | Student implementation | Added `getLeaderboard` fetch function | 2026-10-30 |
| `client/src/pages/GamePage.jsx` | Student implementation | Implemented score submission state machine, retry mechanism, and status displays on game over | 2026-10-30 |
| `client/src/pages/LeaderboardPage.jsx` | Student implementation | Leaderboard table UI with top 10, current user highlight, rank outside top 10, and plain text usernames | 2026-10-30 |

> **Note on Assets & Libraries**: No external art, sounds, or third-party game frameworks/libraries are used. The Banana Catch game is built in vanilla JavaScript using the native HTML5 Canvas 2D API, standard Unicode emojis, and browser input/animation primitives.

