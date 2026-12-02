# 05 — System architecture

```mermaid
flowchart TD
  Browser["React browser UI"] -->|"Axios JSON / multipart + cookie"| Express["Express routes and controllers"]
  Express --> Mongo["MongoDB via Mongoose"]
  Express --> Gemini["Gemini API"]
  Express --> Parser["PDF text extraction"]
  Express --> Printer["Puppeteer PDF renderer"]
```

`Frontend/src/main.jsx:6-10` mounts `App.jsx:9-13`, which supplies `AuthContext`, `InterviewContext`, and `RouterProvider`. `app.routes.jsx:9-26` protects `/` and `/interview/:interviewId` in the browser. Feature pages call hooks, hooks call Axios services, and services send credentials to `http://localhost:3000` (`auth.api.js:4-7`, `interview.api.js:3-6`). **Client protection is convenience; server middleware is the actual authorization gate.**

```mermaid
flowchart TD
  Pages["Login / Register / Home / Interview"] --> Hooks["useAuth / useInterview"]
  Hooks --> API["Axios service modules"]
  API --> Routes["auth.routes / interview.routes"]
  Routes --> Guards["authUser / upload.single"]
  Guards --> Controllers["auth / interview controllers"]
  Controllers --> Models["Mongoose models"]
  Controllers --> AI["AI service"]
```

The backend starts in `Backend/server.js:1-9`: dotenv loads variables, the DB connection starts, and Express listens on port 3000. `src/app.js:7-21` parses JSON/cookies, configures credentialed CORS for one local origin and mounts routers. `authUser` verifies a cookie JWT and blacklist (`auth.middleware.js:6-38`). Multer buffers uploads before report creation (`interview.routes.js:15`). Controllers coordinate Mongoose models and the AI service. This is a pragmatic route → middleware → controller → model/service layering, **not** a formal clean architecture or microservice system.

```mermaid
sequenceDiagram
  participant U as Browser
  participant E as Express
  participant M as MongoDB
  participant G as Gemini
  U->>E: POST /api/interview/ (cookie, form data)
  E->>M: Check token blacklist
  E->>E: Parse PDF buffer into text
  E->>G: Generate structured report
  G-->>E: JSON text
  E->>M: Save report with user ID
  E-->>U: 201 + report JSON
```

Database relationships are described in `08_Database_Documentation.md`. No queues, cache, load balancer, CDN or background workers are defined. The Gemini call and Chromium rendering run in the HTTP request path, so slow external calls directly affect response time (`ai.service.js:44-53,60-76,98-112`).
