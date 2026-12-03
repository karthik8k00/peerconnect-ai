# PeerConnect AI 🎓

> A production-quality collaborative study platform for college students — with AI-assisted learning tools, real-time chat, video sessions, live coding rooms, mock interviews, and a gamified progress system.

## 🌐 Live Demo

🚀 **[Visit PeerConnect AI – Live Website](https://peerconnectai.netlify.app/)**

![PeerConnect AI](https://img.shields.io/badge/Version-1.0.0-brand)
![React](https://img.shields.io/badge/React-18-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![Node.js](https://img.shields.io/badge/Node.js-20-green)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🤝 Smart Study Matching | AI-scored partner recommendations by subject, semester, and schedule |
| 👥 Study Groups | Create/join groups with announcements, resources, and sessions |
| 💬 Real-time Chat | Private & group messaging with typing indicators and read receipts |
| 📹 Video Sessions | WebRTC video calls with screen share, raise hand, mute controls |
| 💻 Live Coding Rooms | Monaco Editor, multi-user collaboration, code execution |
| 📝 Quiz System | Timed MCQs with leaderboards and result analysis |
| 📚 Resource Library | Upload and search PDFs, slides, notes |
| 🎤 Mock Interviews | Book, conduct, and give structured feedback on interviews |
| 🤖 AI Study Tools | Explain concepts, generate notes, flashcards, quizzes, study plans |
| 🏆 Gamification | XP, levels, streaks, badges, achievements, leaderboard |
| 🛡️ Admin Panel | User management, verification, group moderation, platform analytics |

---

## 🛠️ Tech Stack

### Frontend
- **React 18** + **TypeScript** + **Vite**
- **Tailwind CSS** — utility-first styling, full dark mode
- **Framer Motion** — smooth page/component animations
- **React Router v6** — client-side routing
- **Recharts** — analytics charts and dashboards
- **Monaco Editor** — VS Code editor in the browser
- **React Hook Form** + **Zod** — type-safe form validation
- **Socket.io-client** — real-time messaging
- **React Hot Toast** — notification toasts

### Backend
- **Node.js** + **Express.js** + **TypeScript**
- **MongoDB Atlas** + **Mongoose** — database with rich schemas
- **Socket.io** — WebSocket server for chat, coding rooms, video signaling
- **JWT** — stateless authentication
- **bcryptjs** — password hashing
- **Helmet** + **Rate Limiting** + **CORS** — security layer
- **Cloudinary** + **Multer** — file uploads
- **Morgan** — HTTP request logging

---

## 📁 Project Structure

```text
peerconnect/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   ├── layout/
│   │   │   ├── dashboard/
│   │   │   └── landing/
│   │   ├── pages/
│   │   │   ├── LandingPage.tsx
│   │   │   ├── LoginPage.tsx
│   │   │   ├── RegisterPage.tsx
│   │   │   ├── DashboardPage.tsx
│   │   │   ├── FindPartnersPage.tsx
│   │   │   ├── GroupsPage.tsx
│   │   │   ├── ChatPage.tsx
│   │   │   ├── SessionsPage.tsx
│   │   │   ├── CodingRoomPage.tsx
│   │   │   ├── QuizzesPage.tsx
│   │   │   ├── QuizAttemptPage.tsx
│   │   │   ├── ResourcesPage.tsx
│   │   │   ├── InterviewsPage.tsx
│   │   │   ├── AIToolsPage.tsx
│   │   │   ├── LeaderboardPage.tsx
│   │   │   ├── ProfilePage.tsx
│   │   │   ├── SettingsPage.tsx
│   │   │   └── admin/
│   │   ├── types/
│   │   ├── utils/
│   │   ├── store/
│   │   ├── styles/
│   │   └── App.tsx
│   ├── tailwind.config.js
│   ├── vite.config.ts
│   └── package.json
│
└── backend/
    ├── src/
    │   ├── models/
    │   ├── controllers/
    │   ├── routes/
    │   ├── middleware/
    │   ├── socket/
    │   └── server.ts
    ├── .env.example
    ├── tsconfig.json
    └── package.json
```

---

## 🗃️ MongoDB Collections

| Collection | Description |
|---|---|
| `users` | Auth, profile, XP, streak, badges, friends |
| `studygroups` | Members, announcements, resources, invite codes |
| `sessions` | Scheduled/live study/interview/coding sessions |
| `conversations` | Direct & group message threads |
| `messages` | Chat messages with reactions and read receipts |
| `resources` | Uploaded files with subject tags and bookmarks |
| `quizzes` | Questions, difficulty, time limits |
| `quizresults` | Per-user quiz scores and answers |
| `interviews` | Slots, participants, structured feedback |
| `notifications` | In-app notifications per user |
| `leaderboard` | Ranked XP and study stats |

---

## 🔌 API Reference

### Auth
```http
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/auth/me
POST   /api/auth/forgot-password
PUT    /api/auth/reset-password/:token
PUT    /api/auth/update-password
```

### Users
```http
GET    /api/users
GET    /api/users/find-partners
GET    /api/users/:id
PUT    /api/users/me
```

### Groups
```http
GET    /api/groups
POST   /api/groups
POST   /api/groups/:id/join
POST   /api/groups/:id/leave
```

### Sessions, Resources, Quizzes, Interviews, Notifications, Leaderboard
```http
GET/POST /api/sessions
GET/POST /api/resources
GET/POST /api/quizzes
POST     /api/quizzes/:id/submit
GET/POST /api/interviews
GET/PUT  /api/notifications
GET      /api/leaderboard
```

### Admin
```http
GET    /api/admin/stats
GET    /api/admin/users
PUT    /api/admin/users/:id/ban
```

🔒 = Requires Bearer JWT token

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- MongoDB Atlas account (or local MongoDB)
- npm or yarn

### 1. Clone and install

```bash
# Frontend
cd peerconnect/frontend
npm install

# Backend
cd ../backend
npm install
```

### 2. Configure backend environment

```bash
cp .env.example .env
```

Edit `.env` with your MongoDB URI, JWT secret, and Cloudinary keys.

### 3. Run in development

```bash
# Terminal 1 — Backend
cd backend
npm run dev

# Terminal 2 — Frontend
cd frontend
npm run dev
```

---

## ☁️ Deployment

### Frontend → Netlify

1. Connect your GitHub repository to Netlify.
2. Set the base directory to `frontend`.
3. Set the build command to `npm run build`.
4. Set the publish directory to `dist`.
5. Configure `VITE_API_URL` with your deployed backend URL.

### Backend → Render

1. Create a new **Web Service** on Render.
2. Connect your GitHub repository and set root directory to `backend/`.
3. Build command: `npm install && npm run build`.
4. Start command: `node dist/server.js`.
5. Add all environment variables from `.env.example`.

### Database → MongoDB Atlas

1. Create a free M0 cluster.
2. Create a database user and configure network access.
3. Copy the connection string into your `MONGODB_URI` environment variable.

---

## 🔒 Security Features

- ✅ JWT authentication with expiry
- ✅ Password hashing with bcrypt (12 rounds)
- ✅ Express Helmet (security headers)
- ✅ CORS configuration
- ✅ Rate limiting (200 requests / 15 min per IP)
- ✅ Input validation with express-validator
- ✅ Role-based access control (student / mentor / admin)
- ✅ Protected admin routes
- ✅ Environment variables for all secrets

---

## 🎮 Gamification System

| Action | XP Earned |
|---|---|
| Complete a quiz (per correct answer) | +20 XP |
| Attend a study session | +50 XP |
| Upload a resource | +30 XP |
| Complete a mock interview | +100 XP |
| 7-day streak bonus | +500 XP |
| Level up every 350 XP | Milestone |

---

## 📡 Real-time Events (Socket.io)

| Event | Direction | Description |
|---|---|---|
| `message:send` | Client → Server | Send a chat message |
| `message:new` | Server → Client | Receive a new message |
| `typing:start/stop` | Both | Typing indicators |
| `code:change` | Both | Live code collaboration |
| `webrtc:offer/answer` | Both | Video call signaling |
| `user:online/offline` | Server → All | Presence updates |
| `notification:new` | Server → User | Real-time notifications |

---

## 🧱 ER Diagram (Simplified)

```text
User ──── many ──── StudyGroup (through members[])
User ──── many ──── Session (host + participants[])
User ──── many ──── Message (sender)
User ──── many ──── Resource (uploadedBy)
User ──── many ──── QuizResult (user)
User ──── many ──── Interview (interviewer / interviewee)
User ──── many ──── Notification (recipient)
StudyGroup ──── many ──── Session
StudyGroup ──── many ──── Resource
Quiz ──── many ──── QuizResult
```

---

## 👥 Role Capabilities

| Feature | Student | Mentor | Admin |
|---|---|---|---|
| Find partners | ✅ | ✅ | ✅ |
| Create groups | ✅ | ✅ | ✅ |
| Host sessions | ✅ | ✅ | ✅ |
| Conduct interviews | ❌ | ✅ | ✅ |
| Upload resources | ✅ | ✅ | ✅ |
| Access AI tools | ✅ (limited) | ✅ | ✅ |
| Admin panel | ❌ | ❌ | ✅ |
| Ban users | ❌ | ❌ | ✅ |
| Platform stats | ❌ | ❌ | ✅ |

---

## 📄 License

MIT License. Built for students, by students.

---

Made with ❤️ · PeerConnect AI v1.0.0
