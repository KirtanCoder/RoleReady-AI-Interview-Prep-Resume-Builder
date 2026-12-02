# 08 — Database documentation

MongoDB is accessed through Mongoose. `Backend/src/config/database.js:5-15` connects using `MONGO_URI`. Exact server version, actual data, realized indexes and collection names on a live database were **not verified**. Model names and default Mongoose collection naming are described below; inspect the running database to confirm physical names.

```mermaid
erDiagram
  USER ||--o{ INTERVIEW_REPORT : owns
  USER { ObjectId _id PK string username UK string email UK string password }
  INTERVIEW_REPORT { ObjectId _id PK ObjectId user FK string title string jobDescription string resume string selfDescription number matchScore date createdAt }
  BLACKLIST_TOKEN { ObjectId _id PK string token date createdAt }
```

| Model definition | Fields / rules | Operations |
|---|---|---|
| `models/user.model.js:4-23`, model `users` | `_id` auto ObjectId; username and email String required, unique index requested; password String required (bcrypt hash). No timestamps or normalization. | `findOne` duplicate/login, `create` register, `findById` get-me (`auth.controller.js:21,33,69,129`). |
| `models/interviewReport.model.js:4-100`, model `InterviewReport` | `_id`, `user` ObjectId ref `users` (not required), `title` and `jobDescription` required, `resume`, `selfDescription` optional Strings, `matchScore` Number 0..100, arrays of technical/behavioral `{question,intention,answer}` required Strings, gaps `{skill,severity}` with severity `low/medium/high`, plan `{day:Number,focus:String,tasks:[String]}`, `createdAt`/`updatedAt`. Question/gap subdocuments disable `_id`; plan subdocuments keep it. | `create` generation, `findOne` detail, `find` list, `findById` PDF (`interview.controller.js:22,44,63,78`). |
| `models/blacklist.model.js:4-13`, model `blacklistTokens` | `_id`, `token` required String, timestamps. No unique/TTL index. | `create` logout (`auth.controller.js:112`), `findOne` on each protected request (`auth.middleware.js:16`). |

**Relationship:** a report stores the account `_id` in `user`. There is no SQL foreign key enforcement or cascading deletion; `ref` is a Mongoose reference. No explicit `.populate()` occurs. Blacklist records contain tokens but no account relation. Collection names may be pluralized by Mongoose from model names; use `mongoose.model(...).collection.name` at runtime to verify.

**Indexes:** user schema asks for unique indexes on username and email; creation depends on MongoDB/index initialization. Every collection has default `_id` index. No explicit compound index for `{user,createdAt}` although the list queries `find({user}).sort({createdAt:-1})` (`interview.controller.js:63`). No token index or expiry configured. For production, add measured indexes and TTL for blacklist entries after confirming expiry semantics.

**Example query:** listing a user's reports is like fetching only folders labeled with their account ID, newest first. The PDF path accidentally drops the account label: `findById(interviewReportId)` (`interview.controller.js:78`), so it can read another user's content.
