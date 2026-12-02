# 14 — Project learning roadmap

Read and run small experiments in this order. The point is to understand cause and effect, not memorize files.

| Stage | Priority | Concept → files | Practical exercise / interview checkpoint |
|---|---|---|
| 1. JavaScript fundamentals | Must Know | async/await, promises, objects, imports, HTTP, JSON; `Backend/server.js`, `src/app.js` | Draw what `require('./src/app')` loads. Explain why calling an async DB function without `await` matters. |
| 2. HTTP and React basics | Must Know | components, props, state, effect, context, routes; `Frontend/src/main.jsx`, `App.jsx`, `app.routes.jsx`, `features/auth/pages/Login.jsx` | Trace first visit and failed login. Explain rerender versus server request. |
| 3. Authentication | Must Know | password hashing, cookies, JWT, 401, ownership; `auth.routes.js`, `auth.controller.js`, `auth.middleware.js`, `useAuth.js` | With a test account, inspect request/response and cookie flags; explain logout blacklist. |
| 4. Report request path | Must Know | multipart, Multer, PDF extraction, async controller; `Home.jsx`, `useInterview.js`, `interview.api.js`, `interview.routes.js`, `interview.controller.js` | Draw each function call and data transformation from chosen PDF to saved report. |
| 5. MongoDB/Mongoose | Must Know | documents, schema, ObjectId, ref, query filters; three files under `Backend/src/models/` | Explain list query and why detail is owner-scoped but PDF is not. |
| 6. AI and rendering | Must Know | prompt, JSON Schema, model output uncertainty, HTML/PDF; `ai.service.js` | Give a fake model response and locate fields in Interview page. Describe what happens on invalid JSON. |
| 7. Error handling and verification | Must Know | exceptions, API failures, browser Network, lint/build; `auth.api.js`, `useInterview.js` | Reproduce and fix in your own branch a failed-login redirect or missing-upload crash; record evidence. |
| 8. Styling and build | Good to Know | SCSS, Vite, ESLint; `src/**/*.scss`, Vite/ESLint configs | Change one style in a branch and verify it affects the intended page. |
| 9. Performance and reliability | Good to Know | query indexes, pagination, timeouts, bounded work, browser lifecycle | Measure a report list query and propose an index; reason about concurrent Puppeteer launches. |
| 10. Security and deployment | Advanced | CSRF, HTML sanitization, SSRF, rate limits, secret handling, HTTPS, production CORS | Implement cross-account authorization test and describe a fixed-template PDF design. |

## Recommended first reading path

`Frontend/src/main.jsx → App.jsx → app.routes.jsx → features/interview/pages/Home.jsx → features/interview/hooks/useInterview.js → features/interview/services/interview.api.js → Backend/src/app.js → routes/interview.routes.js → controllers/interview.controller.js → services/ai.service.js → models/interviewReport.model.js`; then repeat for authentication. Use `04_File_By_File_Explanation.md` beside the source.

## Independent work to prove ownership

1. Fix report PDF ownership and add a two-user test. Explain the threat and result.
2. Align frontend upload instructions with PDF-only 3 MiB or truly implement DOCX/self-description-only, with server validation and error messages.
3. Make generation failures visible to users; remove null dereferences and duplicate detail fetch.
4. Replace raw AI HTML with a controlled template and show the fields and escaping approach.
5. Add report deletion/retention only after deciding privacy behavior; this is a **new feature**, absent from original code.

Before an interview, be able to describe all eight endpoints, three schemas, both auth and report flows, the main limitations, and one real code change you personally tested. If you have not run the full system, say so plainly. The original repository was obtained externally; deep understanding is valuable, but it does not turn someone else's implementation into your contribution.
