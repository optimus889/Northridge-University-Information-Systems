English | [简体中文](README.zh-CN.md)

# Northridge University Zero Trust Portal

A full-stack demo university portal with role-based access for students, faculty, and administrators, built with React, Express, and MongoDB.

## Features

### Authentication and access control
- Password login with a role selector (student, faculty, admin) and a verification-code field.
  - Students and faculty sign in with their university email; admins sign in with a username.
  - Demo only: the verification code must be non-empty but is not checked.
- Simulated SSO login by university email, with a check that the identity matches the selected role.
- JWT-based sessions; the token is stored in `sessionStorage` on the client.
- Role checks on both sides: route guards in React, and role middleware on every Express route group.
- Denied cross-role requests return `403` and are written to the audit log.
- Rate limiting on `/api/auth` (100 requests per 15 minutes per client).

### Student portal
- Dashboard summary
- Courses and weekly schedule
- Documents with a secure-access request (S3 pre-signed URL when AWS is enabled)
- Security notices (list and detail)
- Profile
- Email inbox and compose

### Faculty portal
- Dashboard summary
- Courses and student performance summaries
- Course files with a secure-access request (S3 pre-signed URL when AWS is enabled)
- Notices (list and detail)
- Profile
- Email inbox and compose

### Admin portal
- Security dashboard
- User list
- Security alerts (list and detail)
- Audit logs (logins, allowed requests, denied requests, sent emails)
- Compliance status
- Profile
- Email inbox and compose

### Developer features
- Mock mode: the frontend can run on built-in mock data without the backend.
- Seed script that resets the database to a known demo state.
- API smoke-test script that checks logins, role endpoints, and access denial.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, Vite, React Router, lucide-react |
| Backend | Node.js, Express 5, helmet, cors, morgan, express-rate-limit |
| Database | MongoDB with Mongoose |
| Auth | JSON Web Tokens (`jsonwebtoken`), bcrypt password hashing (`bcryptjs`) |
| Cloud (optional) | AWS S3 (pre-signed download URLs), AWS SES (outgoing email) via AWS SDK v3 |

## Architecture

```mermaid
flowchart LR
    Browser["Browser"] --> SPA["React SPA<br/>(Vite, port 5173)"]
    SPA -- "REST + JWT<br/>VITE_API_BASE_URL" --> API["Express API<br/>(port 3000, /api)"]
    SPA -. "VITE_USE_MOCKS=true" .-> Mock["Local mock data"]
    API -- "Mongoose" --> DB[("MongoDB")]
    API -. "optional: pre-signed URLs" .-> S3["AWS S3"]
    API -. "optional: send email" .-> SES["AWS SES"]
```

- S3 and SES are called only when `AWS_ENABLE_REAL_SERVICES=true`. Otherwise the backend returns mock responses.
- Every protected request goes through `authenticate` → `requireRole` → `auditAllowedAccess` middleware.

## Project Structure

```
.
├── README.md
├── README.zh-CN.md
└── Northridge University Demo/
    ├── Northridge University Frontend/      # React + Vite SPA
    │   ├── index.html                       # Vite HTML entry
    │   ├── .env.example                     # Frontend environment template
    │   └── src/
    │       ├── main.jsx                     # App bootstrap (router + auth provider)
    │       ├── routes/AppRoutes.jsx         # All page routes and role guards
    │       ├── auth/                        # AuthContext and ProtectedRoute
    │       ├── services/authService.js      # Password / SSO login (API or mock)
    │       ├── api/                         # HTTP client and per-role API modules
    │       ├── data/                        # Mock data used in mock mode
    │       ├── pages/                       # Landing, login, student, faculty, admin, email pages
    │       ├── components/ layouts/         # Shared UI and portal layout
    │       └── aws/                         # Reserved AWS adapters (Cognito, S3, monitoring)
    └── Northridge University Backend/       # Express + MongoDB API
        ├── .env.example                     # Backend environment template
        └── src/
            ├── server.js                    # Entry point: connect DB, start server
            ├── app.js                       # Express app, middleware, route mounting
            ├── config/                      # Env loading and MongoDB connection
            ├── routes/                      # auth, student, faculty, admin routers
            ├── controllers/                 # Request handlers
            ├── middleware/                  # JWT auth, role check, audit, error handling
            ├── models/                      # Mongoose schemas
            ├── services/                    # Auth, audit log, AWS S3 / SES wrappers
            ├── seed/seedData.js             # Demo data
            └── scripts/                     # seedDatabase.js, verifyApi.js
```

## Getting Started

### Prerequisites

| Tool | Version |
|------|---------|
| Node.js | 20.19+ or 22.12+ (required by Vite 8 and Mongoose 9) |
| npm | Comes with Node.js |
| MongoDB | 6.0+, local or MongoDB Atlas |

### 1. Clone the repository

```bash
git clone https://github.com/optimus889/Northridge-University-Information-Systems.git
```

```bash
cd Northridge-University-Information-Systems
```

### 2. Start MongoDB

The default connection string is `mongodb://127.0.0.1:27017/northridge_zero_trust`. Start a local server, for example:

```bash
# macOS (Homebrew)
brew services start mongodb-community
```

```bash
# Linux (systemd)
sudo systemctl start mongod
```

To use MongoDB Atlas instead, set `MONGODB_URI` in the backend `.env`.

### 3. Backend

```bash
cd "Northridge University Demo/Northridge University Backend"
```

```bash
npm install
```

```bash
cp .env.example .env
```

Seed the demo data (first run, or any time you want to reset). This **deletes** existing data in the configured database:

```bash
npm run seed
```

Start the API with auto-reload:

```bash
npm run dev
```

Expected output:

```
MongoDB connected: mongodb://127.0.0.1:27017/northridge_zero_trust
Northridge backend running on http://localhost:3000
```

Optional: with the backend running, run the API smoke test in another terminal:

```bash
npm run verify
```

### 4. Frontend

In a new terminal, from the repository root:

```bash
cd "Northridge University Demo/Northridge University Frontend"
```

```bash
npm install
```

```bash
cp .env.example .env
```

```bash
npm run dev
```

Open http://localhost:5173.

> **Note:** The frontend uses mock data unless `VITE_USE_MOCKS` is exactly `false`. If you skip creating `.env`, it runs in mock mode and does not call the backend.

### Demo accounts

Created by `npm run seed` (and mirrored in the frontend mock data). Demo credentials only.

| Role | Login (password form) | SSO email | Password |
|------|-----------------------|-----------|----------|
| Student | `e.carter@northridge.edu` | `e.carter@northridge.edu` | `123456` |
| Faculty | `m.chen@northridge.edu` | `m.chen@northridge.edu` | `123456` |
| Admin | `admin` | `j.miller@northridge.edu` | `123456` |

Enter any non-empty value as the verification code.

### npm scripts

| Location | Command | Description |
|----------|---------|-------------|
| Backend | `npm run dev` | Start with nodemon (auto-reload) |
| Backend | `npm start` | Start with Node |
| Backend | `npm run seed` | Reset and seed the database |
| Backend | `npm run verify` | Smoke-test a running API (uses `TEST_API_BASE_URL`, default `http://localhost:3000/api`) |
| Frontend | `npm run dev` | Start the Vite dev server |
| Frontend | `npm run build` | Build to `dist/` |
| Frontend | `npm run preview` | Preview the production build |

### Troubleshooting

- **Backend hangs or fails with `MongooseServerSelectionError`:** MongoDB is not reachable. Check that it is running and that `MONGODB_URI` is correct.
- **Login works but data looks static / backend logs show no requests:** the frontend is in mock mode. Set `VITE_USE_MOCKS=false` in the frontend `.env` and restart `npm run dev`.
- **CORS errors in the browser:** `FRONTEND_ORIGIN` in the backend `.env` must match the frontend URL (default `http://localhost:5173`).
- **Changes to `.env` have no effect:** restart the dev server. Vite reads `.env` only at startup.

## Environment Variables

Both apps read from a `.env` file in their own folder. Copy `.env.example` to `.env` to get started. `.env` files are git-ignored.

### Backend (`Northridge University Backend/.env`)

| Variable | Purpose | Required | Example |
|----------|---------|----------|---------|
| `PORT` | API port | No (default `3000`) | `3000` |
| `NODE_ENV` | `production` switches request logging to the `combined` format | No (default `development`) | `development` |
| `MONGODB_URI` | MongoDB connection string | No (default `mongodb://127.0.0.1:27017/northridge_zero_trust`) | `mongodb://127.0.0.1:27017/northridge_zero_trust` |
| `JWT_SECRET` | Secret used to sign JWTs | Yes, outside local development (falls back to a dev-only value) | `replace-with-a-long-random-string` |
| `JWT_EXPIRES_IN` | Token lifetime | No (default `2h`) | `1d` |
| `FRONTEND_ORIGIN` | Allowed CORS origin | No (default `http://localhost:5173`) | `http://localhost:5173` |
| `AWS_ENABLE_REAL_SERVICES` | `true` enables real S3 and SES calls; anything else uses mock responses | No (default off) | `false` |
| `AWS_REGION` | AWS region for S3 and SES | No (default `us-east-1`) | `us-east-1` |
| `AWS_S3_BUCKET` | Bucket for document pre-signed URLs | Only if AWS is enabled (default `northridge-secure-documents`) | `your-bucket-name` |
| `AWS_SES_FROM_EMAIL` | Fallback sender address for SES | Only if AWS is enabled (default `no-reply@northridge.edu`) | `noreply@yourdomain.com` |
| `TEST_API_BASE_URL` | Base URL used by `npm run verify` (read from the shell, not from `.env`) | No (default `http://localhost:3000/api`) | `http://localhost:3000/api` |

AWS credentials are not configured in `.env`. The AWS SDK uses its default credential chain (environment variables, shared credentials file, or an IAM role). The identity needs `s3:GetObject` on the bucket and `ses:SendEmail`.

### Frontend (`Northridge University Frontend/.env`)

| Variable | Purpose | Required | Example |
|----------|---------|----------|---------|
| `VITE_USE_MOCKS` | `false` calls the backend; any other value (or unset) uses mock data | No (default: mock mode) | `false` |
| `VITE_API_BASE_URL` | Backend API base URL | No (default `http://localhost:3000/api`) | `http://localhost:3000/api` |
| `VITE_AWS_REGION` | Reserved for Cognito integration; not used yet | No | `us-east-1` |
| `VITE_COGNITO_USER_POOL_ID` | Reserved for Cognito integration; not used yet | No | `us-east-1_XXXXXXXXX` |
| `VITE_COGNITO_CLIENT_ID` | Reserved for Cognito integration; not used yet | No | `your-app-client-id` |

## API Reference

Base URL: `http://localhost:3000/api`. Protected routes need `Authorization: Bearer <token>` and the matching role. A wrong role returns `403`.

### Public

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/health` | Health check | No |
| POST | `/auth/login` | Password login. Body: `username`, `password`, `mfaCode`, `selectedRole` | No |
| POST | `/auth/sso-login` | Simulated SSO login. Body: `email`, optional `requestedRole` | No |

### Student (`/student`, role `student`)

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/student/dashboard` | Dashboard summary | Student |
| GET | `/student/courses` | Enrolled courses | Student |
| GET | `/student/schedule` | Weekly schedule | Student |
| GET | `/student/documents` | Document list | Student |
| POST | `/student/documents/access-url` | Secure document URL. Body: `documentId` | Student |
| GET | `/student/security` | Account security status | Student |
| GET | `/student/security-notices` | Security notices | Student |
| GET | `/student/security-notices/:noticeId` | One security notice | Student |
| GET | `/student/profile` | Profile | Student |
| GET | `/student/email` | Inbox | Student |
| POST | `/student/email/send` | Send email. Body: `from`, `to`, `subject`, `body` | Student |

### Faculty (`/faculty`, role `faculty`)

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/faculty/dashboard` | Dashboard summary | Faculty |
| GET | `/faculty/courses` | Assigned courses | Faculty |
| GET | `/faculty/student-summaries` | Student performance summaries | Faculty |
| GET | `/faculty/files` | Course file list | Faculty |
| POST | `/faculty/files/access-url` | Secure file URL. Body: `fileId` | Faculty |
| GET | `/faculty/notices` | Notices | Faculty |
| GET | `/faculty/notices/:noticeId` | One notice | Faculty |
| GET | `/faculty/security` | Account security status | Faculty |
| GET | `/faculty/profile` | Profile | Faculty |
| GET | `/faculty/email` | Inbox | Faculty |
| POST | `/faculty/email/send` | Send email. Body: `from`, `to`, `subject`, `body` | Faculty |

### Admin (`/admin`, role `admin`)

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/admin/dashboard` | Security dashboard summary | Admin |
| GET | `/admin/users` | User list | Admin |
| GET | `/admin/security-alerts` | Security alerts | Admin |
| GET | `/admin/security-alerts/:alertId` | One security alert | Admin |
| GET | `/admin/audit-logs` | Audit logs | Admin |
| GET | `/admin/compliance` | Compliance status | Admin |
| GET | `/admin/profile` | Profile | Admin |
| GET | `/admin/email` | Inbox | Admin |
| POST | `/admin/email/send` | Send email. Body: `from`, `to`, `subject`, `body` | Admin |

Errors use the shape `{ "message": "...", "statusCode": 401 }`.

## Screenshots

![Landing page](docs/screenshot-home.png)
![Login](docs/screenshot-login.png)
![Student dashboard](docs/screenshot-student.png)
![Faculty dashboard](docs/screenshot-faculty.png)
![Admin dashboard](docs/screenshot-admin.png)

## Future Improvements

Based on placeholders and gaps visible in the code:

- **Amazon Cognito:** `src/aws/cognitoAuthAdapter.js` and the `VITE_COGNITO_*` variables are reserved, but sign-in still goes through the Express API.
- **Real MFA:** the backend only checks that a verification code is present.
- **Real SSO:** SSO login currently matches an email against the user table; no identity provider is involved.
- **Client-side S3 upload and cloud monitoring:** `storageAdapter.js` and `monitoringAdapter.js` are stubs that throw "not connected yet".
- **API Gateway / Lambda:** `awsConfig.js` and `authService.js` mention API Gateway as an alternative backend; not implemented.
- **Pinned dependencies:** both `package.json` files use `"latest"`; pinning versions would make installs reproducible.
- **Automated tests:** only the `verifyApi.js` smoke script exists; there is no unit or integration test suite.
