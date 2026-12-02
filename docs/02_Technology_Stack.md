# 02 — Technology stack

Versions below are declared ranges in package files, **not** confirmed installed versions. Check lock files for exact resolved versions after `npm ci`. Alternatives are design options, not dependencies already present.

| Technology | Meaning and actual role/where | Possible alternative |
|---|---|---|
| Node.js / npm | JavaScript runtime and package manager; backend `server.js`, both `package.json` files | Bun / pnpm |
| CommonJS | `require` and `module.exports` in `Backend/`; loads server modules | ES modules |
| Express 5 `^5.2.1` | HTTP server, JSON parsing, routes in `src/app.js` and `src/routes/` | Fastify |
| MongoDB | External document database reached via `MONGO_URI`; data model in `src/models/` | PostgreSQL |
| Mongoose 9 `^9.2.1` | Object schemas, model validation and queries in `config/database.js`, controllers and models | MongoDB driver |
| bcryptjs `^3.0.3` | Hashes and compares passwords in `auth.controller.js:31,77` | argon2 |
| jsonwebtoken `^9.0.3` | Signs/verifies one-day tokens in auth controller/middleware | Server-side sessions |
| cookie-parser `^1.4.7` | Puts cookies on `req.cookies` in `app.js:8` | Explicit cookie parsing |
| cors `^2.8.6` | Allows credentialed requests from `http://localhost:5173` in `app.js:9-12` | Same-origin reverse proxy |
| dotenv `^17.3.1` | Reads backend `.env` at startup (`server.js:1`) | Process-level environment injection |
| multer `^2.0.2` | Multipart upload, memory buffer and 3 MiB limit (`file.middleware.js`) | Busboy |
| pdf-parse `^2.4.5` | Extracts text from uploaded PDF (`interview.controller.js:13`) | pdfjs-dist |
| `@google/genai` `^1.42.0` | Calls `gemini-3-flash-preview` for report and résumé HTML (`ai.service.js:6-8,44-50,98-105`) | Another provider's model API |
| Zod `^3.25.76` + zod-to-json-schema `^3.25.1` | Defines output shapes and converts to AI API response schema (`ai.service.js:11-33,49,81-83,103`); no explicit `.parse()` on returned text | JSON Schema + runtime validator |
| Puppeteer `^24.37.5` | Runs Chromium to render AI-generated HTML into PDF (`ai.service.js:60-76`) | Playwright / server PDF renderer |
| React `^19.2.0`, react-dom `^19.2.0` | UI components and rendering (`Frontend/src/main.jsx`, pages) | Vue |
| React Router `^7.13.0` | Client routes, navigation, params (`app.routes.jsx`, pages) | TanStack Router |
| Axios `^1.13.5` | Credentialed HTTP requests (`features/*/services/*.api.js`) | fetch |
| Vite `^7.3.1`, React plugin `^5.1.1` | Dev server, bundler, React transforms (`vite.config.js`) | webpack |
| Sass `^1.97.3` | SCSS compilation for global, auth and interview styles (`src/**/*.scss`) | Plain CSS |
| ESLint 9 + React Hooks / Refresh plugins | Static frontend lint rules (`eslint.config.js`) | Biome |

Also present: `@eslint/js`, `@types/react`, `@types/react-dom`, `globals` dev dependencies; native browser `FormData`, Blob and object URLs in interview API/hook. `package-lock.json` files lock dependency trees; `Frontend/public/vite.svg` is a leftover Vite icon. No TypeScript, Redux, Redis, Docker, ORM other than Mongoose, or payment API appears in the inspected code.

**Why these layers?** React manages interactive screens; Axios exchanges JSON and multipart data with Express; Express coordinates authentication, PDF parsing and AI calls; Mongoose persists results; Puppeteer prints the generated HTML. See `05_System_Architecture.md` for precise boundaries.
