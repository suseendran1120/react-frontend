# AI Resume Screener

A full-stack MERN application that lets recruiters upload candidate resumes, define job profiles, and get AI-powered match scores, skill breakdowns, and ranked shortlists — all in one place.

> Built with **MongoDB · Express · React (Vite) · Node.js**, JWT auth, and a hybrid keyword + skill-matching scoring engine.

---

## ✨ Features

- 🔐 **JWT authentication** — recruiters register, log in, manage their own jobs & resumes
- 📋 **Job profiles** — define required skills (with weights), experience range, education level, and bonus keywords
- 📤 **Resume upload** — drag-and-drop PDF/DOCX upload (up to 5 MB)
- 🤖 **AI scoring** — instant weighted scoring across skills (40%), experience (30%), education (15%), keywords (15%) with a 0–100 match score and a recommendation tier
- 📊 **Ranked candidate list** — sortable, filterable by job / status / min-score
- 🧠 **Detailed analysis** — radar chart, component score bars, matched/missing skills, strengths/weaknesses, recruiter notes
- 📈 **Dashboard** — top candidates bar chart and pipeline stats
- 🎨 **Tailwind UI** — clean, responsive, modern

---

## 🧱 Tech stack

| Layer    | Tech                                                                 |
|----------|----------------------------------------------------------------------|
| Frontend | React 18, Vite, React Router 6, Tailwind CSS, Axios, Recharts, react-hot-toast |
| Backend  | Node.js, Express, Mongoose, JWT, bcryptjs, Multer                    |
| Parsing  | `pdf-parse`, `mammoth` (DOCX → text)                                 |
| AI       | Hybrid keyword/skill matcher with weighted components                 |
| DB       | MongoDB (local or Atlas)                                             |

---

## 📁 Project structure

```
ai-resume-screener/
├── backend/
│   ├── config/db.js
│   ├── controllers/        # auth, job, resume
│   ├── middleware/         # authMiddleware
│   ├── models/             # User, JobProfile, Resume
│   ├── routes/             # /api/auth, /api/jobs, /api/resumes
│   ├── services/           # resumeParser + aiScorer
│   ├── uploads/            # uploaded PDFs/DOCX land here
│   ├── .env                # PORT, MONGODB_URI, JWT_SECRET
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/     # Auth, Dashboard, Jobs, Resume, Layout
│   │   ├── context/        # AuthContext
│   │   ├── services/       # api.js (Axios)
│   │   ├── App.jsx         # Routes + protected layout
│   │   ├── main.jsx        # Entry
│   │   └── index.css       # Tailwind directives + utility classes
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── vite.config.js
└── README.md
```

---

## ⚙️ Prerequisites

- **Node.js 18+** and **npm**
- **MongoDB** running locally on `mongodb://localhost:27017`, **or** an Atlas connection string

> Verify with `mongosh` or Compass that the DB is reachable.

---

## 🚀 Setup & run

### 1. Install dependencies

```bash
# In one terminal
cd backend
npm install

# In another terminal
cd frontend
npm install
```

### 2. Configure environment

`backend/.env` (already provided — edit if needed):

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/resume_screener
JWT_SECRET=replace_me_with_a_long_random_string
JWT_EXPIRE=7d
```

### 3. Start the backend

```bash
cd backend
npm run dev
```

You should see:

```
✅ MongoDB connected: localhost/resume_screener
🚀 Server running on port 5000
```

### 4. Start the frontend

```bash
cd frontend
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

The Vite dev server proxies `/api` and `/uploads` to the backend on port 5000.

---

## 🧪 Usage walkthrough

1. **Register** a recruiter account on `/register`.
2. **Create a job profile** at `/jobs/new`:
   - Title (required)
   - Required skills with weights (e.g. `react: 8`, `typescript: 6`)
   - Min/max years of experience
   - Minimum education level
   - Optional keywords
3. **Upload resumes** at `/resumes/upload`:
   - Drag-and-drop a PDF/DOCX
   - Optionally pick a job profile to score against
   - The AI scores instantly and you land on the analysis page
4. **Browse candidates** at `/resumes`:
   - Filter by job, status, minimum score
   - Sort by score descending by default
   - Change status inline (`pending` → `shortlisted` → `interview` → `hired`)
5. **Dashboard** at `/` shows pipeline stats and top 5 candidates.

---

## 🤖 How the AI scoring works

The scorer (`backend/services/aiScorer.js`) returns a 0–100 score using a weighted blend:

| Component   | Weight | Algorithm                                                              |
|-------------|--------|------------------------------------------------------------------------|
| **Skills**  | 40 %   | Weighted Jaccard — each required skill has a 1–10 weight               |
| **Experience** | 30 % | Ratio of `years` to `requiredExperience.min` (capped & tiered)         |
| **Education** | 15 %  | Level-hierarchy match (`bachelors` < `masters` < `phd`) + field match  |
| **Keywords** | 15 %   | Weighted keyword presence in raw resume text                           |

Tier mapping: **≥80 highly_recommended · ≥60 recommended · ≥40 maybe · <40 not_recommended**.

> **Extension hook:** `aiScorer.js` is structured so you can drop in a Claude / OpenAI call to replace or augment the heuristics — just swap the `analyzeResume` method's body.

---

## 🛣️ API surface

| Method | Endpoint                        | Auth | Description                          |
|--------|---------------------------------|------|--------------------------------------|
| POST   | `/api/auth/register`            | —    | Register a recruiter                 |
| POST   | `/api/auth/login`               | —    | Login → JWT                          |
| GET    | `/api/auth/me`                  | ✓    | Current user                         |
| GET    | `/api/jobs`                     | ✓    | List jobs (paginated)                |
| POST   | `/api/jobs`                     | ✓    | Create job profile                   |
| GET    | `/api/jobs/:id`                 | ✓    | Get one job                          |
| PUT    | `/api/jobs/:id`                 | ✓    | Update job                           |
| DELETE | `/api/jobs/:id`                 | ✓    | Delete job                           |
| POST   | `/api/resumes/upload`           | ✓    | Multipart upload + auto-score        |
| GET    | `/api/resumes`                  | ✓    | List resumes (filters, sort, stats)  |
| GET    | `/api/resumes/:id`              | ✓    | Get full analysis                    |
| POST   | `/api/resumes/:id/analyze`      | ✓    | Re-score against a job               |
| PUT    | `/api/resumes/:id/status`       | ✓    | Update candidate status              |
| POST   | `/api/resumes/:id/notes`        | ✓    | Add recruiter note                   |
| DELETE | `/api/resumes/:id`              | ✓    | Delete resume + file                 |
| GET    | `/api/health`                   | —    | Health check                         |

---

## 🐛 Troubleshooting

- **"MongooseServerSelectionError"** — MongoDB isn't running. Start it (`mongod`) or update `MONGODB_URI`.
- **CORS errors in browser** — confirm backend is on port 5000 and `CLIENT_URL` in `.env` matches your frontend URL.
- **`pdf-parse` crashes on some PDFs** — re-export the PDF or convert to DOCX.
- **Upload fails with "file too large"** — 5 MB limit, configured in `routes/resumeRoutes.js`.

---

## 📝 License

MIT — feel free to fork and extend.