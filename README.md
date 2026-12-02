# Software_eng_backend

Backend for the **Government Transparency Platform** (package name:
`govt-transparency-backend`). A TypeScript/Express REST API with JWT
authentication and a MongoDB database, currently implementing user accounts
and authentication.

## Tech stack

- **Runtime/framework:** Node.js, Express 4, TypeScript 5
- **Database:** MongoDB via Mongoose 8
- **Auth:** JSON Web Tokens (`jsonwebtoken`) — short-lived access tokens plus
  refresh tokens stored in an httpOnly cookie; passwords hashed with
  `bcryptjs`
- **Security/middleware:** Helmet, CORS, express-rate-limit, cookie-parser,
  Morgan logging, express-validator for request validation

## Features (as implemented in `src/`)

- Signup / login / logout with rate limiting on the auth endpoints
  (e.g. max 5 signups per hour, 10 auth attempts per 15 minutes per IP —
  see `src/constants/index.ts`)
- Access-token refresh via the `refreshToken` httpOnly cookie
  (`POST /api/auth/refresh`)
- Role-based user accounts — roles: `citizen`, `official`, `journalist`,
  `auditor`, `admin` (see `src/models/User.ts`)
- Profile management: view/update profile, change password, delete account
- Centralised error handling and a standard response helper

## Project structure

```
src/
  index.ts          Entry point — connects the DB, starts the HTTP server
  server.ts         Express app factory (security, CORS, parsing, logging, routes)
  config/
    db.ts           Mongoose connection (uses MONGODB_URI)
  constants/
    index.ts        Rate-limit values, cookie settings, updatable profile fields
  controllers/
    auth.controller.ts
    user.controller.ts
  middleware/
    auth.ts         `protect` — requires a valid JWT
    errorHandler.ts 404 + global error handler
    rateLimiter.ts  Signup/login limiters
  models/
    User.ts         Mongoose user schema
  routes/
    index.ts        Mounts /api/auth and /api/users
    auth.routes.ts
    user.routes.ts
  types/
    index.ts        Shared TypeScript types (incl. UserRole, JwtPayload)
  utils/
    jwt.ts          Token generation/verification + refresh-cookie helpers
    response.ts
    validation.ts
  validators/
    auth.validator.ts
    user.validator.ts
```

## Setup

Prerequisites: Node.js and a MongoDB instance.

```bash
npm install
```

Create a `.env` file in the project root with the following variables
(names only — supply your own values):

| Variable | Notes |
| --- | --- |
| `PORT` | Server port (default `5000`) |
| `NODE_ENV` | e.g. `development` / `production` |
| `MONGODB_URI` | **Required** — MongoDB connection string; the server refuses to start without it |
| `CLIENT_URL` | Allowed CORS origin for the frontend (default `http://localhost:5173`; `http://localhost:3000` is also allowed) |
| `JWT_SECRET` | Secret for signing access tokens |
| `JWT_EXPIRES_IN` | Access-token lifetime (default `7d`) |
| `JWT_REFRESH_SECRET` | Secret for signing refresh tokens |
| `JWT_REFRESH_EXPIRES_IN` | Refresh-token lifetime (default `30d`) |
| `BCRYPT_SALT_ROUNDS` | bcrypt hashing rounds (default `12`) |

## Scripts

From `package.json`:

| Script | Command it runs | Purpose |
| --- | --- | --- |
| `npm run dev` | `ts-node-dev --respawn --transpile-only src/index.ts` | Development server with auto-restart |
| `npm run build` | `tsc` | Compile TypeScript to `dist/` |
| `npm start` | `node dist/index.js` | Run the compiled build |
| `npm run lint` | `eslint src --ext .ts` | Lint the source |

## API endpoints

Health check:

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| GET | `/health` | No | Returns `{ success, status, timestamp }` |

Auth — mounted at `/api/auth`:

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| POST | `/api/auth/signup` | No | Create an account (validated, rate-limited) |
| POST | `/api/auth/login` | No | Log in (validated, rate-limited) |
| POST | `/api/auth/logout` | Yes | Log out |
| POST | `/api/auth/refresh` | Refresh cookie | Issue a new access token |
| GET | `/api/auth/me` | Yes | Current user from the access token |

Users — mounted at `/api/users` (all routes require a valid JWT):

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/users/profile` | Get the current user's profile |
| PUT | `/api/users/profile` | Update profile (only the fields in `PROFILE_UPDATABLE_FIELDS`: fullName, phone, location, organization, nationalId) |
| PUT | `/api/users/change-password` | Change password |
| DELETE | `/api/users/account` | Delete the account |
