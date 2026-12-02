# 03 — Folder structure and inspection checklist

Paths below are relative to repository root. `[F]` frontend, `[B]` backend, `[D]` data, `[C]` configuration, `[A]` asset. An arrow names a main consumer. Generated folders are omitted.

```text
.
├── Backend/
│   ├── .gitignore                         [C] ignores .env/node_modules
│   ├── package.json                       [C] dependencies/scripts → npm
│   ├── package-lock.json                  [C] pinned dependency graph → npm ci
│   ├── server.js                          [B] process entry → app, database
│   └── src/
│       ├── app.js                         [B] middleware/route mounts → server
│       ├── config/database.js             [D] Mongo connection → server
│       ├── controllers/
│       │   ├── auth.controller.js         [B] account handlers → auth.routes
│       │   └── interview.controller.js    [B] report/PDF handlers → interview.routes
│       ├── middlewares/
│       │   ├── auth.middleware.js         [B] token/blacklist check → routes
│       │   └── file.middleware.js         [B] upload limits/buffer → interview.routes
│       ├── models/
│       │   ├── blacklist.model.js         [D] logged-out tokens → auth controller/middleware
│       │   ├── interviewReport.model.js   [D] report schema → interview controller
│       │   └── user.model.js              [D] account schema → auth controller
│       ├── routes/
│       │   ├── auth.routes.js              [B] account URL map → app
│       │   └── interview.routes.js         [B] report URL map → app
│       └── services/ai.service.js         [B] Gemini calls/PDF printing → interview controller
└── Frontend/
    ├── .gitignore                         [C] generated/editor exclusions
    ├── package.json                       [C] dependencies/scripts → npm
    ├── package-lock.json                  [C] pinned dependency graph → npm ci
    ├── eslint.config.js                   [C] lint settings → npm run lint
    ├── vite.config.js                     [C] React plugin → Vite
    ├── index.html                         [F] root div/module entry → browser
    ├── README.md                          [C] unchanged Vite starter instructions
    ├── public/vite.svg                    [A] template favicon → index.html
    └── src/
        ├── main.jsx                       [F] React mount → index.html
        ├── App.jsx                        [F] providers/router → main
        ├── app.routes.jsx                 [F] URL-to-page map → App
        ├── style.scss                     [F] global reset/colors → main
        ├── style/button.scss              [F] reusable button CSS → style.scss
        └── features/
            ├── auth/
            │   ├── auth.context.jsx       [F] shared user/loading → App, useAuth
            │   ├── auth.form.scss         [F] auth form CSS → Login
            │   ├── components/Protected.jsx [F] page guard → app.routes
            │   ├── hooks/useAuth.js       [F] auth actions/restore → pages, guard
            │   ├── pages/Login.jsx        [F] login form → router
            │   ├── pages/Register.jsx     [F] registration form → router
            │   └── services/auth.api.js   [F] auth HTTP → useAuth
            └── interview/
                ├── interview.context.jsx  [F] report/list/loading → App, hook
                ├── hooks/useInterview.js  [F] report actions/effects → pages
                ├── pages/Home.jsx         [F] submission/list UI → router
                ├── pages/Interview.jsx    [F] report display/download → router
                ├── services/interview.api.js [F] report HTTP → hook
                └── style/
                    ├── home.scss           [F] home/card/list CSS → Home
                    └── interview.scss      [F] report/layout CSS → Interview
```

The filename `01_Project_Overview\.md` in the request is interpreted as `01_Project_Overview.md`; similarly for `06_Application_Workflow.md`.

## Analysis checklist

- [x] Both runtime entries, package manifests, locks, ignore files, config, HTML and template asset inventoried.
- [x] All two backend controllers, two routes, two middleware, three models, one service, DB config, and app/server examined.
- [x] Both frontend contexts, hooks, services, auth pages, report pages, guard, router, App and mount examined.
- [x] Global, auth, button, home and interview SCSS identified by import and role.
- [x] Every registered HTTP route enumerated; no additional routes or test source files found.
- [x] Backend JS syntax checked with `node --check`; no live service or integration test performed.

The styling files are large selectors/rules rather than application logic; `04_File_By_File_Explanation.md` covers their responsibility and dependencies. No `.env` file was present; a private untracked environment might differ.
