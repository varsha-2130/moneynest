# MoneyNest: A Money Management Learning Hub (MERN)

MoneyNest teaches students the basics of managing money through structured courses, searchable study notes, a scored quiz and a personal progress dashboard. It is a full MERN-stack application: **MongoDB, Express, React (Vite) and Node.js**.

It follows the same idea as a front-end-only learning portal (courses, notes, quiz, progress, profile) but adds what such a project usually lists as "future work": **real server-side authentication, a database, certificates and an admin panel**.

> Educational content only. Nothing in the app is financial advice.

## Features

| Area | What it does |
|---|---|
| Accounts | Register and log in with validation, show/hide password, JWT sessions, passwords hashed with bcrypt |
| Roles | `student` and `admin`. Admin pages are protected in the browser and again on the server |
| Dashboard | Overall progress bar, courses completed, latest and best quiz score, a "Continue learning" button |
| Courses | 4 courses with 5 lessons each (20 lessons): search and filter by status |
| Lessons | Explanation, real-life example and key takeaway; mark complete or undo; progress saved in the database |
| Notes | 8 notes with important points, key terms and a practical tip; search and category filter |
| Quiz | 12 questions. **Scored on the server**, so answers are never sent to the browser early. Review with explanations, retake, attempt history |
| Certificate | Unlocks only when every lesson of a course is complete (checked on the server). Print or save as PDF |
| Profile | Edit name, learning summary, achievement badges, quiz history |
| Admin panel | Statistics, list of students with progress, add/edit/delete notes |
| Responsive | Works from 390px phone screens to desktop, with a mobile menu |

## Course content

1. **Money Basics:** what money is, needs vs wants, income and expenses, inflation, SMART goals
2. **Budgeting and Saving:** why budget, the 50/30/20 rule, tracking spending, emergency fund, pay yourself first
3. **Banking and Digital Payments:** bank accounts, UPI, spotting payment scams, debit vs credit cards, safe banking habits
4. **Investing and Credit Basics:** compound interest, risk and return, diversification, mutual funds and SIPs, credit score

## Folder structure

```
moneynest/
├── server/
│   ├── config/db.js              MongoDB connection (+ optional DNS fix)
│   ├── models/                   User, Course, Note, Question, Progress, QuizAttempt
│   ├── middleware/               auth.js (protect, adminOnly), error.js
│   ├── controllers/              auth, course, progress, note, quiz, dashboard, admin
│   ├── routes/index.js           every API route in one place
│   ├── data/content.js           all courses, notes and quiz questions
│   ├── seed.js                   loads admin account + content
│   └── server.js                 app entry point
└── client/src/
    ├── context/                  AuthContext (login state), ToastContext (messages)
    ├── components/               Layout, ProtectedRoute, ProgressBar
    ├── pages/                    Login, Register, Dashboard, Courses, CourseDetail,
    │                             Notes, Quiz, Profile, Certificate, Admin, NotFound
    ├── api.js                    axios instance that attaches the JWT
    └── index.css                 all styling
```

## How to run

**You need:** Node.js 18+ and a MongoDB database (a free MongoDB Atlas cluster is easiest; nothing to install).

```bash
# 1. Install everything
npm run install:all

# 2. Create the server settings file
cd server
copy .env.example .env          # Mac/Linux: cp .env.example .env
# open server/.env and set MONGO_URI, JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD
cd ..

# 3. Load the admin account and all content
npm run seed

# 4. Start (two terminals)
npm run server                  # API  -> http://localhost:5000
npm run client                  # site -> http://localhost:5173
```

Open http://localhost:5173. Register a student account, or log in as the admin with the email and password from your `.env` (defaults: `admin@moneynest.com` / `Admin12345`).

### MongoDB Atlas link format
`mongodb+srv://USERNAME:PASSWORD@cluster0.xxxxx.mongodb.net/moneynest?appName=Cluster0`
(put the database name `moneynest` before the `?`; use a password with letters and numbers only).

### Common problems

| Problem | Fix |
|---|---|
| PowerShell says "running scripts is disabled" | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, or use Command Prompt |
| `querySrv ECONNREFUSED` | Your network blocks Atlas DNS. In `server/.env` remove the `#` before `DNS_SERVERS=8.8.8.8,1.1.1.1`, or use a phone hotspot |
| `bad auth` | Wrong username or password in `MONGO_URI` |
| Login says invalid | Run `npm run seed` again and use the email and password from `.env` |
| Want to reload all content from scratch | `npm run seed:reset` (also clears progress and quiz history) |

## API reference

All routes start with `/api`. "Login" means `Authorization: Bearer <token>`.

| Method | Route | Access | Purpose |
|---|---|---|---|
| POST | `/auth/register` | Public | Create a student account |
| POST | `/auth/login` | Public | Returns `{ token, user }` |
| GET / PUT | `/auth/me` | Login | Current user / change name |
| GET | `/dashboard` | Login | Progress summary and next lesson |
| GET | `/courses` | Login | Courses with the user's progress |
| GET | `/courses/:id` | Login | Lessons and completed lesson ids |
| GET | `/courses/:id/certificate` | Login | Certificate data (403 until course complete) |
| POST | `/progress` | Login | Mark a lesson complete `{ courseId, lessonId }` |
| DELETE | `/progress/:courseId/:lessonId` | Login | Undo completion |
| GET | `/notes?search=&category=` | Login | List and filter notes |
| GET | `/quiz/questions` | Login | Questions **without** answers |
| POST | `/quiz/submit` | Login | Scores on the server, returns review |
| GET | `/quiz/attempts` | Login | The user's quiz history |
| POST / PUT / DELETE | `/notes`, `/notes/:id` | Admin | Manage notes |
| GET | `/admin/stats`, `/admin/users` | Admin | Statistics and student list |

## Database design (MongoDB collections)

| Collection | Main fields | Notes |
|---|---|---|
| `users` | name, email (unique), password (hashed), role | Password hidden by default (`select: false`) |
| `courses` | slug, title, description, level, icon, order, **lessons[]** | Lessons are embedded: always read together with their course |
| `notes` | title, category, points[], terms[{term, meaning}], tip | |
| `questions` | question, options[4], answerIndex, explanation | `answerIndex` and `explanation` hidden by default |
| `progresses` | user, course, lessonId | One document per completed lesson; unique index on (user, course, lessonId) |
| `quizattempts` | user, score, total, percent, createdAt | One document per attempt |

## Security decisions

- Passwords are hashed with bcrypt and never returned by the API.
- JWT is verified on every protected route; admin routes also check the role on the server.
- The `role` field is ignored at registration, so nobody can make themselves an admin.
- Quiz answers stay on the server until the quiz is submitted.
- Search text is escaped before it is used in a regular expression.
- Known limitation: the token is kept in `localStorage` for simplicity. A production system would use httpOnly cookies.

## Viva questions and short answers

**What is the MERN stack?** MongoDB (database), Express (server framework), React (user interface) and Node.js (runtime). The whole application is written in JavaScript.

**How does login work?** The browser posts email and password to `/api/auth/login`. The server finds the user, compares the password with bcrypt and returns a JWT signed with `JWT_SECRET`. React stores it and an axios interceptor sends it as `Authorization: Bearer <token>` on every request. The `protect` middleware verifies it.

**How is admin access protected?** Two layers. React's `ProtectedRoute adminOnly` hides the pages, and the `adminOnly` middleware on the server returns 403 for non-admins. The server check is the real protection.

**Why is the quiz scored on the server?** If the browser had the answers, a student could read them from the network tab. The `answerIndex` field is `select: false`, so it is only loaded inside the submit handler.

**Why are lessons embedded in the course document?** They are always read together and are never queried on their own, so one read returns everything. Progress is a separate collection because it belongs to the user and grows with use.

**What does the unique index on progress do?** It stops the same lesson from being saved twice for a user, even if the button is clicked twice.

**What is middleware?** A function `(req, res, next)` that runs before the final handler. Here: `cors`, `express.json`, `protect`, `adminOnly` and the error handler.

**How is the certificate secured?** The server counts the user's completed lessons for that course and returns 403 unless they equal the total, so changing the URL does not unlock it.

**What is React Context used for?** `AuthContext` shares the logged-in user across every page without passing props. `ToastContext` shows messages from any page.

**What is the Vite proxy?** In development it forwards `/api` calls from port 5173 to the API on port 5000, so the client uses relative URLs and avoids CORS problems.

**How would you deploy it?** Database on MongoDB Atlas. Set `NODE_ENV=production`, run `npm run build` in `client`, and start the server; it then serves the built React app and the API from one URL (for example on Render or Railway).

## Limitations and future scope

- Tokens in `localStorage` (use httpOnly cookies in production); no password reset or email verification.
- Admin can manage notes only; courses and quiz questions are changed in `server/data/content.js` and re-seeded.
- Ideas to add: admin editing of courses and quiz questions, a budget calculator, per-topic quiz scores, a leaderboard, email certificates, automated tests.
