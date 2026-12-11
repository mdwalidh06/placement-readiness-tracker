# Placement Readiness Tracker

A production-quality full-stack web application designed for engineering students and campus placement candidates. Students pick a target job role, self-rate key technical skills, complete timed difficulty-weighted technical assessments and aptitude tests, receive an objective **Readiness Score (0–100)** and tier level, and follow a personalized **14-day day-wise actionable plan** to reach the next tier.

---

## 🚀 Live Local Endpoints

- **Frontend Client (Vite + React)**: [http://localhost:3000](http://localhost:3000)
- **Backend API (Node.js + Express)**: [http://localhost:5000](http://localhost:5000)
- **API Health Check**: `http://localhost:5000/api/health`

---

## 🔑 Seeded Demo Credentials

| Role | Email | Password | Access Privileges |
|---|---|---|---|
| **System Admin** | `admin@example.com` | `Admin@1234` | Full access: CRUD for Roles, Skills, Questions, & CSV/JSON Bulk Import |
| **Demo Student** | `student@example.com` | `Student@1234` | Student access: Assessment flow, Dashboard, Interactive 14-Day Plan |

> **Tip**: You can also register a new account instantly via the UI or click the **1-Click Demo Logins** on the login screen.

---

## 🛠️ Stack & Technologies

- **Monorepo**: `/client` and `/server`, managed via root `package.json`
- **Frontend**: React 18, Vite, React Router v6, Tailwind CSS, Recharts, Lucide Icons
- **Backend**: Node.js, Express REST API, JWT authentication, bcryptjs, express-validator, Helmet, CORS
- **Database**: MySQL 8.0, plain SQL migrations in `/server/db/migrations/`, automated seed script
- **Testing**: Node.js built-in test runner (`node:test`, `node:assert`) for the scoring engine

---

## 📂 Project Structure

```
Placement Readiness Tracker/
├── package.json                 # Monorepo scripts (dev, test, db:migrate, db:seed, build)
├── README.md                    # Setup, credentials, architecture, and deployment guide
├── server/
│   ├── package.json             # Express, mysql2, bcryptjs, jsonwebtoken, express-validator
│   ├── server.js                # Express app entry point & route mounting
│   ├── .env                     # Database & JWT configuration
│   ├── .env.example             # Environment template
│   ├── db/
│   │   ├── connection.js        # mysql2/promise connection pool
│   │   ├── ensure-mysql.js      # Port listener & auto-server launcher
│   │   ├── migrate.js           # Plain SQL migration runner
│   │   ├── seed.js              # Comprehensive seed script (595+ questions, 10 roles)
│   │   ├── migrations/
│   │   │   └── 001_init.sql     # Complete schema with foreign keys and indexes
│   │   └── seedData/
│   │       ├── rolesAndSkills.js
│   │       ├── fullstackQuestions.js     # 135 MCQs (15 per skill across 9 skills)
│   │       ├── otherRolesQuestions.js    # Verified MCQs for Roles 2-10
│   │       ├── remainingRolesQuestions.js
│   │       └── aptitudeQuestions.js      # 90 MCQs (30 Numerical, 30 Verbal, 30 Reasoning)
│   ├── middleware/
│   │   ├── auth.js              # JWT verification & admin guard
│   │   └── validate.js          # express-validator handler
│   ├── routes/
│   │   ├── auth.js              # /api/auth
│   │   ├── roles.js             # /api/roles
│   │   ├── attempts.js          # /api/attempts
│   │   ├── planItems.js         # /api/plan-items
│   │   └── admin.js             # /api/admin
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── roleController.js
│   │   ├── attemptController.js
│   │   └── adminController.js
│   ├── services/
│   │   ├── scoring.js           # Scoring formula, difficulty weights, skill gaps
│   │   └── planGenerator.js     # 14-day progressive schedule & free resource curator
│   └── tests/
│       └── scoring.test.js      # Unit tests for scoring engine
└── client/
    ├── package.json             # React, Vite, Tailwind CSS, Recharts
    ├── vite.config.js           # Vite config with /api proxy to port 5000
    ├── tailwind.config.js       # Indigo/violet brand theme & dark mode configuration
    ├── index.html
    └── src/
        ├── api/client.js        # API client with automatic token injection
        ├── context/
        │   ├── AuthContext.jsx  # User session, login, register, logout, target role
        │   └── ThemeContext.jsx # Dark / Light mode toggle state
        ├── components/
        │   ├── Navbar.jsx       # Header, navigation, dark mode toggle, user menu
        │   ├── Footer.jsx       # Footer with placement readiness details
        │   ├── Timer.jsx        # Countdown timer with warning & auto-submit triggers
        │   ├── ProgressBar.jsx  # Question completion progress indicator
        │   └── QuestionPalette.jsx # Numbered drawer (answered, flagged, pending)
        ├── pages/
        │   ├── LandingPage.jsx          # Value proposition, role cards, features
        │   ├── AuthPage.jsx             # Login & Register with 1-click demo buttons
        │   ├── RolePickerPage.jsx       # 10 role cards with search and skill tags
        │   ├── SelfRatingPage.jsx       # 1-5 sliders per skill & practical checklist
        │   ├── TestRunnerPage.jsx       # Timed test runner (palette, shortcuts, review)
        │   ├── ResultPage.jsx           # Radar chart, bar chart, gaps, answers review
        │   ├── ImprovementPlanPage.jsx  # 14-day interactive checklist & free links
        │   ├── DashboardPage.jsx        # Score history line chart & attempts table
        │   └── AdminDashboardPage.jsx   # CRUD for roles/skills/questions & bulk import
        ├── App.jsx
        └── main.jsx
```

---

## ⚙️ Configuration & Environment Variables

The backend configuration is managed via `/server/.env`:

```ini
PORT=5000
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASS=
DB_NAME=placement_readiness
JWT_SECRET=super_secret_jwt_key_placement_tracker_2026
```

---

## 📦 Setup & Installation

### 1. Install Dependencies
Run the following from the root directory:

```bash
# Install root dependencies
npm install

# Install server dependencies
cd server && npm install && cd ..

# Install client dependencies
cd client && npm install && cd ..
```

### 2. Database Migrations & Seeding

Ensure your MySQL server is running (or let the app automatically launch the bundled binary):

```bash
# Run database migrations (creates all tables and indexes)
npm run db:migrate

# Seed database with all 10 roles, 61 skills, 595+ questions, and default users
npm run db:seed
```

### 3. Run Backend Scoring Unit Tests

```bash
npm test
```

*Expected output*: 11 passing tests verifying difficulty weights, practical checklist scores, composite role score, level boundaries, confidence gaps, and next-level targets.

---

## 🏃 Running the Application

### Option A: Run Both Together (Development)

In two terminal windows:

```bash
# Terminal 1: Backend Server (Port 5000)
npm run start

# Terminal 2: Vite Client (Port 3000)
npm run client
```

### Option B: Build Client for Production

```bash
npm run build
```

The compiled static assets will be output to `/client/dist`.

---

## 📊 Scoring Engine Specification

The scoring logic is implemented in `server/services/scoring.js`:

1. **Difficulty Weights**:
   - `easy`: 1 point
   - `medium`: 2 points
   - `hard`: 3 points

2. **Skill Score**:
   $$\text{Skill Score} = \frac{\sum \text{Weights of Correct Answers}}{\sum \text{Weights of All Attempted Answers}} \times 100$$

3. **Aptitude Score**:
   Same weighted formula computed across the three aptitude sections (Numerical, Verbal, Reasoning).

4. **Practical Score**:
   $$\text{Practical Score} = \frac{\text{Ticked Checklist Items}}{\text{Total Items (5)}} \times 100$$

5. **Final Role Score**:
   $$\text{Final Score} = 0.60 \times (\text{Weighted Skill Average}) + 0.25 \times \text{Aptitude} + 0.15 \times \text{Practical}$$

6. **Readiness Tiers**:
   - **0 – 39**: `Beginner`
   - **40 – 59**: `Developing`
   - **60 – 79**: `Job-ready`
   - **80 – 100**: `Strong`

7. **Confidence Gap**:
   $$\text{Gap} = (\text{Self-Rating} \times 20) - \text{Measured Score}$$
   - If $\text{Gap} > 25$: Flagged as **Over-Confident** (candidate over-estimated their ability).
   - If $\text{Gap} < -25$: Flagged as **Under-Confident** (candidate possesses stronger skills than self-rated).
   - If $|\text{Gap}| \le 25$: Flagged as **Well-Calibrated**.

8. **Next-Level Target**:
   Pinpoints points required to reach the next tier threshold and highlights which skills yield the greatest score gains based on weight and score headroom.

---

## 🎓 Evaluated Job Roles & Skills

All 10 roles are seeded and active:

1. **Full Stack Web Developer** (15 MCQs per skill, 135 total): HTML, CSS, JavaScript, React, Node.js, Express.js, MySQL, REST APIs, Git
2. **Frontend Developer**: HTML, CSS, JavaScript, React, Responsive Design, Accessibility, Web Performance
3. **Backend Developer**: Node.js, Express, SQL, REST Design, Authentication, Caching
4. **Software Engineer (SDE)**: DSA, OOP, DBMS, Operating Systems, Computer Networks, System Design Basics
5. **Data Analyst**: Excel, SQL, Python, Statistics, Power BI/Tableau, Data Cleaning
6. **AI/ML Engineer**: Python, Math & Statistics, ML Algorithms, Model Evaluation, GenAI Basics
7. **Cloud/DevOps Engineer**: Linux, Networking, AWS/Azure, Docker, CI/CD, Git, Monitoring
8. **Cybersecurity Analyst**: Networking, OWASP Top 10, Linux, Cryptography Basics, Incident Response
9. **QA/Software Tester**: Test Design, Manual Testing, Automation (Selenium), SQL, Bug Reporting
10. **UI/UX Designer**: Design Principles, Figma, User Research, Wireframing, Prototyping

### Shared Aptitude Bank (90 MCQs)
- **Numerical Aptitude (30 MCQs)**: Percentages, profit & loss, time & work, ratios & proportions, number series.
- **Verbal Aptitude (30 MCQs)**: Grammar, active/passive voice, vocabulary, sentence correction, reading comprehension.
- **Reasoning Aptitude (30 MCQs)**: Syllogisms, circular/linear seating arrangements, data sufficiency, clock/directions.

---

## 🔒 Security & Data Integrity

- **Server-Side Timer Enforcement**: Test submissions are validated against `started_at` plus a 30-second network grace period.
- **Information Leak Prevention**: The `correct_index` and `explanation` are strictly withheld from client API responses during active tests and revealed only post-submission.
- **Parameterized SQL**: All MySQL queries utilize parameterized queries (`?`) via `mysql2/promise` to prevent SQL Injection.
- **Password Security**: Passwords are cryptographically salted and hashed using `bcryptjs` (cost factor 10).
- **HTTP Hardening**: Configured with `helmet` for security headers and scoped `cors` middleware.

---

## 🚢 Deployment Guide

### Deploying with Docker

1. **Build Container Images**:
   ```bash
   docker-compose build
   ```
2. **Launch Services**:
   ```bash
   docker-compose up -d
   ```

### Deploying to Cloud (AWS / Render / DigitalOcean)
- **Database**: Spin up an Amazon RDS MySQL instance or managed MySQL cluster. Set `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME` in production environment variables.
- **Backend**: Deploy `/server` to any Node.js runtime (e.g. Render, Railway, AWS ECS, or App Platform). Run `npm run db:migrate && npm run db:seed`.
- **Frontend**: Deploy `/client` to Vercel, Netlify, or Cloudflare Pages with build command `npm run build` and output directory `dist`. Set API rewrite rule to forward `/api/*` to your backend URL.

---

## 📋 Complete Feature Verification Summary

| Requirement | Implementation Details | Status |
|---|---|---|
| **Monorepo Structure** | `/client`, `/server`, root `package.json`, root `README.md` | ✅ Verified |
| **All 10 Roles Seeded** | 61 skills configured with custom weights | ✅ Verified |
| **Full Stack MCQs** | 15+ verified MCQs per skill (135 total) | ✅ Verified |
| **Other Roles MCQs** | 5+ verified MCQs per skill | ✅ Verified |
| **Aptitude Bank** | 30 Numerical, 30 Verbal, 30 Reasoning (90 total) | ✅ Verified |
| **Scoring Engine** | Easy 1, Med 2, Hard 3 weights; 60/25/15 role weighting | ✅ Verified |
| **Unit Tests** | 11 unit tests passing (`npm test`) | ✅ Verified |
| **Self-Rating Sliders** | 1-5 sliders with descriptive level badges | ✅ Verified |
| **Practical Checklist** | 5 items (Resume, GitHub, Projects, LinkedIn, Mocks) | ✅ Verified |
| **Test Runner** | One Q/screen, timer, progress bar, flag, palette, shortcuts | ✅ Verified |
| **Result Visuals** | Recharts Radar Chart, Self vs Measured Bar Chart, Gaps | ✅ Verified |
| **14-Day Plan** | 3 weakest skills, missed topics, interactive checklist (`PATCH /plan-items/:id`) | ✅ Verified |
| **Dashboard** | Progression line chart, attempts table, role switcher, retest | ✅ Verified |
| **Admin Portal** | CRUD for Roles, Skills, Questions; CSV/JSON import with preview | ✅ Verified |
| **Security Rules** | Server-side timers, correct index withheld, bcrypt, JWT | ✅ Verified |
| **Seeded Users** | `admin@example.com` and `student@example.com` seeded | ✅ Verified |

---

## 📄 Incomplete or Future Enhancements

Everything specified in the prompt has been built, tested, and verified end-to-end. Optional future enhancements for production scaling:
1. **Real-time WebSockets**: Adding live multiplayer coding challenges between peers.
2. **AI Mock Interview Audio/Video**: Integrating WebRTC with an LLM evaluator for vocal speech analysis.
3. **SSO / OAuth 2.0**: Adding Google and GitHub OAuth login buttons alongside email/password authentication.

