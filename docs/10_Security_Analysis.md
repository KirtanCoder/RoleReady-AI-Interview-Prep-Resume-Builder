# 10 — Authentication and security analysis

## Existing controls

Registration hashes passwords with bcrypt cost 10 (`auth.controller.js:31-37`), login compares the hash (`77`), and both sign JWTs with `JWT_SECRET`, one-day expiry (`39-43,85-89`). Tokens are put into a `token` cookie (`45,91`); `authUser` checks cookie presence, blacklist and signature, then sets `req.user` (`auth.middleware.js:6-38`). Logout blacklists the token and clears the cookie (`auth.controller.js:108-120`). The detail and list queries filter by current user's ID (`interview.controller.js:44,63`). CORS allows credentials only from the hardcoded local frontend origin (`app.js:9-12`).

## Findings, ordered by impact

| Priority | Evidence | Risk and concrete correction |
|---|---|---|
| Critical | `interview.controller.js:78` uses `findById(interviewReportId)` for PDF, while authenticated detail uses owner filter at line 44 | Any logged-in user who learns another report ID can cause PDF generation from their résumé and job details. Query `{_id:interviewReportId,user:req.user.id}` and test with two accounts before use. |
| High | AI returns HTML at `ai.service.js:108-110`; `page.setContent(htmlContent,{waitUntil:'networkidle0'})` at line 63 | Untrusted model-produced HTML may run scripts or fetch external URLs in server-side Chromium, potentially exposing server/network data. Sanitize content; preferably render escaped structured fields through a fixed server template, restrict network requests, disable JS if feasible, run isolated browser with resource/time limits. |
| High | `auth.controller.js:45,91` uses `res.cookie('token',token)` defaults | No explicit `httpOnly`, `secure`, or `sameSite` policy. Set flags for target environment and add CSRF protection for cookie-authenticated state changes. Changing to HTTPS and same-site deployment needs coordinated frontend/CORS settings. |
| High | No input size/schema checks on JSON account fields or report text; `file.middleware.js:4-9` only size-limits upload | Excessive/invalid input, expensive AI calls, abuse. Validate fields with bounded schemas, PDF signature/type, size, and rate-limit generation/auth. |
| Medium | `ai.service.js:38-42,85-96` directly places user content in prompts; LLM response is `JSON.parse`d without Zod `.parse()` (`53,108`) | Prompt injection and hallucinated résumé claims; schema violations can break UI or save malformed output. Validate returned data and have user review generated content before use. |
| Medium | `blacklist.model.js:4-13` has no TTL/index and stores raw JWTs | Unbounded sensitive token store and slow blacklist lookups. Store token digest/JTI, index it and expire at token expiry. |
| Medium | `auth.controller.js:21-37` checks duplicate before create; no centralized error handler; `getMeController:129-139` assumes user exists | Race may produce duplicate-key error; stale token can cause null dereference. Normalize errors and respond appropriately. |
| Medium | `interview.controller.js:22-33,52-55` stores and returns résumé text; `ai.service.js` sends it externally | Sensitive candidate data persists and goes to third-party AI provider. Document retention/consent and restrict logs/access; delete controls are absent. |
| Medium | `app.js:7-12`, `server.js:8` use fixed local CORS origin/port and no proxy/TLS configuration | Not deployable securely as-is. Use environment-based origins and HTTPS ingress; do not put keys in frontend. |

No secrets were present in the inspected source; `Backend/.gitignore` excludes `.env`. Verify secret handling in your actual deployment separately. No session rotation, password reset, email verification, account lockout, audit log, fine-grained roles or server rate limiting appears. The browser's `Protected` component is **not** a security boundary (`Protected.jsx:5-18`); Express middleware is.
