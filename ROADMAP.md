# Roadmap

This skill is built incrementally. Below is the planned scope for each version.

## v1 — In-app onboarding (current)

**Status:** in progress

Covers the most common Forest Admin integration path: installing the Forest Admin agent **inside an existing application**.

**Supported stacks:**

- **Node.js / TypeScript**
  - Frameworks: Express, NestJS, Koa, Fastify
  - ORMs / datasources: Sequelize, Mongoose, direct SQL, Prisma, TypeORM
- **Ruby on Rails** (ActiveRecord)

**Supported databases:** PostgreSQL, MySQL, MariaDB, Microsoft SQL Server, MongoDB, MongoDB Atlas, Supabase

**Out of scope for v1:**

- Standalone server installation (Forest CLI) — see v2
- Cloud agent — see v3
- Customizations (smart actions, smart fields, hooks, segments)
- Production deployment
- Troubleshooting of an already-running agent

If a user asks for any of the above, the skill points them to the official documentation at <https://docs.forestadmin.com> rather than improvising.

## v2 — Standalone server (planned)

Add coverage for the `Standalone server` mode (installation via Forest CLI as a dedicated agent service). Same database matrix as v1.

When shipping v2, also re-activate the hosting-mode question in `SKILL.md` (currently disabled since v1 only covers in-app). With standalone supported, the question becomes meaningful — each answer leads to a different real flow — and `AskUserQuestion` becomes appropriate again.

## v3 — Cloud agent (planned)

Add coverage for the Forest Admin cloud agent (currently behind a feature flag in the product wizard).

## Backlog (no specific version yet)

- **Customizations guidance**: smart actions, smart fields, hooks, segments, relationships
- **Deployment guidance**: Docker, Heroku, AWS, Render, Fly.io, etc.
- **Troubleshooting playbook**: common errors at startup, datasource connection issues, schema drift
- **Localization** of skill messages (currently English only)
- **Deeper MCP integration**: coordination with the Forest Admin MCP server for actions on the user's account (project creation, model exposure, etc.)
- **Programmatic project creation via MCP**: use the Forest Admin MCP server to create the user's project and obtain credentials directly inside Claude Code, removing the need to open `app.forestadmin.com` in a browser at all. Would make onboarding fully in-terminal.
- **"Install with Claude" option in the Forest Admin wizard**: have the product wizard offer "I'll install with Claude Code" as a hosting/setup choice. Selecting it would skip the framework/ORM/database questions (Claude detects them) and hand over only the `FOREST_ENV_SECRET`. This is a product change — not a skill change — but it would massively reduce friction by aligning the wizard with the skill rather than running them in parallel. Sits between the current state and full MCP-based creation.
- **Browser-side automation via Chrome DevTools MCP**: gradual escalation from "screenshot the admin panel for visual confirmation at the end" (v1.1, low risk, big demo factor) to "drive the wizard end-to-end including the 'Request permission' prompt" (later, higher risk). Combined with MCP-based project creation, this would make the onboarding fully in-terminal — the user never has to leave Claude Code. Tradeoff: adds a Chrome MCP dependency and more failure modes, so it should always be an opt-in or auto-detected enhancement rather than a hard requirement.

## Status

This is currently a personal project. If you have feedback, ideas, or want to contribute, please open an issue.
