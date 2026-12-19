<div align="center">

<img src="./assets/hero-banner.svg" alt="TrackFlow — Real-Time MERN Issue Tracking Platform" width="100%" />

<br />

<p>
  <a href="https://frontend-ashen-chi-89.vercel.app/">
    <img src="https://img.shields.io/badge/LIVE_DEMO-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo on Vercel" />
  </a>
  <a href="https://trackflow-ihnj.onrender.com/api/health">
    <img src="https://img.shields.io/badge/BACKEND_API-Render-46E3B7?style=for-the-badge&logo=render&logoColor=0F172A" alt="Backend API on Render" />
  </a>
  <a href="https://github.com/MK-codes365/Trackflow">
    <img src="https://img.shields.io/badge/SOURCE_CODE-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository" />
  </a>
  <a href="https://marketplace.visualstudio.com/items?itemName=frigga.code0">
    <img src="https://img.shields.io/badge/AI_TOOL-Code0_Extension-6366F1?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Code0 VS Code Extension" />
  </a>
</p>

<p>
  <strong>MERN Stack</strong> &bull; <strong>Real-Time Kanban</strong> &bull; <strong>Socket.io Notifications</strong> &bull; <strong>JWT + RBAC Security</strong>
</p>

<p>
  <a href="#-live-links">Live Links</a> &bull;
  <a href="#-features--core-workflows">Features</a> &bull;
  <a href="#-tech-stack">Tech Stack</a> &bull;
  <a href="#-application-architecture">Architecture</a> &bull;
  <a href="#-setup--installation">Setup</a> &bull;
  <a href="#-ai-development-experience-code0">Code0 AI Usage</a> &bull;
  <a href="#-testing--verification">Testing</a>
</p>

</div>

<img src="./assets/divider.svg" width="100%" alt="" />

## 🎯 Overview & Problem Statement

Small engineering teams often lose track of bugs, task ownership, and status transitions across spreadsheets and chat threads. **TrackFlow** solves this by centralizing project planning, ticket tracking, Kanban workflows, discussions, and real-time notifications inside one secure full-stack MERN platform with role-based access control (`user` and `admin`).

## 🔗 Live Links

| Resource | Link | Notes |
| --- | --- | --- |
| **Live Web App (Frontend)** | [frontend-ashen-chi-89.vercel.app](https://frontend-ashen-chi-89.vercel.app/) | Hosted on Vercel (SPA rewrites via `frontend/vercel.json`) |
| **Backend Health API** | [trackflow-ihnj.onrender.com/api/health](https://trackflow-ihnj.onrender.com/api/health) | Hosted on Render free tier *(may take ~30–60s on cold start)* |
| **GitHub Repository** | [github.com/MK-codes365/Trackflow](https://github.com/MK-codes365/Trackflow) | Public repository with clean modular commits |
| **AI Tool Used** | [CodeZero (`frigga.code0`)](https://marketplace.visualstudio.com/items?itemName=frigga.code0) | VS Code Marketplace extension |

<img src="./assets/divider.svg" width="100%" alt="" />

## ✨ Features & Core Workflows

| Module | Capabilities |
| --- | --- |
| **Authentication & RBAC** | Register, login, logout, and persistent sessions using JWT (`httpOnly` cookie + `Authorization: Bearer` fallback), `bcryptjs` hashing, protected routes, blocked-account checks, and `adminMiddleware` |
| **Project Management** | Create, edit, and delete projects; invite, accept, or reject team members; dedicated project views with activity timelines |
| **Ticket Management** | Full CRUD for tickets with priority (`Low`, `Medium`, `High`, `Critical`), status (`To Do`, `In Progress`, `Done`), assignees, comments, and Multer image uploads (`jpg`/`jpeg`/`png`, 5 MB limit) |
| **Kanban & Real-Time** | Drag-and-drop board (`@hello-pangea/dnd`), Socket.io live updates, toast notifications, and activity stream |
| **Search & Admin Panel** | Global search palette, user role/status management, platform statistics, analytics charts, and admin-only bulk ticket actions |

<img src="./assets/divider.svg" width="100%" alt="" />

## 🛠️ Tech Stack

### Frontend
<p>
  <img src="https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 18" />
  <img src="https://img.shields.io/badge/Vite_4-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 4" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/React_Router_6-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white" alt="React Router" />
  <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white" alt="Axios" />
  <img src="https://img.shields.io/badge/Socket.io_Client-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.io Client" />
  <img src="https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white" alt="Framer Motion" />
</p>

### Backend
<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js_4-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/MongoDB_Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB Atlas" />
  <img src="https://img.shields.io/badge/Mongoose_7-880000?style=for-the-badge&logo=mongoose&logoColor=white" alt="Mongoose" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/Socket.io_4-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.io" />
</p>

### Cloud, Security & Dev Tooling
<p>
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=0F172A" alt="Render" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Helmet-1E293B?style=for-the-badge&logo=shield&logoColor=38BDF8" alt="Helmet" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code" />
  <img src="https://img.shields.io/badge/Code0_AI-6366F1?style=for-the-badge&logo=openai&logoColor=white" alt="Code0" />
</p>

*(Also uses `@hello-pangea/dnd`, `recharts`, `lucide-react`, `bcryptjs`, `multer`, `cors`, `cookie-parser`, `express-mongo-sanitize`, `xss-clean`, and `express-rate-limit`.)*

<img src="./assets/divider.svg" width="100%" alt="" />

## 🏗️ Application Architecture

<p align="center">
  <img src="./assets/architecture.svg" alt="TrackFlow Architecture Diagram" width="100%" />
</p>

### Layered Architecture

| Layer | Technology & Responsibility | Key Files |
| --- | --- | --- |
| **Presentation (Frontend)** | React 18 SPA, Vite 4, Tailwind CSS, route guards (`ProtectedRoute`, `PublicRoute`, `AdminRoute`), Kanban DnD | `frontend/src/App.jsx`, `pages/`, `components/` |
| **API Client & Auth State** | Shared Axios instance (`withCredentials` + `Bearer` token interceptor, trailing-slash normalization) & `AuthContext` | `frontend/src/config/api.js`, `context/AuthContext.jsx` |
| **Transport & Security** | Express 4, `helmet` (`cross-origin` resource policy), CORS allowlist, `express-mongo-sanitize`, `xss-clean`, `express-rate-limit` | `backend/server.js`, `middleware/errorMiddleware.js` |
| **Auth & Validation Middleware** | JWT verification (cookie + Bearer header), deleted/blocked-user checks, `adminMiddleware` RBAC, Multer (`jpg`/`jpeg`/`png`, 5 MB) | `backend/middleware/authMiddleware.js`, `uploadMiddleware.js` |
| **Business Logic (Controllers)** | Modular request handlers for auth, projects, tickets, comments, users, admin analytics, activity, search, and notifications | `backend/controllers/*.js`, `backend/routes/*.js` |
| **Real-Time Layer** | Socket.io server rooms (`joinProject`, `joinUserRoom`) pushing live ticket, comment, and notification events | `backend/server.js`, `NotificationManager.jsx`, `NotificationBell.jsx` |
| **Data Layer (Persistence)** | MongoDB Atlas (`db: trackflow`) via Mongoose 7 schemas with validation hooks (`bcryptjs` hashing, `resolvedAt` tracking) | `backend/config/db.js`, `backend/models/*.js` |

### Request & Real-Time Flow

```mermaid
flowchart LR
    U["User Browser (React + Vite on Vercel)"] -->|"HTTPS + Bearer JWT / Cookie"| API["Express API (Render)"]
    API --> MW["Security & Auth Middleware\n(Helmet, CORS, Rate Limit, protect, RBAC)"]
    MW --> CTRL["Controllers\n(Auth, Projects, Tickets, Comments, Admin)"]
    CTRL --> DB[("MongoDB Atlas\n(Mongoose Models)")]
    CTRL --> IO["Socket.io Server\n(Project & User Rooms)"]
    IO -->|"Live Events (ticketUpdated, commentAdded, notification)"| U
    CTRL -->|"Error"| ERR["Centralized Error Handler\n(404 CastError, fail-closed stack)"]
```

### Database Schema Relationships

```mermaid
erDiagram
    USER ||--o{ PROJECT : owns
    USER ||--o{ TICKET : reports_or_assigned
    USER ||--o{ COMMENT : writes
    USER ||--o{ ACTIVITY : triggers
    USER ||--o{ NOTIFICATION : receives
    PROJECT ||--o{ TICKET : contains
    PROJECT ||--o{ ACTIVITY : logs
    PROJECT ||--o{ NOTIFICATION : references
    TICKET ||--o{ COMMENT : has

    USER {
        ObjectId _id
        string name
        string email
        string password
        string role "user | admin"
        boolean isBlocked
    }
    PROJECT {
        ObjectId _id
        string name
        string description
        ObjectId owner
        array members "user, role (member|manager)"
        array pendingInvites "email, status"
    }
    TICKET {
        ObjectId _id
        string title
        string description
        string priority "Low|Medium|High|Critical"
        string status "To Do|In Progress|Done"
        ObjectId project
        ObjectId reporter
        ObjectId assignee
        array attachments
        date resolvedAt
    }
    COMMENT {
        ObjectId _id
        string text
        ObjectId user
        ObjectId ticketId
    }
    ACTIVITY {
        ObjectId _id
        ObjectId user
        ObjectId project
        string action
        string message
        object metadata
    }
    NOTIFICATION {
        ObjectId _id
        ObjectId user
        ObjectId project
        string type "project_invite|general"
        string message
        string status "unread|read"
    }
```

### Project Folder Structure

```text
Trackflow/
├── assets/                      # Animated README SVGs (hero banner, architecture, divider)
├── backend/
│   ├── config/db.js             # MongoDB connection
│   ├── controllers/             # auth, projects, tickets, comments, users, admin, activity, search, notifications
│   ├── middleware/              # JWT/RBAC auth, Multer upload validation (5 MB), error handler
│   ├── models/                  # User, Project, Ticket, Comment, Activity, Notification schemas
│   ├── routes/                  # Express routers mounted under /api/*
│   ├── .env.example             # Backend environment template
│   ├── server.js                # Express + HTTP + Socket.io entry point
│   └── test_imports.js          # Dependency import smoke test
├── frontend/
│   ├── src/
│   │   ├── components/          # KanbanBoard, Navbar, Sidebar, NotificationBell/Manager, SearchPalette, route guards
│   │   ├── config/api.js        # Shared Axios client (withCredentials + Bearer token + normalized URL)
│   │   ├── context/AuthContext.jsx
│   │   ├── pages/               # Home, Login, Register, Dashboard, Projects, ProjectDetails, TicketDetails, Admin, Docs
│   │   └── App.jsx
│   ├── .env.example             # Frontend environment template
│   ├── vercel.json              # SPA route rewrite rules
│   └── vite.config.js           # Dev server on port 3000 with /api proxy to port 5000
├── render.yaml                  # Render Blueprint for backend deployment
└── README.md
```

### API Route Overview

| Prefix | Auth | Purpose |
| --- | --- | --- |
| `GET /`, `GET /api/health` | Public | Server liveness and uptime health check |
| `/api/auth` | Public / Private (`me`) | `POST /register`, `POST /login`, `GET /logout`, `GET /me` |
| `/api/projects` | Private | CRUD projects, team invites (`/invite`, `/accept`, `/reject`), nested `/:projectId/tickets` |
| `/api/tickets` | Private / Admin (`bulk-*`) | Ticket CRUD, `/:id/comments`, `/:id/upload`, admin-only `/bulk-update` & `/bulk-delete` |
| `/api/comments` | Private | `POST /`, `GET /:ticketId` |
| `/api/upload` | Private | `POST /` image upload (field: `image`) |
| `/api/users` | Private / Admin | `PUT /profile`, admin `GET /`, `PUT /:id/role`, `DELETE /:id` |
| `/api/admin` | Admin | Stats, analytics, telemetry, user/project/ticket management |
| `/api/activity` | Private | Global and per-project activity logs |
| `/api/search` | Private | Global search across projects and tickets |
| `/api/notifications` | Private | Fetch and mark notifications read |

<img src="./assets/divider.svg" width="100%" alt="" />

## ⚙️ Setup & Installation

### Prerequisites
- Node.js (tested with v22) and npm
- MongoDB Atlas cluster (or local MongoDB instance)

### 1. Clone the repository
```bash
git clone https://github.com/MK-codes365/Trackflow.git
cd Trackflow
```

### 2. Backend Setup
```bash
cd backend
npm install
```
Copy `backend/.env.example` to `backend/.env` and configure:
```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/trackflow?retryWrites=true&w=majority
JWT_SECRET=replace_with_a_strong_random_secret
FRONTEND_URL=http://localhost:3000
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
```
Copy `frontend/.env.example` to `frontend/.env`:
```env
# Do NOT append /api — frontend requests already include /api/*
VITE_API_URL=http://localhost:5000
```

## ▶️ Running the Application

Run backend and frontend in separate terminals:

```bash
# Terminal 1 — Backend API (http://localhost:5000)
cd backend
npm run dev        # or: npm start

# Terminal 2 — Frontend UI (http://localhost:3000)
cd frontend
npm run dev
```

Verify the backend is healthy at `http://localhost:5000/api/health`.

To produce a production build of the frontend:
```bash
cd frontend
npm run build
```

<img src="./assets/divider.svg" width="100%" alt="" />

## 📸 Screenshots

<p align="center">
  <img width="100%" alt="TrackFlow Dashboard" src="https://github.com/user-attachments/assets/a8f4e1a9-2cf8-417b-87ca-de3805b44d3c" />
</p>

<img src="./assets/divider.svg" width="100%" alt="" />

## 🤖 AI Development Experience (Code0)

During development I used the **[CodeZero (`frigga.code0`)](https://marketplace.visualstudio.com/items?itemName=frigga.code0)** VS Code extension (powered by OpenRouter free models) for security auditing, validation review, and end-to-end flow inspection.

### 1. Backend Security & RBAC Review
- **How Code0 helped:** Audited `authMiddleware.js`, `uploadMiddleware.js`, `.gitignore`, and route files for missing auth checks, RBAC gaps, and leaked secrets. It caught that `POST /api/tickets/bulk-update` only had `protect` (allowing any logged-in user to bulk-update tickets across the database), noted the missing Multer size limit, and flagged the lack of test files. It added `adminMiddleware` to `POST /api/tickets/bulk-update` and ran `node --check`.
- **Independent verification:** Loaded the Express router stack in Node to verify `POST /bulk-update` and `POST /bulk-delete` both chain `protect -> adminMiddleware`. Confirmed `.gitignore` excludes `.env` and `uploads/`. Also added a 5 MB `limits.fileSize` limit and `new Error(...)` callback in `backend/middleware/uploadMiddleware.js`.
- **Outcome:** Closed the privilege-escalation vulnerability on bulk ticket updates and hardened image uploads (confirmed `403` for non-admins against live MongoDB Atlas).

### 2. Error-Handling & Validation Audit *(Catching an AI Edit Regression)*
- **How Code0 helped:** Audited `errorMiddleware.js`, `authController.js`, and `userController.js` for missing request validation and `CastError` handling. Repeated partial edits failed to match line endings and Code0 fell back to overwriting `backend/controllers/authController.js` with only `registerUser` (34 lines) right before hitting OpenRouter's free-tier limit (56/50 requests).
- **Independent verification:** Caught the broken file during manual code review before committing — `User`, `sendTokenResponse`, `loginUser`, `logoutUser`, `getMe`, and `module.exports` were missing. Restored the complete controller with email normalization, blocked-user checks, and clean `400`/`401`/`403` responses; validated `role` against `['user', 'admin']` and fixed an `'Admin'` vs `'admin'` case bug in `userController.js`; fixed missing `return next()` in `models/User.js`; and added `CastError`/array/text validation in `ticketController.js`.
- **Outcome:** Prevented a startup-breaking AI regression and strengthened validation and error handling across auth, user, and ticket APIs.

### 3. Ticket Flow & File Upload Verification
- **How Code0 helped:** Used CodeZero's session (`Verify end-to-end ticket status update flow`) to trace how tickets connect across frontend components, Express routes, controllers, and Mongoose models.
- **Independent verification:** Cross-checked `backend/routes/ticketRoutes.js` (`POST /:id/upload`), `backend/models/Ticket.js`, and `frontend/src/config/api.js`. Caught that `POST /:id/upload` referenced `ticket.screenshots` (non-existent field) instead of `ticket.attachments` and lacked an `if (!req.file)` guard; confirmed `VITE_API_URL` must not end with `/api`; and hardened CORS + Helmet `crossOriginResourcePolicy` in `backend/server.js`.
- **Outcome:** Fixed ticket attachment uploads, cross-origin asset headers, and local/production API origin configuration.

<img src="./assets/divider.svg" width="100%" alt="" />

## 🧪 Testing & Verification

- **Static & module checks:** `node --check` passed on all **31** backend JS files; `node backend/test_imports.js` passed all **9** core package checks; all **10** Express route modules loaded cleanly.
- **Handler assertions:** **11/11** Node `assert` smoke checks passed covering validation (`400`), unauthenticated (`401`), non-admin/missing-user (`403`), admin pass-through, and logout cookie clearing (`200`).
- **Live MongoDB Atlas end-to-end API checks (8/8 passed, test docs cleaned up):**
  `GET /api/health` (`200`), `POST /api/auth/register` (`201`), `POST /api/auth/login` (`200`), `GET /api/auth/me` (`200`), `POST /api/projects` (`201`), `POST /api/projects/:id/tickets` (`201`), invalid ObjectId `GET /api/tickets/not-a-valid-id` (`404`), and non-admin `POST /api/tickets/bulk-update` (`403`).
- **Frontend build & live browser QA:** `vite build` succeeded (**2,837** modules transformed). End-to-end live testing on Vercel + Render + MongoDB Atlas verified SPA routes (`/`, `/docs`, `/login`, `/signup`), register (`201`), login (`200`), logout (`304`), `/dashboard` persistence and live data (`GET /api/projects`, `/api/tickets`, `/api/activity`, `/api/notifications`), create project (`201`), create ticket (`201`), comment + real-time Socket.io toast alert, project `ACTIVITY` tab (`200`), `Ctrl+K` search (`200`), and `/settings` profile save (`200`) with zero app console errors. Fixes uncovered and shipped during QA: CORS/CORP headers, Socket.io `autoConnect: false`, trailing-slash API normalization + unified Axios client (resolving `//api/...` `404`s), `/api/tickets/my` → `/api/tickets`, and `/projects/:id` → `/project/:id` links. *(Temporary QA test records were cleaned up from MongoDB Atlas after verification.)*

## ⚠️ Known Limitations

- **No automated test suite yet:** Backend uses Node smoke checks and live API verification rather than a Jest/Supertest suite (`npm test`).
- **Local file uploads:** Multer stores uploads in `backend/uploads/`, which resets on ephemeral container restarts (cloud object storage such as S3 or Cloudinary is recommended for production persistence).
- **Render free-tier cold starts:** Free Web Services sleep after inactivity, so the first request may take ~30–60 seconds to wake.
- **Bulk actions UI vs RBAC:** `POST /api/tickets/bulk-update` and `/bulk-delete` require `admin` role on the backend; non-admin users triggering them in `ProjectDetails.jsx` receive `403`.
- **Legacy package notices & bundle size:** `npm install` reports deprecation warnings for `xss-clean@0.1.4` and `multer@1.4.5-lts.2`, and the Vite bundle emits a single chunk > 500 kB that could benefit from code splitting.
- **Partial `CastError` coverage:** Older controllers such as `commentController.js` (`GET /api/comments/:ticketId`) still return `500` instead of `404` for malformed ObjectIds.

<div align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
  <p><sub>Built and deployed with MERN Stack &bull; Verified with Code0 (`frigga.code0`)</sub></p>
</div>
