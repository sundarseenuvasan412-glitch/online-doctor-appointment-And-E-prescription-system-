# Online Doctor Appointment & E-Prescription System (MERN)

Full-stack healthcare app with **Admin**, **Doctor**, and **Patient** roles, JWT auth, appointments, e-prescriptions, and an AI health assistant chatbot.

---

## Prerequisites

- **Node.js** (v18+)
- **MongoDB** running locally or a connection string (e.g. [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))

---

## 1. Backend

### 1.1 Install dependencies

```bash
cd backend
npm install
```

### 1.2 Environment

Copy the example env and edit if needed:

```bash
copy .env.example .env
```

Edit `backend/.env`:

- **MONGO_URI** – MongoDB URL (e.g. `mongodb://localhost:27017` or your Atlas URI)
- **JWT_SECRET** – Any strong secret for JWT signing
- **CLIENT_URL** – Frontend URL (default `http://localhost:5173`)

Optional (for real AI chatbot answers):

- **AI_API_KEY**, **AI_API_URL**, **AI_MODEL** – e.g. OpenAI API key and `https://api.openai.com/v1/chat/completions`

### 1.3 Seed sample data (recommended)

Creates an admin, a patient, and a doctor:

```bash
npm run seed
```

Example logins after seed:

| Role   | Email               | Password   |
|--------|---------------------|------------|
| Admin  | admin@hospital.com  | Admin@123  |
| Patient| patient@example.com | Patient@123|
| Doctor | doctor@example.com  | Doctor@123 |

### 1.4 Start backend

**Development (with auto-reload):**

```bash
npm run dev
```

**Production:**

```bash
npm start
```

Backend runs at **http://localhost:5000** (or the port in `PORT` in `.env`).

---

## 2. Frontend

### 2.1 Install dependencies

From the project root:

```bash
cd frontend
npm install
```

### 2.2 Environment (optional)

Create `frontend/.env` if the API is not on localhost:

```env
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

### 2.3 Start frontend

```bash
npm run dev
```

Frontend runs at **http://localhost:5173**.

---

## 3. Run everything (summary)

1. **Start MongoDB** (if local).
2. **Backend:**
   ```bash
   cd backend
   npm install
   copy .env.example .env
   npm run seed
   npm run dev
   ```
3. **Frontend** (new terminal):
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
4. Open **http://localhost:5173** and log in with the seeded users (e.g. Patient: `patient@example.com` / `Patient@123`).

---

## Build for production

- **Backend:** `cd backend && npm start` (after setting `NODE_ENV=production` and proper env vars).
- **Frontend:** `cd frontend && npm run build` then serve the `dist` folder with any static server or your backend.

---

## Quick reference

| Service   | URL                  | Command        |
|----------|----------------------|----------------|
| Backend  | http://localhost:5000 | `cd backend && npm run dev` |
| Frontend | http://localhost:5173 | `cd frontend && npm run dev` |
