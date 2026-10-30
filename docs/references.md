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
| `client/src/pages/PuzzlePage.jsx` | Student implementation | Puzzle gate UI with countdown timer, single-digit input, StrictMode mount guard, all status states, and credit line | 2026-10-30 |
