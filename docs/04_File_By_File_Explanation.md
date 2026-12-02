# 04 — File-by-file explanation

All paths are relative to the repository root; references use actual snapshot line numbers. Each entry says what imports it, what it does, and what breaks if removed. Configuration/assets are mapped in `03_Folder_Structure.md`. There are no test source files.

## Backend: startup and infrastructure

| File | Imports / important symbols | Input → output; connection and removal effect |
|---|---|---|
| `Backend/server.js:1-9` | dotenv, `app`, `connectToDB` | Environment → starts DB attempt and HTTP listener on 3000. Remove: no backend process entry. The DB promise is not awaited. |
| `Backend/src/app.js:1-25` | Express, cookie-parser, cors, both route modules; `app` | HTTP requests → JSON/cookies/CORS → `/api/auth`, `/api/interview`. Remove: `server.js` cannot import configured app. |
| `Backend/src/config/database.js:1-17` | Mongoose; `connectToDB()` | `MONGO_URI` → `mongoose.connect`; catches/logs failure. Remove: models have no configured connection. |
| `Backend/src/middlewares/auth.middleware.js:1-43` | JWT, blacklist model; `authUser(req,res,next)` | Cookie → blacklist lookup → JWT verify → `req.user`, or 401. Remove: private routes fail to import their gate. The token's user still exists only as a claim; no user lookup here. |
| `Backend/src/middlewares/file.middleware.js:1-12` | Multer `upload` | multipart `resume` → `req.file.buffer` in RAM; 3 MiB max. Remove: report controller has no uploaded buffer. No file type filter. |

`server.js` calls `connectToDB()` without `await`; MongoDB connection may fail after listening, and the catch in `database.js:12-14` suppresses the startup failure. `app.js:9-12` permits one origin and cookies, not arbitrary deployed frontend URLs.

## Backend: data models

| File | Fields / purpose | Consumers; removal effect |
|---|---|---|
| `Backend/src/models/user.model.js:4-25` | `username`, `email` (required, unique indexes), `password` (required hash); model `users` | `auth.controller.js` register/login/get-me. Remove: accounts cannot be persisted or retrieved. `unique` is an index, not a complete validation strategy. |
| `Backend/src/models/blacklist.model.js:4-16` | `token` required, timestamps; model `blacklistTokens` | Logout writes; middleware reads. Remove: logout and protected requests fail to import. No TTL index: revoked tokens accumulate indefinitely. |
| `Backend/src/models/interviewReport.model.js:4-102` | Subschemas for question `{question,intention,answer}`, gap `{skill,severity}`, plan `{day,focus,tasks}`; root `{jobDescription,resume,selfDescription,matchScore,technicalQuestions,behavioralQuestions,skillGaps,preparationPlan,user,title}` + timestamps | Interview controller creates/queries. Remove: report lifecycle fails. `user` references `users`, but is not required. |

## Backend: routes and controllers

| File | Imports / functions | Input, output and impact |
|---|---|---|
| `Backend/src/routes/auth.routes.js:1-39` | Router, auth controller, `authUser` | Maps `POST /register`, `POST /login`, `GET /logout`, `GET /get-me`. Mounted at `/api/auth` in `app.js:20`. Remove: no account HTTP endpoints. Logout is not guarded. |
| `Backend/src/controllers/auth.controller.js:1-151` | user model, bcrypt, JWT, blacklist. `registerUserController:11` checks required fields and duplicate username/email, hashes password, creates user, signs JWT, sets cookie, returns 201 user. `loginUserController:65` finds by email, compares hash, returns cookie and user. `logoutUserController:108` blacklists cookie and clears it. `getMeController:127` fetches user by decoded ID. | JSON credentials/cookie → JSON user or error. Remove: auth routes have no handlers. No try/catch or uniform validation; missing user on get-me can throw. |
| `Backend/src/routes/interview.routes.js:1-42` | Router, auth middleware, upload, controller | Maps post report, get one/list, post PDF; all use `authUser`; report creation also uses `upload.single('resume')`. Mounted `/api/interview` at `app.js:21`. Remove: no report endpoints. |
| `Backend/src/controllers/interview.controller.js:1-98` | PDFParse, AI service, report model. `generateInterViewReportController:11` reads buffer, parses PDF, asks AI, stores report under `req.user.id`, returns 201. `getInterviewReportByIdController:40` filters by ID **and owner**; returns 404 if missing. `getAllInterviewReportsController:62` filters by owner, sorts newest, selects summary fields. `generateResumePdfController:75` loads by ID **without owner filter**, asks AI for PDF, sends PDF. | Upload/ID → JSON report/list or PDF. Remove: route handlers cease working. Fix owner filter before deployment. |

Example of the key difference:

```js
// Current single-report read: owner scoped
interviewReportModel.findOne({ _id: interviewId, user: req.user.id })
// Current PDF read: only ID scoped; any logged-in user who knows the ID can request it
interviewReportModel.findById(interviewReportId)
```

## Backend: AI/PDF service

`Backend/src/services/ai.service.js:1-116` imports GoogleGenAI, Zod, schema converter and Puppeteer. `ai` initializes with `GOOGLE_GENAI_API_KEY` at module load. `interviewReportSchema:11-33` declares expected AI response keys. `generateInterviewReport:35-56` interpolates candidate data into a prompt, requests JSON from `gemini-3-flash-preview`, and `JSON.parse`s text. `generateResumePdf:79-114` requests an `{html}` object, parses it and passes HTML to `generatePdfFromHtml:60-77`, which launches Chromium, sets content, writes A4 bytes and closes the browser. Both functions return data to the interview controller. Remove: report generation and PDF downloads fail. **Zod defines a response schema but returned JSON is not validated with `.parse()`**; model response can still fail JSON parsing or model validation.

## Frontend: entry, routing, shared state

| File | Imports / symbols | Behavior; removal effect |
|---|---|---|
| `Frontend/index.html:1-13` | `/src/main.jsx`, favicon | DOM `#root` for React. Remove: Vite has no HTML entry. Title/favicon remain template defaults. |
| `Frontend/src/main.jsx:1-10` | StrictMode, createRoot, App, global SCSS | Mounts app. Remove: blank UI. StrictMode may repeat effects in development. |
| `Frontend/src/App.jsx:1-17` | RouterProvider, router, AuthProvider, InterviewProvider | Wraps route views with shared state. Remove: provider/hook access breaks. |
| `Frontend/src/app.routes.jsx:1-26` | Router, Login, Register, Protected, Home, Interview | Defines four paths, protects home/detail. Remove: navigation fails. No 404 page. |
| `Frontend/src/features/auth/auth.context.jsx:1-22` | createContext, useState; `user`, `loading` | State holder provided by App. Remove: useAuth cannot read context. Starts `loading=true` until get-me completes. |
| `Frontend/src/features/interview/interview.context.jsx:1-16` | createContext, useState; `loading`, `report`, `reports` | Shared report state. Remove: useInterview throws/misses data. |

## Frontend: auth feature

| File | Imports / functions | Input → output and removal effect |
|---|---|---|
| `features/auth/components/Protected.jsx:1-20` | `useAuth`, Navigate | Shows loading, redirects when no user, else children. Remove: protected route element fails. Import of React is unused under JSX transform. |
| `features/auth/hooks/useAuth.js:1-66` | Context, API functions, useEffect; `handleLogin`, `handleRegister`, `handleLogout` and get-me effect | Calls service, updates shared user/loading. Remove: pages/guard lose auth behavior. Each caller installs the get-me effect, so mounted consumers can duplicate requests; catches swallow failures. |
| `features/auth/services/auth.api.js:1-66` | Axios client with localhost base URL + credentials; `register`, `login`, `logout`, `getMe` | Calls four backend routes; on error logs/swallows and returns undefined. Remove: auth has no network bridge. |
| `features/auth/pages/Login.jsx:1-50` | React state, navigation, Link, hook, auth form SCSS | Email/password form; submit awaits hook then navigates to `/` regardless of success. Remove: `/login` fails. |
| `features/auth/pages/Register.jsx:1-60` | React state, navigation, Link, hook | Username/email/password form; same unconditional navigation. Remove: `/register` fails. Auth SCSS is imported by Login, so direct register page styling may depend on navigation/import order in dev/build. |

## Frontend: interview feature

| File | Imports / functions | Input → output and removal effect |
|---|---|---|
| `features/interview/services/interview.api.js:1-59` | Axios, FormData; `generateInterviewReport`, `getInterviewReportById`, `getAllInterviewReports`, `generateResumePdf` | Multipart post, JSON gets, PDF blob post. Remove: report hook has no transport. Appends `resumeFile` even when undefined. |
| `features/interview/hooks/useInterview.js:1-91` | Context, API, useParams/useEffect; `generateReport`, `getReportById`, `getReports`, `getResumePdf` | Loads list or detail by route param; stores shared report; creates download link. Remove: Home/Interview cannot fetch. Error paths dereference `response` after catch at lines 30/44/59; blob URL and link are not released. |
| `features/interview/pages/Home.jsx:1-151` | React state/ref, hook, navigation, home SCSS; `handleGenerateReport:15` | User enters job description/self description, chooses file, posts then navigates with report ID; list renders saved summaries. Remove: home route/form/list unavailable. `char-counter` is hardcoded, file UI claims DOCX/5 MB but parser accepts only PDF/3 MiB. |
| `features/interview/pages/Interview.jsx:1-195` | React state/effect, hook, route params, interview SCSS; `QuestionCard:15`, `RoadMapDay:42`, `Interview:60` | Tabs technical/behavioral/roadmap, expands answers, shows score/gaps, requests PDF. Remove: report route unavailable. It duplicates `useInterview` detail fetch at `65-69`. |

## Frontend: styling and tooling

| File | Role and dependent file | If removed |
|---|---|---|
| `Frontend/src/style.scss:1-22` | Global box sizing, dark background, text; imports `style/button.scss`; imported by `main.jsx:4` | Global presentation and button import lost. |
| `Frontend/src/style/button.scss:1-20` | Shared `.button` / `.primary-button` rules used by login/register/download | Buttons lose styled appearance, Sass import fails. |
| `Frontend/src/features/auth/auth.form.scss:1-53` | Forms, inputs, links; imported by `Login.jsx:3` | Authentication page layout lost. |
| `Frontend/src/features/interview/style/home.scss`, `interview.scss` | Layout, states, cards, sidebars; imported by Home/Interview at line 2 | Corresponding page layout lost. |
| `Frontend/vite.config.js`, `eslint.config.js`, `package.json`, lock, `public/vite.svg`, `README.md` | Build/lint setup, dependency graph, template icon/readme | See exact inventory and consumers in `03_Folder_Structure.md`; template readme does not document this app. |

Read the execution paths in `06_Application_Workflow.md` after this inventory. Names like `generateInterViewReportController` retain the source's unusual capitalization.
