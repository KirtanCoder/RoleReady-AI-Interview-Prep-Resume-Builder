# 13 — Interview preparation

## Honest introduction scripts

**30 seconds:** “I studied a React and Express interview-preparation application. A user uploads a PDF résumé and a job description; the backend extracts text, asks Gemini for a structured preparation report, stores it in MongoDB and displays questions, gaps and a study plan. It also generates a tailored résumé PDF with Puppeteer. I traced its architecture and identified an ownership flaw in the PDF endpoint. The original implementation is externally sourced; my own contribution so far is this code analysis and documentation.”

**One minute:** “The Vite/React UI uses Context and custom hooks for login and report state. Axios sends credentialed requests to an Express 5 server. Login signs a one-day JWT in a cookie; protected routes verify it and check a MongoDB token blacklist. For report creation, Multer buffers a PDF, pdf-parse extracts text, Gemini returns a JSON-shaped report, and Mongoose stores it under the account. A detail page shows technical and behavioral questions, match score, skill gaps and daily tasks. Another endpoint asks Gemini for résumé HTML and Puppeteer prints it. I would fix the PDF endpoint's missing owner filter, validate all input/model output, and make the UI match the PDF-only 3 MB backend limit before presenting it as production-ready.”

**Technical explanation:** Trace `Frontend/src/main.jsx → App.jsx → app.routes.jsx → Home.jsx → useInterview.js → interview.api.js → Backend/src/app.js → interview.routes.js → auth.middleware.js → file.middleware.js → interview.controller.js → ai.service.js → interviewReport.model.js`. Request and response are described in `06_Application_Workflow.md`. Do not say you designed or built the original implementation; describe actual changes you personally make with commit/diff and tests when you do.

## 60 project-specific questions and short answers

### Overview and frontend

1. **What problem does it solve?** It generates job-specific interview preparation from résumé, self description and vacancy text (`ai.service.js:35-53`).
2. **Who uses it?** Job candidates; there is no recruiter interface (`app.routes.jsx:9-26`).
3. **Does it conduct live interviews?** No; it generates suggested questions and answers (`Interview.jsx:117-140`).
4. **What is the frontend entry?** `index.html` loads `main.jsx`, which mounts `App` (`index.html:10-11`, `main.jsx:6-10`).
5. **Why two providers?** Auth state and report state are independent contexts (`App.jsx:9-13`).
6. **Which routes exist?** `/login`, `/register`, `/`, `/interview/:interviewId` (`app.routes.jsx:9-26`).
7. **How is `/` guarded?** `Protected` checks `loading` and `user`; redirects if absent (`Protected.jsx:5-17`).
8. **Is the browser guard sufficient security?** No; server `authUser` protects report routes (`interview.routes.js:15-38`).
9. **How does login persist after refresh?** Cookie travels with get-me request; effect loads user (`useAuth.js:49-63`).
10. **What is `withCredentials` for?** Sends/accepts cookies across localhost ports (`auth.api.js:4-7`).
11. **How does the form upload?** `FormData` with `jobDescription`, `selfDescription`, `resume` (`interview.api.js:12-23`).
12. **What happens without a résumé?** Controller uses `req.file.buffer`, so it fails (`interview.controller.js:13`).
13. **Is DOCX supported?** UI advertises it; backend only invokes PDF parser (`Home.jsx:83-84`, controller line 13).
14. **Why can a login failure seem to redirect?** Page calls `navigate('/')` after hook resolves, even if API failed (`Login.jsx:14-18`).
15. **Where is the report list stored in UI?** `InterviewContext.reports` (`interview.context.jsx:9-13`).
16. **How do report tabs work?** `activeNav` state controls conditional sections (`Interview.jsx:61,94-99,117-156`).
17. **What does `QuestionCard` do?** Toggles visibility of intention/model answer (`Interview.jsx:15-40`).
18. **Why duplicate detail requests?** Both hook and page effects invoke `getReportById` (`useInterview.js:81-87`, `Interview.jsx:65-69`).
19. **How is a PDF downloaded?** Axios receives blob; hook makes object URL and clicks a link (`useInterview.js:62-73`).
20. **Why might loading never finish?** A null report after failed fetch leaves detail page in `loading || !report` state (`Interview.jsx:73-79`).

### Backend, data and AI

21. **What is backend entry?** `Backend/server.js`; it loads dotenv, DB and Express, listens on 3000.
22. **When is MongoDB connected?** `connectToDB` is called before listen but not awaited (`server.js:5-8`).
23. **How are routers mounted?** `/api/auth` and `/api/interview` in `app.js:20-21`.
24. **How are uploads stored?** In RAM with `multer.memoryStorage`, up to 3 MiB (`file.middleware.js:4-9`).
25. **Where is PDF text extracted?** `PDFParse(...).getText()` in `interview.controller.js:13`.
26. **Are original PDF bytes saved?** No; controller stores parsed text in `resume` (`interview.controller.js:22-27`).
27. **Where does AI input come from?** Extracted text, self description and job description (`ai.service.js:38-42`).
28. **Which model is requested?** Literal `gemini-3-flash-preview` (`ai.service.js:45,99`); actual access unverified.
29. **Why use Zod here?** To define desired JSON response structure passed as JSON Schema (`ai.service.js:11-33,49`).
30. **Is returned JSON Zod-validated?** No; only `JSON.parse` is called (`ai.service.js:53,108`).
31. **What does match score mean?** AI-generated number; Mongoose constrains 0–100, but it is not independently calibrated (`interviewReport.model.js:78-82`).
32. **Where are questions stored?** Arrays of embedded subdocuments in the report schema (`interviewReport.model.js:4-35,83-84`).
33. **What is a skill gap's severity?** Enum low/medium/high (`interviewReport.model.js:38-50`).
34. **How are reports tied to users?** `user` ObjectId ref `users`; create sets `req.user.id` (`interviewReport.model.js:87-90`, controller line 23).
35. **How is list ordered?** `sort({createdAt:-1})` (`interview.controller.js:63`).
36. **Why does list omit text/arrays?** `.select` excludes heavy detail fields (`interview.controller.js:63`).
37. **What does owner-scoped lookup look like?** `findOne({_id:interviewId,user:req.user.id})` (`interview.controller.js:44`).
38. **What is missing from PDF lookup?** User predicate; it uses `findById` (`interview.controller.js:78`).
39. **Why is Puppeteer involved?** Renders AI HTML in Chromium as A4 PDF (`ai.service.js:60-76`).
40. **What happens if Gemini returns invalid JSON?** `JSON.parse` rejects; no local recovery (`ai.service.js:53,108`).

### Auth, security, debugging, scenarios

41. **How are passwords stored?** bcrypt hash, not plain text (`auth.controller.js:31-37`).
42. **How long are tokens valid?** `expiresIn:'1d'` at signing (`auth.controller.js:42,88`).
43. **How is token verified?** Cookie, blacklist query, then JWT verification (`auth.middleware.js:8-38`).
44. **How does logout revoke a token?** Stores raw token in Mongo blacklist then clears cookie (`auth.controller.js:108-120`).
45. **What is the cookie policy?** No explicit flags on `res.cookie`; add secure policy and CSRF plan (`auth.controller.js:45,91`).
46. **Can an unauthenticated caller create reports?** No; `authUser` runs before Multer/controller (`interview.routes.js:15`).
47. **Can a logged-in caller access another user's PDF?** With a known report ID, code allows the lookup; ownership is not checked (`interview.controller.js:78`).
48. **How would you fix it?** Replace lookup with `{_id:interviewReportId,user:req.user.id}` and verify with two-account test.
49. **What if a Mongo ID is malformed?** Mongoose may throw CastError; no custom handler (`interview.controller.js:44,78`).
50. **What if MongoDB is offline on startup?** Connection error is logged, server still starts (`database.js:12-14`, `server.js:5-8`).
51. **What if AI is slow?** HTTP request waits synchronously; no queue/timeout configured (`ai.service.js:44-53`).
52. **What if PDF rendering fails?** Browser close is after PDF call, so Chromium may remain open (`ai.service.js:61-76`).
53. **Why is untrusted HTML dangerous?** Server-side browser may execute scripts/fetch resources (`ai.service.js:63,108-110`).
54. **How would you debug CORS?** Compare page origin against `app.js:10`; inspect browser network cookie/CORS headers and Axios base URLs.
55. **How would you debug no report in UI?** Inspect `/api/interview/` response, auth cookie, `useInterview.js:47-60` swallowed errors and `Home.jsx:126` conditional list.
56. **How would you debug a missing upload?** Inspect multipart name `resume` (`interview.api.js:17`, `interview.routes.js:15`) and `req.file` before parser.
57. **What index helps report list?** Compound `{user:1,createdAt:-1}` after measuring query plan (`interview.controller.js:63`).
58. **How would you support self-description only?** Validate at least one profile input; skip PDF parsing if absent; test both paths. This is proposed, not current code.
59. **How would you support DOCX?** Detect file signature/type and use a DOCX text parser, or remove claim; backend currently assumes PDF.
60. **What tests first?** Two-account PDF authorization, valid/invalid upload, auth failure, AI error and frontend navigation after failed request. No tests currently exist.

## Follow-up challenges to practice aloud

- Draw the request chain from button click to Mongo insert without looking at notes.
- Explain why a JWT proves identity but does not by itself prove ownership of a report.
- Change the PDF lookup and write a cross-account regression test in your own branch; be ready to explain the before/after behavior.
- Remove DOCX/5 MB claims or implement true support, then explain why a file extension is not reliable validation.
- Make AI output validation explicit and handle a malformed response without crashing UI.
- Ask the interviewer what they mean by “ATS score”: this app's `matchScore` is an AI estimate, not an externally verified ATS metric.

**Contribution boundary:** The current code and features are externally sourced. This guide documents analysis performed here. Do not present the original architecture or code as your authored work. After independently making a change, name the exact files, issue, implementation and verification you personally completed.
