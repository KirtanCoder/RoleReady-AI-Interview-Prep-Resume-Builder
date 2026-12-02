# RoleReady — AI Interview Prep & Resume Builder

A web app that turns a job description and a candidate's PDF résumé into an interview preparation report. The report includes a match score, technical and behavioral questions, skill gaps, and a day-by-day study plan. The app can also generate a tailored résumé PDF from a saved report.

> **Project status:** This repository contains an externally sourced implementation that is being studied and documented. The application works locally with MongoDB and a Gemini API key, but it has known limitations and should not be deployed as a public multi-user service without the fixes listed below. The match score is AI-generated; it is not an independently verified ATS score.

## Features

- Register and log in with a hashed password and a JWT cookie.
- Upload a PDF résumé and enter a target job description to generate a report with Gemini.
- View saved reports, questions with suggested answers, skill gaps, and a preparation plan.
- Download an AI-generated, job-tailored résumé as a PDF.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, React Router, Axios, Vite, Sass |
| Backend | Node.js, Express, Multer, pdf-parse |
| Data and authentication | MongoDB, Mongoose, bcryptjs, JWT, cookies |
| AI and PDF output | Google GenAI SDK, Zod, Puppeteer |

## How it works

```mermaid
flowchart LR
  UI["React UI"] --> API["Express API"]
  API --> DB["MongoDB"]
  API --> AI["Gemini"]
  API --> PDF["PDF parser / Puppeteer"]
```

The browser sends a PDF and job description to Express. The backend extracts résumé text, requests a structured report from Gemini, and stores it in MongoDB under the signed-in user. For the download, Gemini produces HTML from the saved inputs and Puppeteer renders that HTML to PDF. See [the workflow guide](docs/06_Application_Workflow.md) for the exact files and functions.

## Local setup on Windows

**Requirements:** Node.js and npm, a MongoDB connection URI, and a Google Gemini API key. The project was inspected with Node.js 22.16.0 and npm 11.7.0; there is no declared minimum Node version. You also need network access to install dependencies and call Gemini.

1. Clone the repository and open its root folder in VS Code.
2. In `Backend`, copy `.env.example` to `.env` and replace the placeholders:

   ```env
   MONGO_URI=your_mongodb_connection_uri
   JWT_SECRET=your_long_random_secret
   GOOGLE_GENAI_API_KEY=your_gemini_api_key
   ```

   `Backend/.env` is ignored by Git. Never commit or share real keys. The variable name `GOOGLE_GENAI_API_KEY` is required by this code.

3. Start the backend in one PowerShell terminal:

   ```powershell
   cd Backend
   npm ci
   node server.js
   ```

4. Start the frontend in a second PowerShell terminal from the repository root:

   ```powershell
   cd Frontend
   npm ci
   npm run dev
   ```

5. Open `http://localhost:5173`. The API listens on `http://localhost:3000`. The frontend API URLs and backend CORS origin currently use these fixed local addresses.

VS Code tasks for starting each process and launch configurations for debugging are in [.vscode/](.vscode/). The backend's `npm run dev` uses `npx nodemon`, but nodemon is not declared in its package dependencies; `node server.js` is the direct start command.

### Test the main flow

Register, sign in, paste a job description, upload a **valid PDF smaller than 3 MiB**, and generate a report. Open it from the recent reports list and try the PDF download. Test with a résumé that does not contain sensitive personal information.

## API routes

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Sign in |
| GET | `/api/auth/logout` | Clear and blacklist the current token |
| GET | `/api/auth/get-me` | Get the signed-in user |
| POST | `/api/interview/` | Generate and save a report from multipart form data |
| GET | `/api/interview/` | List the user's reports |
| GET | `/api/interview/report/:interviewId` | Get one owned report |
| POST | `/api/interview/resume/pdf/:interviewReportId` | Generate a résumé PDF |

The report creation form fields are `resume` (PDF file), `jobDescription`, and `selfDescription`. The four interview routes and `get-me` require the `token` cookie. See [API documentation](docs/09_API_Documentation.md) for payloads and responses.

## Repository layout

```text
Backend/          Express API, models, controllers, AI service
Frontend/         React application
docs/             Architecture, setup, security, and learning guides
.vscode/          Local run and debug configurations
```

Start with [the project overview](docs/01_Project_Overview.md), [folder structure](docs/03_Folder_Structure.md), and [file-by-file explanation](docs/04_File_By_File_Explanation.md). The `docs/` directory contains 14 guides, including interview questions and a learning roadmap.

## Known limitations and security issues

- **Important:** The résumé PDF endpoint looks up a report by ID without checking that it belongs to the current user. Fix the owner filter in `Backend/src/controllers/interview.controller.js` before using this as a multi-user service.
- The UI advertises DOCX, self-description-only generation, and a 5 MB upload limit. The backend currently expects a PDF file and enforces **3 MiB**.
- The generated HTML is rendered by server-side Chromium without a fixed, sanitized template. Review the security analysis before deployment.
- API and AI errors are not consistently surfaced in the UI. There are no automated tests in this repository; the backend `npm test` script is a placeholder.
- Generated résumé content and the match score can be inaccurate. Review them before use.

See [security analysis](docs/10_Security_Analysis.md) and [improvement priorities](docs/12_Code_Quality_and_Improvements.md) for details.

## Contribution note

The base source code was obtained externally. The repository documentation and VS Code setup were added during codebase analysis. Any future feature or bug-fix contribution should be described separately and backed by the corresponding code change and test.
