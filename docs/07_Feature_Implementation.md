# 07 — Feature-by-feature implementation

| Feature | Frontend → backend → data / external service | Validation / error / status |
|---|---|---|
| Register | `Register.jsx` → `useAuth.handleRegister` → `auth.api.register` → `auth.routes.js:12` → `registerUserController` → `users` | Presence/duplicate check, bcrypt, JWT cookie; no email format/password policy on server; UI discards errors. Implemented. |
| Login | `Login.jsx` → hook/API → `auth.routes.js:20` → `loginUserController` → `users` | Wrong credentials 400; empty/malformed body not normalized. Implemented. |
| Restore session | `useAuth.js:49-63` → GET get-me → `authUser` + `getMeController` → `users`/`blacklistTokens` | Missing/invalid token 401; `user=null` redirects; repeated requests possible. Implemented. |
| Logout | `useAuth.handleLogout` → API GET → `logoutUserController` → `blacklistTokens` | Cookie cleared; no login required; token retention unbounded. Implemented. No visible logout button found in Home/Interview. |
| Upload and report creation | `Home.jsx:15-19,48-120` → `useInterview.generateReport` → multipart API → auth + Multer → PDFParse → Gemini → `InterviewReport.create` | File limit 3 MiB; missing PDF and DOCX unsupported; no server field validation; failures can crash frontend path. Conditional implementation for valid PDF/AI/DB. |
| Recent reports | Home + `useInterview.getReports` → GET list → owner-scoped Mongo `find`, newest first | Excludes large detail fields via `.select`; no pagination. Implemented. |
| Detailed report | `Interview.jsx` → hook/detail GET → owner-scoped `findOne` | Not found 404; malformed ID unhandled; duplicate fetch. Implemented. |
| Section navigation and answer cards | `Interview.jsx:8-56,117-185` uses state and saved arrays; no backend write | Simple UI state; questions are generated examples, not assessed interview responses. Implemented. |
| Tailored résumé PDF | Interview button → blob API → PDF controller → Gemini HTML → Puppeteer | No owner check or HTML sanitization; rendering may fetch external resources; no live verification. Implemented with high security risk. |

**Advertised only:** `Home.jsx:83-108` says PDF/DOCX max 5 MB and either file or self-description is acceptable. Actual backend parses `req.file.buffer` as PDF and Multer enforces 3 MiB (`file.middleware.js:7`; `interview.controller.js:13`). The 'drag & drop' label activates a file picker; no drag/drop event handlers appear. `Home.jsx:56-57` shows `0 / 5000 chars` constantly. Footer privacy/terms/help anchors point to `#` (`Home.jsx:141-146`).

**Not found:** spoken/chat mock interview, scoring submitted answers, editing/deleting reports, admin dashboard, notifications, analytics, report search, verified ATS score, automatic factual check or deployment automation. Do not claim these in an interview.
