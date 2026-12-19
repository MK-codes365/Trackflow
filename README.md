# TrackFlow — Issue Tracking & Project Management System

Real-time MERN stack project management and issue tracking application inspired by Jira and Linear.

## Overview & Problem Statement

Small engineering teams often lose track of bugs, ownership, and status changes across spreadsheets or chat threads. **TrackFlow** centralizes project planning, ticket tracking, Kanban workflows, discussions, and live notifications in one full-stack web app with role-based access control (`user` and `admin`).

## Features & Core Workflows

- **Authentication & Authorization:** Register, login, logout, and session persistence with JWT (`httpOnly` cookie + `Authorization: Bearer` fallback), password hashing (`bcryptjs`), protected routes, blocked-account checks, and RBAC (`admin` middleware).
- **Project Management:** Create, edit, and delete projects; invite/accept/reject team members; view project details and activity logs.
- **Ticket Management:** Create, view, update, and delete tickets with priority (`Low`, `Medium`, `High`, `Critical`), status (`To Do`, `In Progress`, `Done`), assignee, comments, and image attachments (Multer, `jpg`/`jpeg`/`png`, 5 MB limit).
- **Kanban Board & Real-Time Updates:** Drag-and-drop board (`@hello-pangea/dnd`) across `To Do`, `In Progress`, and `Done` columns with Socket.io live updates, notifications, and activity timeline.
- **Search & Admin Panel:** Global search palette; admin dashboard for user role/status management, bulk ticket operations, platform stats, and monitoring.

## Tech Stack

- **Frontend:** React 18, Vite 4, Tailwind CSS, React Router DOM 6, Axios, Socket.io Client, `@hello-pangea/dnd`, Recharts, Framer Motion, Lucide React
- **Backend:** Node.js, Express 4, MongoDB, Mongoose 7, Socket.io 4, JWT, `bcryptjs`, Multer, `helmet`, `cors`, `cookie-parser`, `express-mongo-sanitize`, `xss-clean`, `express-rate-limit`

## Application Architecture

```text
trackflow/
├── backend/
│   ├── config/db.js             # MongoDB connection
│   ├── controllers/             # Route handlers (auth, projects, tickets, comments, users, admin, activity, search, notifications)
│   ├── middleware/              # JWT/RBAC auth, Multer upload validation, centralized error handler
│   ├── models/                  # Mongoose schemas (User, Project, Ticket, Comment, Activity, Notification)
│   ├── routes/                  # Express routers mounted under /api/*
│   ├── .env.example             # Environment variable template
│   ├── server.js                # Express + HTTP + Socket.io entry point
│   └── test_imports.js          # Dependency import smoke test
└── frontend/
    ├── src/
    │   ├── components/          # KanbanBoard, Navbar, Sidebar, NotificationBell, SearchPalette, route guards
    │   ├── config/api.js        # Axios client with credentials + Bearer token interceptor
    │   ├── context/AuthContext.jsx
    │   ├── pages/               # Dashboard, Projects, ProjectDetails, TicketDetails, Admin pages, Login/Register
    │   └── App.jsx
    ├── .env.example             # Frontend env template
    └── vite.config.js           # Runs on port 3000 with /api proxy to port 5000
```

### API Overview

| Prefix | Auth | Purpose |
| --- | --- | --- |
| `GET /`, `GET /api/health` | Public | Server liveness and uptime health check |
| `/api/auth` | Public / Private (`me`) | `POST /register`, `POST /login`, `GET /logout`, `GET /me` |
| `/api/projects` | Private | CRUD projects, team invites (`/invite`, `/accept`, `/reject`), nested `/:projectId/tickets` |
| `/api/tickets` | Private / Admin (`bulk-*`) | List/get/update/delete tickets, `/:id/comments`, `/:id/upload`, admin-only `/bulk-update` & `/bulk-delete` |
| `/api/comments` | Private | `POST /`, `GET /:ticketId` |
| `/api/upload` | Private | `POST /` image upload (field: `image`) |
| `/api/users` | Private / Admin | `PUT /profile`, admin `GET /`, `PUT /:id/role`, `DELETE /:id` |
| `/api/admin` | Admin | Stats, analytics, telemetry, user/project/ticket management |
| `/api/activity` | Private | Global and per-project activity logs |
| `/api/search` | Private | Global search |
| `/api/notifications` | Private | Fetch and mark notifications read |

## Setup & Installation

### Prerequisites
- Node.js (tested with v22) and npm
- MongoDB Atlas cluster (or local MongoDB instance)

### 1. Clone the repository
```bash
git clone https://github.com/MK-codes365/Trackflow.git
cd Trackflow
```

### 2. Configure Backend
```bash
cd backend
npm install
```
Copy `backend/.env.example` to `backend/.env` and set your values:
```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/trackflow?retryWrites=true&w=majority
JWT_SECRET=replace_with_a_strong_random_secret
FRONTEND_URL=http://localhost:3000
```

### 3. Configure Frontend
```bash
cd ../frontend
npm install
```
Copy `frontend/.env.example` to `frontend/.env`:
```env
# Do NOT append /api — frontend requests already include /api/*
VITE_API_URL=http://localhost:5000
```

## Running the Application

Start both servers in separate terminals:

```bash
# Terminal 1 — Backend (http://localhost:5000)
cd backend
npm run dev      # or: npm start

# Terminal 2 — Frontend (http://localhost:3000)
cd frontend
npm run dev
```

Verify the backend health endpoint at `http://localhost:5000/api/health`.

To build the frontend for production:
```bash
cd frontend
npm run build
```

## Screenshot

![TrackFlow Dashboard](https://github.com/user-attachments/assets/a8f4e1a9-2cf8-417b-87ca-de3805b44d3c)

*(Add additional screenshots or a short demo video link here if available.)*

## AI Development Experience (Code0)

During development I used the **CodeZero (`frigga.code0`)** VS Code extension (powered by OpenRouter free models) to review security, audit validation/error handling, and trace application flows.

### 1. Backend Security & RBAC Review
- **How Code0 helped:** Audited `authMiddleware.js`, `uploadMiddleware.js`, `.gitignore`, and route files for missing auth checks, RBAC gaps, and leaked secrets. It flagged that `POST /api/tickets/bulk-update` only used `protect` (allowing any logged-in user to bulk-update tickets across the database), noted there was no Multer file-size limit, and noted no automated test files existed. It added `adminMiddleware` to `POST /api/tickets/bulk-update` and ran `node --check` on `backend/routes/ticketRoutes.js`.
- **Independent verification:** Inspected `backend/routes/ticketRoutes.js` and loaded the Express router stack in Node to confirm `POST /bulk-update` and `POST /bulk-delete` both enforce `protect -> adminMiddleware`. Confirmed `.gitignore` excludes `.env` and `uploads/`. Also added a 5 MB `limits.fileSize` cap and replaced the string error callback with `new Error(...)` in `backend/middleware/uploadMiddleware.js`.
- **Outcome:** Closed the privilege-escalation gap on bulk ticket updates and hardened image uploads.

### 2. Error-Handling & Validation Audit (Catching an AI Edit Regression)
- **How Code0 helped:** Reviewed `errorMiddleware.js`, `authController.js`, and `userController.js` for missing request validation and invalid MongoDB `ObjectId` handling. However, repeated partial-edit attempts failed to match line endings and Code0 fell back to overwriting `backend/controllers/authController.js` with only `registerUser` (34 lines) right before hitting OpenRouter's daily free-model limit (56/50 requests).
- **Independent verification:** Caught the truncation during code review before committing — `User`, `sendTokenResponse`, `loginUser`, `logoutUser`, `getMe`, and `module.exports` were missing, which would break `backend/routes/authRoutes.js` on startup. Restored the full `authController.js` with input validation, normalized email lookup, blocked-user checks, and clean `400`/`401`/`403` responses; validated `role` against `['user', 'admin']` and fixed an `'Admin'` vs `'admin'` case bug in `userController.js`; fixed missing `return next()` in `models/User.js` password hashing hook; and added `CastError`/input guards in `ticketController.js`.
- **Outcome:** Prevented a startup-breaking AI regression and improved validation and error responses across auth, user, and ticket controllers.

### 3. Ticket Flow & File Upload Verification
- **How Code0 helped:** Used CodeZero's session (`Verify end-to-end ticket status update flow`) to inspect how tickets move through routes, controllers, models, and frontend components.
- **Independent verification:** Cross-checked `backend/routes/ticketRoutes.js` (`POST /:id/upload`), `backend/models/Ticket.js`, and `frontend/src/config/api.js`. Caught that `POST /:id/upload` referenced `ticket.screenshots` (non-existent field) instead of `ticket.attachments` and lacked an `if (!req.file)` guard; also confirmed frontend calls use `/api/...` paths (so `VITE_API_URL` must be the backend origin without `/api`) and added `http://localhost:3000` to Express CORS in `backend/server.js`.
- **Outcome:** Fixed ticket screenshot upload handling and local frontend-to-backend CORS/env configuration.

## Testing & Verification

Checks executed locally after fixes:
- `node --check` passed on all **31** backend JavaScript files.
- `node backend/test_imports.js` passed all **9** core package import checks.
- All **10** Express route modules loaded cleanly at runtime; verified `authController` exports `registerUser`, `loginUser`, `logoutUser`, and `getMe`, and `POST /api/tickets/bulk-update` chains `protect -> adminMiddleware -> bulkUpdateTickets`.
- Automated Node `assert` smoke checks passed **11/11** handler assertions covering missing-field validation (`400`), unauthenticated access (`401`), non-admin/missing-user rejection (`403`), admin pass-through, cookie clearing on logout (`200`), empty comment rejection (`400`), invalid bulk IDs/status (`400`), and invalid role rejection (`400`).
- Frontend production build (`npm run build` in `frontend/`) succeeded cleanly (`2,837` modules transformed).

*Note: Full end-to-end API testing against a live MongoDB database (auth flow, CRUD, Kanban drag-and-drop, Socket.io events, and uploads) should be executed after adding your `MONGO_URI` and `JWT_SECRET` in `backend/.env`.*

## Known Limitations

- **No automated test suite yet:** Backend lacks Jest/Supertest integration tests (`npm test`). Verification currently relies on Node import/handler smoke checks and manual API/UI testing.
- **Local file storage:** Multer writes uploads to `backend/uploads/`, which does not persist across ephemeral cloud container restarts (object storage like S3 or Cloudinary is recommended for production).
- **Socket.io CORS:** Socket.io is currently configured with `origin: "*"` in `backend/server.js` and should be locked to explicit frontend origins for production deployments.
- **Bulk actions UI vs RBAC:** `POST /api/tickets/bulk-update` and `/bulk-delete` require `admin` role on the backend; non-admin users clicking bulk actions in `ProjectDetails.jsx` receive a `403` response.
- **Legacy dependency warnings & bundle size:** `npm install` flags deprecation notices for `xss-clean@0.1.4` and `multer@1.4.5-lts.2` (worth upgrading in a future iteration), and the Vite build reports a single JS chunk > 500 kB that could benefit from route-level code splitting.
- **Partial `CastError` handling:** Some older controllers (e.g., `commentController.js` `GET /api/comments/:ticketId`) still return `500` instead of `404` for malformed MongoDB ObjectIds.
