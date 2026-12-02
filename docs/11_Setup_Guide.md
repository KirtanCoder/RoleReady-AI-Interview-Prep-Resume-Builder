# 11 — Windows setup and execution

## Requirements and compatibility

- Node.js and npm. The local analysis host has Node `v22.16.0` and npm `11.7.0`; the app was **not run** on it. Check `node --version`, `npm --version` and package-lock engines. Package manifests declare dependencies but no explicit supported Node version or `.nvmrc`.
- Accessible MongoDB instance, its connection URI, and a Google GenAI API key with access to the model identifier in `Backend/src/services/ai.service.js:45,99`. Model availability, account quotas and API terms were not verified.
- Network for initial `npm ci`, Gemini requests, and Puppeteer's Chromium download. Do not put secrets in the frontend directory.

## Commands (two PowerShell terminals)

```powershell
# Terminal 1: from repository root
cd Backend
npm ci
@'
MONGO_URI=mongodb://127.0.0.1:27017/interview_ai
JWT_SECRET=replace-with-a-long-random-local-secret
GOOGLE_GENAI_API_KEY=put-your-own-api-key-here
'@ | Set-Content .env
npm run dev
```

The sample local URI assumes MongoDB is listening on 27017. Use your own URI if hosted; never commit `.env`. `Backend/.gitignore` already excludes it. `npm run dev` executes `npx nodemon server.js` (`Backend/package.json:6-9`); nodemon is **not** declared as a dependency, so npx may prompt/download it. A simple alternative using already installed Node is `node server.js`. The app listens on `http://localhost:3000` regardless of `PORT` (`server.js:8`). Wait for `Connected to Database` and `Server is running on port 3000`; the latter can appear before DB connection.

```powershell
# Terminal 2: from repository root
cd Frontend
npm ci
npm run dev
```

Open the Vite URL, ordinarily `http://localhost:5173`. The backend CORS and both Axios clients hardcode that origin/port (`Backend/src/app.js:9-12`; both `*.api.js`). If Vite chooses another port, cookie requests will fail CORS. The `vite.config.js` file does not configure a proxy. Register, log in, submit a **valid PDF under 3 MiB** plus job description, open the report, and try the download with your own report. Keep your test résumé free of sensitive information.

## Verification available from repository

```powershell
cd Frontend
npm run lint
npm run build
```

`Backend/package.json:7` defines `npm test` only as a failing placeholder; no automated tests exist. A smoke test should use two separate accounts and ensure account B cannot read account A's report; PDF access currently fails that expectation and must be fixed before any real multi-user deployment. Backend JS syntax was checked with `node --check`; full build/lint/test and live database/API/PDF flows were **not** executed because dependencies are not installed in this snapshot.

## Common failures

| Symptom | Likely cause and action |
|---|---|
| Frontend stays Loading / requests fail | Backend down; inspect browser Network and terminal. `getMe` errors are swallowed in `auth.api.js:54-64` and `useAuth.js:56`. |
| CORS/credentials error | Use frontend on `http://localhost:5173` with backend on 3000, or update both settings when changing origin. |
| Database connection logged as error | Check `MONGO_URI`, MongoDB process/network; server still listens because startup does not await connection. |
| Generate fails with no upload / DOCX | UI claims optional/DOCX; backend requires parseable PDF at `interview.controller.js:13`. |
| File too large | Multer limit is 3 MiB (`file.middleware.js:7`), despite UI 5 MB. |
| AI API error | Check `GOOGLE_GENAI_API_KEY`, model access, quota and network; don't print or share the key. |
| PDF download fails | Puppeteer browser installation/permissions, model response, or resource loading; inspect backend logs. |
| `nodemon` command unavailable | `npx` may need installation; run `node server.js` or install nodemon as a local dev dependency if modifying project later. |

## Deployment status

No Dockerfile, CI workflow, process manager, deployment manifest or hosted URL is documented in this repository. A deployment would need a hosted MongoDB, environment secrets, HTTPS, production origin/API URL configuration, Chromium runtime, error handling and the security fixes in `10_Security_Analysis.md`. These are **recommendations**, not completed deployment steps.
