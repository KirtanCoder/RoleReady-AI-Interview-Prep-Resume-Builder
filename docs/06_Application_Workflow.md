# 06 — Application workflow

## Start and first visit

1. In `Backend/server.js:1-9`, dotenv reads environment, app imports middleware/routes, `connectToDB()` starts, and port 3000 listens. Connection is not awaited; failures are logged rather than stopping the server (`config/database.js:5-15`).
2. Vite serves `Frontend/index.html:10-11`; `src/main.jsx:6-10` mounts `App` inside StrictMode. `App.jsx:9-13` wraps router with auth and report contexts.
3. Browser navigates `/`; `app.routes.jsx:19-20` renders `Protected`. `useAuth.js:49-63` calls `GET /api/auth/get-me` using `auth.api.js:54-64` with cookies. `auth.middleware.js:6-38` verifies token and blacklist; controller loads the user (`auth.controller.js:127-140`). If missing/invalid, client eventually redirects to `/login` (`Protected.jsx:9-17`).
4. `Home` calls `useInterview`, whose effect fetches a report list (`useInterview.js:81-87`). It may fire while auth is still resolving; backend returns 401, which is swallowed/logged (`useInterview.js:47-60`). StrictMode and multiple hook consumers may duplicate calls.

## Sign up or login

`Login.jsx:14-18` / `Register.jsx:14-18` → `useAuth.handleLogin` / `handleRegister` → `auth.api.js` → `auth.routes.js:12,20` → controller. Register checks presence and duplicates, hashes with bcrypt cost 10, saves user, signs one-day JWT (`auth.controller.js:13-55`). Login compares hash (`65-99`). Both place JWT in cookie. Client sets `user` and goes `/`. On failure service returns undefined, hook catches, and page still navigates `/`; `Protected` then redirects. Error text is not presented to user.

## Create a report

`Home.handleGenerateReport:15-19` reads file ref and text → `useInterview.generateReport:18-31` → `interview.api.js:12-25` builds multipart `jobDescription`, `selfDescription`, `resume` → `POST /api/interview/` → `authUser` → `upload.single('resume')` (`interview.routes.js:15`) → `PDFParse` gets text (`interview.controller.js:13`) → `generateInterviewReport` prompts Gemini and JSON parses response (`ai.service.js:35-53`) → `InterviewReport.create` saves AI fields and owner (`interview.controller.js:22-28`) → 201 with full report → client stores result and navigates `/interview/<id>`.

Missing upload: `req.file.buffer` throws. DOCX: parser expects PDF and usually fails. Invalid AI JSON, quota errors, invalid schema or DB failure can abort the request. The client catches/logs but then dereferences `response` (`useInterview.js:30`), and Home also uses `data._id` (`Home.jsx:18`); no useful user error appears. Express 5 normally forwards rejected async handlers to its default error handling, but no custom structured error middleware exists (`app.js:1-25`).

## Read and download

- Home list: `GET /api/interview/` → authenticated controller `find({user:req.user.id}).sort({createdAt:-1}).select(...)` → summaries (`interview.controller.js:62-69`) → list at `Home.jsx:125-139`.
- Detail: browser route `/interview/:interviewId` → effect in `useInterview.js:81-87` **and** effect in `Interview.jsx:65-69` → duplicate `GET /api/interview/report/:id` → owner-filtered lookup (`interview.controller.js:40-55`) → tabs/cards/score/gaps. Invalid ObjectId likely becomes a server error rather than 404.
- Download: button `Interview.jsx:105-110` → hook `getResumePdf:62-79` → Axios blob POST (`interview.api.js:53-58`) → controller `findById` → AI generates HTML (`ai.service.js:79-109`) → Puppeteer Chromium renders bytes (`60-76`) → response `application/pdf` → browser object URL triggers download. **Owner check is absent here.**
- Logout: client `auth.api.js:42-52` sends `GET /api/auth/logout`; controller inserts current token into blacklist, clears cookie (`auth.controller.js:108-120`). Future requests with same token fail `authUser` blacklist check (`auth.middleware.js:16-24`).

## Where data lives

React Context holds transient in-memory state; MongoDB holds users, reports and revoked tokens. Browser cookie holds the signed JWT. Uploaded PDF file bytes are buffered by Multer and text extracted; original PDF bytes are not stored, but extracted text is stored (`interview.controller.js:13-27`). Gemini sees concatenated résumé text, self description and job description (`ai.service.js:38-42,85-96`).
