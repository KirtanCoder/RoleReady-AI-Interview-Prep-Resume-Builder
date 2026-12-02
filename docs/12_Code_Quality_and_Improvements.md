# 12 — Code quality and improvements

Items below are observations from source, not claims that they were reproduced in a running app. Fix higher priority issues first; the source has not been modified.

| Priority | Source evidence | Problem → practical change / benefit |
|---|---|---|
| P0 | `interview.controller.js:78` | PDF report lookup lacks owner check → filter by `{_id,user}`; prevents cross-account data access. |
| P0 | `ai.service.js:63,108-110` | AI HTML rendered in privileged headless browser → use fixed template with escaped values and isolate/network-restrict renderer; reduces server-side injection risk. |
| P1 | `Home.jsx:83-108`, `interview.controller.js:13`, `file.middleware.js:7` | Form promises DOCX/optional upload/5 MB; code requires PDF/3 MB → align UI and backend or implement alternate parsing; avoids failed submissions. |
| P1 | `auth.api.js:18-22,36-38,49-51,62-64`; `useInterview.js:24-30,39-45,53-60` | Swallowed errors and null dereference after catch → propagate typed errors, show status, navigate only on success; usable recovery. |
| P1 | `server.js:5-8`, `database.js:12-14` | Starts listening before confirmed DB and suppresses connection failure → await connection then listen, exit on failure; reliable startup. |
| P1 | `auth.controller.js:45,91`; `app.js:7-12` | Default cookie flags and no CSRF design → set secure/httpOnly/sameSite, CSRF strategy and production CORS; safer auth. |
| P1 | `ai.service.js:53,108` | `JSON.parse` without Zod validation → `.parse()` response, surface clean failure; guards persisted fields/UI. |
| P2 | `useAuth.js:49-63`, `useInterview.js:81-87`, `Interview.jsx:65-69` | Effects execute from multiple hook calls; detail fetch is explicitly duplicated → move initialization into provider/route loader or one page effect; fewer network calls and races. |
| P2 | `interview.controller.js:63`; `blacklist.model.js:4-13` | List lacks pagination/index; blacklist lacks TTL/index → page results, measure/add `{user,createdAt}` and token digest expiry indexes; better scaling. |
| P2 | `ai.service.js:61-74` | New Chromium process for each download; no `finally` if `setContent`/PDF fails → reuse bounded worker or close in finally; reduce memory leaks/load. |
| P2 | `useInterview.js:67-73` | Object URL and appended anchor not cleaned up → revoke URL/remove node after click; avoid browser memory leaks. |
| P2 | `Home.jsx:56-57,82-84,141-146`; `Frontend/index.html:5-7` | Static counter, misleading drag/drop, placeholder links and title/icon → implement or remove claims; correct UI expectations. |
| P2 | `Backend/package.json:5-8`, `Frontend/README.md:1-16` | Backend `main` points to absent `index.js`; test script is placeholder; readme is Vite template → fix metadata and add project-specific readme/tests; maintainability. |
| P2 | `Interview.jsx:172` | Always says “Strong match” even on low score → conditional copy; avoid misleading output. |

Other design gaps: no deletion/retention for sensitive reports, no rate limiting or cost controls around Gemini, no request cancellation/timeouts, no central API client (the two Axios instances duplicate base URL), no shared validation contracts, no explicit API error shape, and no observed automated tests. Start tests with route-level ownership/validation and service error handling, then a browser smoke test for the upload and report journey. A test should assert independent behavior (e.g. second user denied PDF), not copy the implementation. Model-generated text can be inaccurate; provide an edit/review step before presenting it as a factual résumé.
