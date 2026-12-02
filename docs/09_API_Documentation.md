# 09 — API documentation

Base URL in local UI: `http://localhost:3000` (`Frontend/src/features/*/services/*.api.js`). For authenticated calls, send the browser `token` cookie; it is a signed JWT valid for one day unless blacklisted. JSON endpoints return an object; PDF endpoint returns bytes. Response examples below are illustrative shapes, **not observed live outputs**. AI content and IDs vary.

| Method and path | Body / params | Auth | Handler and persistence | Success / known errors |
|---|---|---|---|---|
| `POST /api/auth/register` | JSON `{username,email,password}` | None | `registerUserController`, `users.findOne/create` | 201 `{message,user:{id,username,email}}` plus cookie; 400 missing/duplicate; DB errors unhandled explicitly. |
| `POST /api/auth/login` | JSON `{email,password}` | None | `loginUserController`, `users.findOne` | 200 same user shape plus cookie; 400 invalid credentials. |
| `GET /api/auth/logout` | Cookie optional | None | `logoutUserController`, `blacklistTokens.create` if token | 200 `{message:"User logged out successfully"}`; DB write error may become 500. |
| `GET /api/auth/get-me` | Cookie | Required | `authUser`, `getMeController`, `users.findById` | 200 `{message,user:{id,username,email}}`; 401 missing/invalid/blacklisted token; missing user may throw. |
| `POST /api/interview/` | multipart fields `resume` (PDF file), `jobDescription` (text), `selfDescription` (text) | Required | `authUser`, `upload.single`, `generateInterViewReportController`; Gemini + `InterviewReport.create` | 201 `{message,interviewReport:{...}}`; 401 auth; file size/parser/AI/DB failures lack custom error body. |
| `GET /api/interview/` | None | Required | `getAllInterviewReportsController`, report `find({user}).sort(...).select(...)` | 200 `{message,interviewReports:[{_id,title,matchScore,createdAt,updatedAt,user,...}]}`; exact fields depend on stored document. |
| `GET /api/interview/report/:interviewId` | Mongo ObjectId path param | Required | `getInterviewReportByIdController`, owner-scoped `findOne` | 200 `{message,interviewReport}`; 404 absent/not owned; malformed ID may throw. |
| `POST /api/interview/resume/pdf/:interviewReportId` | Mongo ObjectId path param; no body | Required | `generateResumePdfController`, `findById`, Gemini, Puppeteer | 200 `application/pdf`, attachment filename; 404 missing. **No owner filter.** |

Representative JSON call with placeholders (PowerShell `Invoke-RestMethod` needs a saved cookie session to reuse login cookie):

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$body = @{ email='demo@example.test'; password='your-test-password' } | ConvertTo-Json
Invoke-RestMethod -Uri 'http://localhost:3000/api/auth/login' -Method Post -ContentType 'application/json' -Body $body -WebSession $session
Invoke-RestMethod -Uri 'http://localhost:3000/api/interview/' -WebSession $session
```

Illustrative report JSON shape:

```json
{
  "message": "Interview report generated successfully.",
  "interviewReport": {
    "_id": "<ObjectId>", "user": "<user ObjectId>", "title": "Java Developer", "matchScore": 72,
    "technicalQuestions": [{"question":"...","intention":"...","answer":"..."}],
    "behavioralQuestions": [{"question":"...","intention":"...","answer":"..."}],
    "skillGaps": [{"skill":"...","severity":"medium"}],
    "preparationPlan": [{"day":1,"focus":"...","tasks":["..."]}],
    "resume":"<extracted text>", "selfDescription":"...", "jobDescription":"..."
  }
}
```

Response keys are governed by controllers `Backend/src/controllers/auth.controller.js:48-55,92-99,117-140` and `interview.controller.js:30-33,52-68,90-95`. Failure messages for auth and report-not-found come from those controllers; default Express error format is not a stable documented API contract. No pagination, PUT, PATCH, DELETE, OpenAPI or `/health` endpoint is present. Route comment at `interview.routes.js:34` says GET but actual code at line 38 registers **POST**.
