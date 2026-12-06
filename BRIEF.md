# ugc-radar — a YouTube trending tracker on AWS

**Project brief · 8 weeks · ~8–10 hours/week · cost: $0 if you follow the setup section**

## 1. Why this project

The team you may join builds systems that recognize media content. One piece of that is discovering popular user-generated content (UGC) on YouTube and keeping a catalog of it in a database behind an API. This project is a small, independent version of that pipeline, built entirely in your own accounts. When you finish, the real codebase will look familiar: same language, same AWS services, same database tooling, same folder layout.

You will learn, hands-on: serverless on AWS (Lambda, API Gateway, SAM, IAM, CloudWatch), PostgreSQL (schema design, migrations, upserts, indexes, time-series queries), API design (FastAPI, auth, pagination, OpenAPI docs), CI with GitHub Actions, cost control, and how to build with an AI coding agent in Cursor without losing understanding of your own system.

## 2. How to work on it: understand first, generate second

Read this section twice. It is the point of the project.

The person who gave you this brief uses AI to generate most of their code. That works because they already know what every service does, what it costs, how it fails, and what the output should look like — so they can judge what the AI produces. You are not there yet. For you, the understanding is the deliverable and the code is the by-product. An engineer who understands the pieces of a stack can design and build anything with those pieces; an engineer who can only prompt for a finished result is stuck the moment it breaks or the requirements change.

Concretely:

1. **Learn each service before you use it.** Before any AWS service or library enters the project, read its "What is …" page and write three sentences in your own words in `STACK_MAP.md` (template in Appendix A): what problem it solves, what it costs here, and what you would use instead if it did not exist. Twelve rows, filled in over eight weeks. You present this table at the demo.
2. **Do it by hand before you automate it.** In week 1 you build the first Lambda, API and database in the AWS console, clicking, so you see every resource that gets created (the IAM role, the log group, the API stage, the security group). Then you delete it all and recreate it with SAM. Write down what SAM created for you that you previously had to click.
3. **Type the first version of the core pieces yourself.** The data model (`models.py`), the poller loop (`ingest.py`), the trending SQL, the API-key check (`auth.py`), and every resource in `template.yaml`. You may copy syntax from documentation, but you type it and you know what each line does. Then ask the AI to review it.
4. **AI is for:** explaining documentation and error messages, reviewing code you wrote, proposing options with trade-offs, scaffolding tests and fixtures, boilerplate (CI YAML, `pyproject`), README polish. Prefer prompts like "explain what this template creates", "what are my options for X and the trade-offs", "review this for bugs" over "write me X".
5. **The stop rule.** When the agent introduces a service, library, flag, or SQL construct you cannot explain, stop. Read the documentation. Add it to `STACK_MAP.md` or `LEARNING.md`. Then continue. Never merge something you cannot explain.
6. **The one-sentence test.** Before accepting any change, say in one sentence what it does and why it is needed. If you cannot, you are not done with it.
7. **Break it on purpose.** Every milestone has a "break it" exercise (section 10). Breaking a system and fixing it is the fastest way to understand it.
8. **Keep `LEARNING.md`.** One entry per week: the concept you learned, what confused you, and how you verified you understood it.

At the demo you will be asked questions like these — prepare for them from week 1:

- Walk me through everything that happens between `curl` and the JSON response: every hop and every AWS resource touched.
- The poller did not run at 03:00. Where do you look, in what order?
- What does this cost per month, and what is the first thing that gets expensive at 100× the data?
- Why Postgres and not DynamoDB here? Why Lambda and not a small EC2 server? Why EventBridge Scheduler and not cron?
- Pick any file in the repo: explain it line by line.
- What is the security shortcut in this design and what is the proper fix?

## 3. Task 0: get this brief into your repo

This document is Markdown (`.md`): plain text with light formatting that GitHub renders into headings, tables and code blocks. Every `README.md` and `AGENTS.md` you write will be Markdown.

1. Create a GitHub account if you do not have one, and a repository named `ugc-radar`.
2. Commit this file as `docs/BRIEF.md` and open it on GitHub. That is how you should read it from now on.
3. Learn the ten constructs you will use: headings, bold, lists, numbered lists, links, inline code, code fences, tables, block quotes, images. GitHub's "Basic writing and formatting syntax" page covers all of them in fifteen minutes.

## 4. What you will build

```text
                        every hour (EventBridge Scheduler)
                                     |
                                     v
    YouTube Data API v3 <---- poller Lambda (Python) ----> PostgreSQL (RDS db.t4g.micro)
    videos.list etc.            upserts channels/videos,               ^
    (1 quota unit/call)         appends stats snapshots                | SQLModel + psycopg2
                                                                       |
    you / curl / browser --HTTPS--> API Gateway (HTTP API) --> api Lambda (FastAPI + Mangum)
                                                               X-API-Key auth, JSON, /docs
```

One repo and one `template.yaml` (AWS SAM) define both Lambdas, the schedule, the API, IAM permissions and alarms. Deployed with `sam deploy`.

**Poller (hourly).** For each region in `[US, PR]` and category in `[all, 10 Music, 20 Gaming, 24 Entertainment]`, call `videos.list?chart=mostPopular&maxResults=50` (1 quota unit each, so 8 units per run). Upsert channels and videos, append one `video_stats` row per video, record the chart rank. Also refresh stats for videos first seen in the last 7 days (`videos.list?id=` takes 50 ids per unit) and check "watched" channels for new uploads. Record every run in `poll_runs`. Total quota use stays under ~500 of your 10,000 daily units. Never use `search.list` — it is capped at 100 calls per day.

**API (read-mostly).** Catalog, per-video stats history, a trending endpoint based on view velocity, channel watch management, and a changes feed.

## 5. Stack (use exactly these — they match the real codebase)

- Python 3.12, FastAPI, Mangum (Lambda adapter), pydantic v2
- SQLModel (SQLAlchemy 2) + `psycopg2-binary`; Alembic for migrations
- PostgreSQL 16 on RDS `db.t4g.micro` (fallback: Neon free tier — same code, different connection string)
- AWS SAM CLI, AWS CLI, Secrets Manager (DB password and YouTube key), EventBridge Scheduler, CloudWatch Logs + one alarm to an SNS email subscription
- Docker Desktop (local Postgres for development and tests), pytest, GitHub Actions
- Cursor IDE (the Free plan is enough to start)

## 6. Setup and cost (week 1)

| Item | How | Cost |
|---|---|---|
| AWS account | Create a new account at aws.amazon.com/free using the standard ("advanced") sign-up. New customers get the Free plan: $100 in credits immediately, up to $100 more for completing the "Explore AWS" activities, no card required for most people, and it cannot charge you — it pauses at the limit. The account closes automatically 6 months after creation, so export your data (`pg_dump`) before then. If you have had an AWS account before you are not eligible: use Neon for the database and AWS always-free tiers for the rest. | $0 cash. RDS micro + 20 GB + 2 secrets ≈ $15/month of credits. |
| CLI access | Set up IAM Identity Center and `aws configure sso` (preferred). If that stalls you for more than an hour, use an IAM user with access keys and come back to SSO later. Never use the root user for daily work. | $0 |
| Budget alerts | Day 1: AWS Budgets, email alerts at $10 and $25. | $0 |
| Database | RDS PostgreSQL 16, `db.t4g.micro`, Single-AZ, 20 GB gp3, publicly accessible (the Lambdas run outside a VPC in this design), SSL required (`sslmode=require`), strong password stored in Secrets Manager. Security group: port 5432 from your IP for migrations, plus `0.0.0.0/0` for Lambda — this is a deliberate shortcut; write down the production fix (VPC + RDS Proxy) in `STACK_MAP.md`. Fallback: neon.com Free plan (1 GB, scales to zero, no network setup). | credits / $0 |
| YouTube Data API | Google Cloud console → new project → enable "YouTube Data API v3" → create an API key. No billing account needed. 10,000 units/day. | $0 |
| Cursor | Free plan. If you hit the limits, Plus is $8/month. (The student free year ended in June 2026.) | $0–8/mo |
| GitHub, Docker Desktop, Python, SAM CLI | Free for personal use. | $0 |

## 7. Repository layout

```text
ugc-radar/
  AGENTS.md                  rules your Cursor agent reads on every request: stack, conventions,
                             never-commit list, how to run tests and deploy
  README.md                  architecture diagram, setup in <10 commands, API table, real cost
  STACK_MAP.md               Appendix A, filled in by you
  LEARNING.md                weekly entries
  template.yaml              SAM: HttpApi, ApiFunction, PollerFunction, ScheduleV2, alarm, IAM policies
  samconfig.toml
  requirements.txt           (do not include boto3 — the Lambda runtime provides it)
  docker-compose.yml         postgres:16 on 5432 (dev) and 5433 (tests)
  alembic.ini, alembic/versions/
  app/
    main.py                  FastAPI app; `handler = Mangum(app)`
    config.py                reads env vars that hold the NAMES of secrets; fetches values at cold start
    db.py                    engine created once at module level, pool_pre_ping=True
    auth.py                  X-API-Key dependency (sha256 of key -> api_keys table)
    models.py                SQLModel tables + Python StrEnums for status columns
    dtos.py                  request/response models
    routes/                  health.py videos.py trending.py channels.py changes.py
    services/trending.py     pure functions (velocity math) -> easy unit tests
  poller/
    handler.py               Lambda entry; also runnable locally: `python -m poller.handler`
    youtube.py               thin client: videos.list, channels.list, playlistItems.list; counts quota
    ingest.py                upserts (INSERT ... ON CONFLICT DO UPDATE)
  tests/unit/ tests/integration/
  .github/workflows/ci.yml
```

## 8. Data model

Conventions: timestamps in UTC; status columns are `VARCHAR(30)` holding Python StrEnum values (no Postgres enum types); counters are `BIGINT`; every table has `created_at` and `updated_at`; a unique constraint under every upsert; an index for every query you ship.

| Table | Key columns | Purpose |
|---|---|---|
| `channels` | `youtube_channel_id` (unique), `title`, `handle`, `country`, `subscriber_count`, `is_watched`, `last_polled_at` | Creators seen on charts or added for watching |
| `videos` | `video_key` (unique, `youtube:<id>`), `youtube_video_id`, `channel_id` FK, `title`, `category_id`, `duration_seconds`, `published_at`, `default_audio_language`, `thumbnail_url`, `status` (`active` / `unavailable`), `first_seen_at`, `last_seen_at` | One row per video |
| `video_stats` | `video_id` FK, `captured_at`, `view_count`, `like_count`, `comment_count`; index `(video_id, captured_at)` | Time series; makes velocity possible |
| `chart_snapshots` | `poll_run_id` FK, `region_code`, `category_id`, `video_id`, `rank` | Who was on which chart, when |
| `poll_runs` | `started_at`, `finished_at`, `status`, `quota_units_used`, `videos_upserted`, `error` | Observability and debugging |
| `watch_candidates` (week 6) | `channel_id` FK, `youtube_video_id`, `published_at`, `last_view_count`, `recheck_at`, `state` (`watching` / `admitted` / `expired`); unique `(channel_id, youtube_video_id)` | New uploads from watched channels, promoted to videos when they pass an admission rule (e.g. ≥ 50k views within 72 h) |
| `api_keys` | `key_hash`, `label`, `is_active`, `last_used_at` | API auth |

## 9. API

All under `/v1`, JSON, `X-API-Key` header required except `/health` and `/docs`.

| Endpoint | Returns |
|---|---|
| `GET /health` | `{status, db, last_poll_at}` |
| `GET /v1/videos?region=US&category=20&limit=50&after_id=` | Latest chart, keyset-paginated |
| `GET /v1/videos/{video_key}` | Metadata + latest stats + chart history |
| `GET /v1/videos/{video_key}/stats?since=` | Stats time series |
| `GET /v1/trending?region=PR&window_hours=24&limit=20` | Videos ranked by velocity = (latest views − views at window start) / hours, computed in SQL; needs ≥ 2 snapshots |
| `GET /v1/changes?since=<iso8601>&limit=` | Videos updated after since — how a consumer stays in sync |
| `GET /v1/channels` · `POST /v1/channels {handle}` · `DELETE /v1/channels/{id}` | Watch list; POST resolves the handle with `channels.list?forHandle=` |
| `GET /v1/stats` | Row counts, last poll, quota used today |

## 10. Milestones

| # | Week | Milestone | Done when |
|---|---|---|---|
| 0 | 1 | Accounts + by hand | AWS account, budget alerts, YouTube key, repo with this brief, `AGENTS.md`, `.gitignore`. In the console, by clicking: a Lambda that returns `{"status":"ok"}` behind an HTTP API, and an RDS instance you can connect to with `psql`. A 20-line Python script prints the 50 most-popular videos for `regionCode=PR` (confirm PR is in `i18nRegions.list`; if not, use MX or DO). First `STACK_MAP.md` rows: Lambda, API Gateway, IAM, CloudWatch Logs, RDS. |
| 1 | 2 | SAM + schema | Delete the hand-made resources; recreate the hello-world API with `template.yaml` and `sam deploy`. Local Postgres via `docker-compose`; SQLModel models; Alembic migration 001; `alembic upgrade head` works locally and against RDS; ERD in README. |
| 2 | 3 | Poller | Hourly schedule live; `poll_runs` shows ≥ 24 consecutive successes; running it twice does not duplicate rows; a forced failure emails you through the CloudWatch alarm. |
| 3 | 4–5 | Read API | `/v1/videos`, `/v1/videos/{key}`, `/v1/videos/{key}/stats`, `/v1/trending`, `/v1/stats` live behind `X-API-Key`; `/docs` renders; pagination works; p95 latency under 1 s. |
| 4 | 6 | Channel watch + changes | `POST /v1/channels` with a handle; the poller finds new uploads → `watch_candidates`; admission promotes them to videos; `/v1/changes` returns them. |
| 5 | 7 | Quality + CI | ≥ 10 unit tests (YouTube JSON parsing from recorded fixtures, ISO-8601 duration parsing, velocity math) + ≥ 3 integration tests against docker Postgres (upsert idempotency, trending query); GitHub Actions runs them on every PR. |
| 6 | 8 | Ship | README complete; `STACK_MAP.md` complete; one-page findings (PR vs US: categories, Spanish-language share via `defaultAudioLanguage`, how long videos stay on charts); actual spend from Cost Explorer; 15-minute demo where you can explain any file. |

### Break it on purpose

Write what happened in `LEARNING.md` for each exercise:

- **M0:** remove the Lambda role's permission to write logs. What happens to the function? Put it back.
- **M1:** run the migration twice. Then add a column in a new migration and roll it back with `alembic downgrade -1`.
- **M2:** give the poller a wrong YouTube key. Does the alarm fire? Does `poll_runs` record the failure with a useful error?
- **M3:** call the API without `X-API-Key`, then with a malformed `after_id`. Which status codes come back and why those?
- **M4:** watch a channel that uploads several times a day. Does admission behave the way you intended? Adjust the rule and explain the trade-off.
- **M5:** break a test on purpose and confirm CI turns red before you fix it.

**Rhythm:** every Monday send a 3-bullet status (shipped / blocked / next) with the repo link. Work in branches and open pull requests to your own `main`, even though you are solo; review your own diff before merging.

## 11. Rules of the road

- Never commit secrets. `.env`, keys and passwords are git-ignored from the first commit. Environment variables in `template.yaml` hold the name of a secret, never its value.
- A public repo is encouraged (it is your portfolio). Scan the history for secrets before you flip it public.
- Set CloudWatch log retention (14 days) on every log group. Poller Lambda: timeout ≤ 120 s, 512 MB. API Lambda: ≤ 29 s (HTTP API hard-times-out at 30 s).
- Stay under 1,000 YouTube quota units per day and log units used per run.
- Delete what you do not use; check the Billing page weekly.

## 12. Pitfalls you will hit (so you do not lose a weekend)

- Compiled wheels (`psycopg2-binary`) built on a Mac will not run on Lambda: always `sam build --use-container`.
- Lambda environment variables cannot use `{{resolve:ssm-secure:...}}`. Use Secrets Manager (`{{resolve:secretsmanager:...}}`, or read it with boto3 at cold start) and grant `secretsmanager:GetSecretValue` through the SAM policy template.
- Create the SQLAlchemy engine once at module level with `pool_pre_ping=True`. Creating it per request exhausts RDS connections.
- Alembic autogenerate with SQLModel needs `import sqlmodel` in `script.py.mako`.
- `mostPopular` with some `videoCategoryId` / `regionCode` combinations returns an error: catch it, log it, continue.
- YouTube returns `statistics.viewCount` as a string and `contentDetails.duration` as ISO-8601 (`PT4M13S`). Parse both and write tests for them.
- Store UTC everywhere; convert only for display.
- The Free-plan account closes at 6 months: `pg_dump` and export your findings before then.

## 13. Stretch goals (only after milestone 6)

More Spanish-speaking regions (MX, DO, ES, AR, CO); a Shorts heuristic (`duration_seconds <= 60`, labelled as a heuristic); a weekly digest email through SNS; a one-page static dashboard on S3 that calls the API with a read-only key (you will learn CORS); deploying from GitHub Actions with OIDC instead of access keys; a write-up of how you would harden the networking (Lambda in a VPC, RDS Proxy) and what it would cost.

## 14. Resources

- AWS: SAM "Hello World" tutorial; "What is AWS Lambda"; "What is Amazon API Gateway"; RDS for PostgreSQL getting started; AWS Budgets; IAM Identity Center getting started
- FastAPI docs; Mangum README; SQLModel docs; Alembic tutorial
- YouTube Data API: `videos.list`, `channels.list`, `playlistItems.list`, quota calculator (`developers.google.com/youtube/v3`)
- Neon docs (fallback database); SQLBolt (if SQL is new); "Use the Index, Luke" (indexes)
- Cursor docs: rules and `AGENTS.md`, Plan mode
- GitHub: "Basic writing and formatting syntax" (Markdown)

## 15. What to send and when

Week 1: repo link and the `/health` URL. Every Monday: status. Weeks 4 and 8: ask for a 15-minute look at the repo. Week 8: demo, `STACK_MAP.md`, findings page.

## Appendix A: STACK_MAP.md template

Fill one row per service or tool, in your own words, as each one enters the project. Three to five sentences per cell is right.

| Service / tool | What problem it solves here | What it costs here | What breaks if you remove it | What you would use instead |
|---|---|---|---|---|
| AWS Lambda | | | | |
| API Gateway (HTTP API) | | | | |
| EventBridge Scheduler | | | | |
| RDS PostgreSQL | | | | |
| Secrets Manager | | | | |
| IAM roles and policies | | | | |
| CloudWatch Logs, alarms, SNS | | | | |
| CloudFormation / SAM | | | | |
| S3 (SAM deployment bucket) | | | | |
| Alembic | | | | |
| Docker (local Postgres) | | | | |
| GitHub Actions | | | | |
