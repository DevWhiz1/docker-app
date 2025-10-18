## Hikmah AI — Technical README

Architecture
- Frontend: React + TypeScript (Vite). Built into static assets served by Nginx in the container.
- Backend: Node.js + Express. Connects to MongoDB (Atlas or local), exposes REST endpoints under `/api` and uses JWT for auth.
- Data store: MongoDB (recommended: Atlas for production).

Quick dev run (Docker)
- See `DOCKER.md` for full docker-compose setup, environment variables, and troubleshooting.

Project layout (essential files)
- `backend/index.js` — express server bootstrap and Gemini endpoint
- `backend/config/db.js` — mongoose connection (reads `MONGO_URI`)
- `backend/routes/` — API route registration
- `backend/controllers/` — business logic for auth, chat, hadith
- `client/` — Vite React app (build output: `dist/`)
- `docker-compose.yml` — compose configuration to run `backend` + `client` (uses external Atlas `MONGO_URI`)

Environment variables
- Put environment variables in a `.env` at repo root. See `.env.example` for variables required by the stack. The backend reads:
  - `MONGO_URI`, `JWT_SECRET`, `JWT_EXPIRES`, `GEMINI_API_KEY`, `HADITH_API_KEY`
  - `PORT` (optional, default 5000)

Where to change API base for frontend
- The frontend uses `import.meta.env.VITE_API_URL` at build time. Update `VITE_API_URL` in the repo root `.env` before running `docker compose up --build` so the built assets contain the correct API URL.


![docker-compose architecture](./docker-compose.jpg)
![frontend-app](./frontend.png)
![backend-server](./docker.png)
![backend-server](./backend-server.png)
# Hikmah AI

An authenticated Islamic guidance platform providing:
- AI Scholar Chat (Gemini) with persistent sessions
- Hadith Explorer with intelligent fuzzy/NLP search (excludes weak / specified books)
- Prayer Times & Qibla Finder
- Tasbih (Dhikr) Counter
- Secure user authentication (JWT) & session management

## Tech Stack
### Frontend
- React 18 + TypeScript + Vite
- React Router
- Tailwind CSS
- Heroicons / Lucide Icons
- React Markdown (render AI answers with formatting)

### Backend
- Node.js / Express
- MongoDB / Mongoose
- JWT Auth middleware
- Google Generative AI (Gemini) for Islamic guidance answers
- Hadith API integration (hadithapi.com)
- Lightweight NLP (natural / string-similarity) for query expansion & fuzzy book normalization

## Key Features
1. Authentication
   - Signup / Login with JWT
   - Protected API routes using auth middleware
2. AI Scholar Chat
   - Gemini system prompt enforcing Islamic scholarly tone & formatting
   - Persistent chat sessions stored in MongoDB (title auto-derived from first user message)
   - Conversation context sent for multi‑turn reasoning
   - Message limit trimming to keep performance (keeps last N messages)
3. Chat Session Management
   - Create / list / open / delete (soft delete via isActive)
   - Sidebar history sorted by lastActivity
4. Hadith Explorer
   - Book listing (filtered to core authentic collections; excludes blocked slugs)
   - Smart search:
     * Tokenization, stopword removal
     * Synonym & concept expansion (e.g., anger -> rage, temper)
     * Fuzzy book name normalization
     * Multi‑candidate query building with scoring
   - Unified normalization of diverse hadith API JSON shapes
5. Prayer Utilities
   - (Frontend) Prayer times & Qibla direction components (adhan + geolocation logic) — file not shown here but integrated.
6. Tasbih Counter
   - Simple dhikr counting interface (stateful in UI)
7. UI/UX
   - Responsive layout (sidebar pinned on desktop, overlay modal on mobile)
   - Dark mode support (currently default light as per requirement)
   - Quick prompt suggestions when a chat is empty
   - Markdown rendering with semantic styling

## Project Structure (Simplified)
```
backend/
  index.js                # Express bootstrap & Gemini endpoint
  config/db.js            # Mongo connection
  middleware/auth.js      # JWT auth
  controllers/
    authController.js
    chatController.js
    hadithController.js
  routes/
    authRoutes.js
    chatRoutes.js
    hadithRoutes.js
  models/
    User.js
    ChatSession.js
    ChatMessage.js (legacy / history)
client/
  src/
    main.tsx / App.tsx
    components/
      ChatBot.tsx
      ChatHistory.tsx
      PrayerTimes.tsx
      QiblaFinder.tsx
      TasbihCounter.tsx
      HadithExplorer.tsx
    services/
      chatService.ts
```

## Environment Variables
Create `.env` files for both backend & frontend.

Backend `.env` example:
```
PORT=5000
MONGO_URI=<your mongodb uri>
JWT_SECRET=<strong secret>
GEMINI_API_KEY=<google gemini api key>
HADITH_API_KEY=<hadithapi key>
ALLOWED_ORIGINS=https://your-frontend-domain.com, http://localhost:5173
```

Frontend `.env` (at `client/.env`):
```
VITE_API_URL=http://localhost:5000/api
```
(Adjust for production deployment base URL.)

## Installation & Run
### Backend
```
cd backend
npm install
node index.js
```

### Frontend
```
cd client
npm install
npm run dev
```
Visit: http://localhost:5173
Created with ❤️ by **Ahmad Bajwa**.
