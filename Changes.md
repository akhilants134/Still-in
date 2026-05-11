# Still In? – Bug Fix Log

Please document all the fixes you implemented below. For each fix, describe:

1. **The Problem**: What was going wrong?
2. **The Discovery**: How did you find it (e.g., Network Tab, console, code audit)?
3. **The Fix**: What code did you change and why?

---

## 🛠️ Your Fixes

### 1. Expired token returned 500 instead of 401

- **The Problem**: The auth middleware returned 500 for all JWT verification failures, including token expiry. This made expired sessions look like server crashes.
- **The Discovery**: Checkpoint CP1 code audit in `server/middleware/auth.js` showed a single catch block returning `res.status(500)`.
- **The Fix**: Added explicit handling for `TokenExpiredError` and `JsonWebTokenError` to return `401 Unauthorized` with clear messages. Non-auth unexpected failures still return 500.

### 2. Duplicate vote prevention compared wrong fields

- **The Problem**: Duplicate vote check compared `req.user.email` against an array storing user IDs. The comparison never matched, so users could vote multiple times.
- **The Discovery**: Checkpoint CP2 code audit in `server/routes/poll.js` showed `votedUserIds.find(id => id === req.user.email)` while votes were stored with `req.user.id`.
- **The Fix**: Normalized user IDs to strings, used `votedUserIds.includes(normalizedUserId)` for membership checks, and stored the same normalized ID format in `votedUserIds`.

### 3. Frontend had no global 401 response handling

- **The Problem**: Axios client had only a request interceptor. Auth failures were handled inconsistently per component and did not end stale sessions globally.
- **The Discovery**: Checkpoint CP3 code audit in `client/src/api/client.js` showed no `interceptors.response.use`.
- **The Fix**: Added a response interceptor that, on 401, clears token/user from `localStorage`, dispatches an `auth:expired` event for cleanup hooks, and redirects to `/login`.

### 4. Polling interval continued after session expiry

- **The Problem**: Dashboard polling (`setInterval`) kept firing every 10 seconds even after auth failed, creating zombie requests.
- **The Discovery**: Checkpoint CP4 code audit in `client/src/pages/Dashboard.jsx` showed interval cleanup only on unmount, with no explicit cleanup on auth failure.
- **The Fix**: Added a reusable `stopPolling()` helper, subscribed to `auth:expired` event to clear polling immediately, and used `stopPolling()` in manual logout flow.

### 5. Network behavior expectation (CP5)

- **Before fixes (expected from the broken implementation)**: token expiry causes repeated failing poll/vote calls while UI appears logged in.
- **After fixes (expected)**: first request after expiry returns exactly one 401, interceptor runs cleanup, polling stops, and UI redirects to login.
