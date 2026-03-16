# Student Union Application (TATHYA)

> A full-stack web application to manage student union activities, events, announcements, and member interactions.

---

## 🔥 What is this?
This project is a **Student Union Application** built as a full-stack system with:
- **React + Vite frontend** (user interface)
- **Node.js + Express backend** (REST API)
- **MongoDB** database

It provides a complete platform for organizing clubs/communities, posting announcements, handling event registrations, managing documents/resumes, and supporting moderation/feedback workflows.

✅ **Developed by:** Somesh Bhatnagar

---

## 🚀 Key Features
- User authentication (signup/login) with JWT
- Community & club management (create/join/leave)
- Posts & announcements inside communities
- Event calendar and event management
- In-app chat / messaging
- Notifications dashboard
- Contact support flow (queries + moderator responses)
- Document upload & resume management
- Moderator role with elevated permissions
- Responsive design for desktop + mobile

---

## � How to Use (Quick Walkthrough)
1. Sign up or log in.
2. Create a community (club) or join an existing one.
3. Post announcements, events, or resources inside your community.
4. Use the chat and notifications panels to stay connected.
5. Submit support queries via the contact form and review moderator replies.

---

## �🧠 Project Structure (Overview)
```
.
├── tathya-backend/        # Express API + MongoDB models
│   ├── controllers/      # Route handlers
│   ├── models/           # Mongoose schemas
│   ├── routes/           # API routes
│   ├── middleware/       # Auth + file upload
│   └── server.js         # Entry point
├── tathya-frontend/      # React (Vite) frontend
│   ├── src/
│   │   ├── pages/        # App pages (Dashboard, Community, Auth, etc.)
│   │   ├── components/   # Reusable UI components & layouts
│   │   ├── services/     # API calls / client-side logic
│   │   └── context/      # React context providers (Auth / Notifications)
└── README.md             # This file
```

---

## 🛠️ Prerequisites
- Node.js (v14+)
- npm (or yarn)
- MongoDB (local or hosted)

---

## 🧩 Setup (Local)
### 1) Install dependencies
```bash
# From project root
cd tathya-frontend
npm install

cd ../tathya-backend
npm install
```

### 2) Configure environment variables
#### Backend (`tathya-backend/.env`)
```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/tathya_db
JWT_SECRET=your_jwt_secret_here
```

#### Frontend (`tathya-frontend/.env`)
```env
VITE_API_BASE=http://localhost:5000/api
```

### 3) Seed initial data (optional)
The backend includes a seeder script to populate starter communities:
```bash
cd tathya-backend
node seedCommunities.js
```

### 4) Run the application
#### Start backend
```bash
cd tathya-backend
npm start
```

#### Start frontend
```bash
cd ../tathya-frontend
npm run dev
```

Open the app in your browser at `http://localhost:3000` (or the port that Vite chooses).

---

## 🔌 API Endpoints (Main)
### Auth
- `POST /api/auth/signup` — register a new user
- `POST /api/auth/login` — login and get a JWT
- `GET /api/auth/profile` — get current user profile (auth required)
- `PUT /api/auth/profile` — update profile (auth required)

### Communities & Posts
- `GET /api/communities` — list communities
- `POST /api/communities` — create community (auth)
- `GET /api/communities/:id` — community details
- `POST /api/posts` — create post (auth)

### Contact / Support
- `POST /api/contact` — submit a query
- `GET /api/contact` — moderator gets all queries
- `POST /api/contact/:id/reply` — moderator replies

### Chat
- `POST /chat` — send messages to chat endpoint

(For the full list, inspect `tathya-backend/routes/`.)

---

## 🧪 Testing
From the frontend folder:
```bash
cd tathya-frontend
npm test
```

Run a specific test:
```bash
npm test src/__tests__/formatTimestamp.test.js
```

---

## 🪲 Troubleshooting
### MongoDB connection issues
- Make sure MongoDB is running locally or update `MONGODB_URI` in `tathya-backend/.env`

### Port conflicts
- If `http://localhost:5000` is in use, change `PORT` in `tathya-backend/.env`
- The frontend (Vite) will automatically pick another port if `3000` is taken.

---

## 🧭 How to Explore the Code
- Frontend pages live in `tathya-frontend/src/pages/`
- API routes live in `tathya-backend/routes/`
- Business logic is in `tathya-backend/controllers/`
- MongoDB models are in `tathya-backend/models/`

---

## 🙋‍♂️ Credits
**Developed by:** Somesh Bhatnagar

---

## 📝 Notes
This project is designed to demonstrate a full-stack approach with real-time interactions, role-based access, and an intuitive UI for student union workflows. Enjoy exploring and extending it!
