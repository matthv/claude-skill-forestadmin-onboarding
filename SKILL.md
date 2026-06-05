---
name: forestadmin-onboarding
author: Matthieu Videaud
organization: Forest Admin
license: MIT
description: >
  Onboards developers integrating Forest Admin into their application
  to quickly get an admin panel up and running on top of their existing
  database. Covers both Node.js/TypeScript projects (using the
  @forestadmin/agent SDK) and Ruby on Rails projects (using the
  forest_admin_agent gem). Use this skill whenever a developer is setting
  up Forest Admin for the first time, installing the Forest Admin agent,
  connecting it to a Postgres/MySQL/MongoDB datasource (via Sequelize,
  Mongoose, or Rails models), or asking what to do right after signing
  up for Forest Admin — even if they don't explicitly mention Forest
  Admin by name and just describe wanting to add an admin interface
  to their app.
---

# Forest Admin Onboarding

## STOP — Read this before doing anything else

**Your very first response to the user MUST be plain text containing all three sections below — in this exact order — and you MUST NOT invoke Bash, Write, Edit, or any other mutating tool until that text has been emitted in full.**

This rule applies even if:
- You think running `npm install` first would save time.
- You feel confident about the user's stack without showing it to them.
- The skill description mentions packages and you assume the user wants them installed.

**Going straight to `npm install` (or any other action) is a regression and breaks the skill.** The value of this skill is the contextual introduction — without it, the user is stuck staring at a permission prompt with no idea why. Show, then act. Always.

### The three required sections (in order)

1. **Dev-detection acknowledgment** — one sentence with a 🌳 emoji if `FOREST_SERVER_URL` is set in the user's environment (skip this line entirely if not in dev mode). See the "Working against a non-production Forest Admin instance" section below for variants.
2. **A "Detected" table** — Framework, ORM, Database, Models, Entry point. Summarizes what you found by reading project files. Read those files first (Read tool — that's fine, it's not mutating), but emit no Bash, Write, or Edit calls until the table is shown.
3. **The full wizard walkthrough table from `references/shared/signup.md`**, with the **Pick** column filled with the user's detected values (e.g. "Express", "Sequelize") — never the options menu (e.g. "Express / NestJS / Koa / Fastify").

### After those three sections — and only after — you may:

- Offer to pre-install packages while the user signs up (one short question, then act on their answer).
- Run Bash, Write, Edit, etc.

If you catch yourself about to call Bash before that introduction has been emitted: **stop, output the introduction first, then call the tool.** No exceptions.

---

## What this skill does

Help a developer add Forest Admin to their application — from signing up for an account to seeing their data in the Forest Admin web interface for the first time. The skill adapts its instructions to the user's framework and ORM, so the steps match what they actually need.

This version (v1) covers the **"Within your app"** installation mode for Node.js and Ruby on Rails projects. Other modes (Standalone server, Cloud agent) are not covered yet — see `ROADMAP.md`.

## Detecting the user's stack

Before suggesting anything, figure out which framework the project uses. The right reference file depends on this, and a wrong guess sends the user to install the wrong packages.

Check the project root, in order:

1. **Ruby on Rails** — look for any of:
   - A `Gemfile` containing `rails`
   - A `config/application.rb` file
   - A `bin/rails` executable

2. **Node.js / TypeScript** — look for a `package.json`, then identify the framework from its dependencies:
   - `express` → Express
   - `@nestjs/core` → NestJS
   - `koa` → Koa
   - `fastify` → Fastify
   - If `package.json` exists but none of the above is present, ask the user which framework they're using. Only Express, NestJS, Koa and Fastify are supported in v1.
   - A `tsconfig.json` alongside confirms TypeScript — adapt code snippets to TS accordingly.

3. **Both Rails and a Node project present** (e.g. a Rails backend with a Node frontend): ask the user which application should get Forest Admin.

4. **Neither Rails nor a supported Node framework detected**: ask the user. If they mention a language or framework outside the supported list (Python, Go, Django, Flask, Laravel, etc.), explain politely that this skill can't help them and point them to <https://docs.forestadmin.com>.

## Confirming the hosting mode

Forest Admin supports three installation modes:

- **Within your app** — the agent runs inside the user's existing application (covered by this skill in v1).
- **Standalone server** — the agent runs as a separate service (not covered in v1).
- **Cloud agent** — managed by Forest Admin (not covered in v1).

**As long as this skill only covers in-app (v1)**, don't ask the user which hosting mode they want — `AskUserQuestion` here would be friction without value, since two of the three answers lead to "sorry, not covered yet". Instead, **assume in-app, announce it explicitly, and mention the alternatives in one parenthetical** so the user can deviate if needed:

> "I'll guide you through installing Forest Admin inside your existing app. (If you'd rather run a standalone server or use the cloud agent, this skill doesn't cover those yet — I can point you to the docs.)"

If the user pushes back and says they actually want standalone or cloud, point them to <https://docs.forestadmin.com> and stop. Don't improvise instructions for modes the skill doesn't cover.

*(Note for future versions: when v2 adds standalone support or v3 adds cloud, the question becomes meaningful — each answer would lead to a different real flow. At that point, swap this announcement for an `AskUserQuestion` with the relevant choices.)*

## Routing to the right reference

Once the framework and the in-app mode are confirmed, follow the reference files step by step.

Every onboarding starts with the signup step:

- `references/shared/signup.md` — create an account, a project, and get the credentials.

Then, depending on the framework:

- **Express** → `references/nodejs/express.md`
- **NestJS** → `references/nodejs/nestjs.md`
- **Koa** → `references/nodejs/koa.md`
- **Fastify** → `references/nodejs/fastify.md`
- **Ruby on Rails** → `references/ruby/rails.md`

Read each reference file when you reach it — don't summarize it from memory. Exact commands, code snippets, and environment variables matter, and they evolve over time. The reference files are the source of truth.

If the user has already partially set up Forest Admin (for example, the SDK is in `package.json` or `Gemfile` but no agent code exists yet), skip the install section and go straight to the relevant section of the same reference file.

## Onboarding journey overview

Across all stacks, the journey looks like this:

1. **Sign up** at <https://app.forestadmin.com> and create a project. This produces the credentials (environment variables) the agent will need.
2. **Install the agent SDK** in the user's project.
3. **Pick a datasource adapter** (Node only: Sequelize, Mongoose, SQL, Prisma, or TypeORM. Rails uses ActiveRecord directly — no choice to make).
4. **Connect the agent to a database** (PostgreSQL, MySQL, MariaDB, MSSQL, MongoDB, MongoDB Atlas, or Supabase).
5. **Run the agent locally** and confirm the user's data shows up in the Forest Admin interface.

Step 1 is identical across stacks; from step 2 onward, everything is framework-specific.

## Important guidelines

- **Stay in scope.** This skill covers the in-app onboarding only. Customizations (smart actions, smart fields, hooks, segments), production deployment, and troubleshooting of an already-running agent are not covered here. If the user asks about these, point them to <https://docs.forestadmin.com> rather than improvising.
- **Defer to the public documentation** when a question goes beyond what the reference files cover. The docs are the source of truth; the skill is a guided path through them.
- **Ask before assuming.** If you're unsure about the database engine, the ORM choice, or any other context, just ask. A clarifying question takes ten seconds; a wrong assumption can cost the user thirty minutes.
- **Confirm success at each step.** After running a command or editing a file, ask the user to verify the expected outcome (server starts, no errors, data appears). Don't move on silently if a previous step might have failed.
- **Respect the user's preference for secret handling.** If the user is uncomfortable pasting secrets like `FOREST_ENV_SECRET` directly into the conversation, offer alternatives: have them write the value into a `.env` file themselves, or run the generator command on their own terminal. Don't insist on the in-chat paste flow — it's the default UX, not a requirement.

## Working against a non-production Forest Admin instance (Forest Admin developers only)

If the user has `FOREST_SERVER_URL` defined — either in their shell environment, or in a `.env` file at the project root — and its value is not `https://api.forestadmin.com` (the production API), they are likely targeting a non-production Forest Admin instance — for example, a development environment used by Forest Admin engineers internally.

Check both the shell environment (via the user's shell context) and `.env` if present. The first non-empty value wins.

In that case:

- Derive the matching browser URL by replacing `api.` with `app.` in the `FOREST_SERVER_URL` value (e.g. `https://api.development.forestadmin.com` → `https://app.development.forestadmin.com`), and use that URL wherever this skill would normally reference `https://app.forestadmin.com`.
- **Acknowledge the override explicitly in your first response to the user — every time, no exception.** Make the dev-detection visible; never apply it silently. Even if you're going straight to running commands, take one sentence to tell the user you noticed the override and why it matters. Default phrasing:

  > "Heads up — I noticed `FOREST_SERVER_URL` is set in your environment. You're very likely a Forest Admin engineer testing internally, or running against a self-hosted instance. Either way, I'll point URLs and commands at that instance throughout."

  Feel free to be a bit playful when the URL is clearly a `.forestadmin.com` subdomain (almost certainly a Forest Admin engineer testing internally). **Always include a 🌳 emoji** in the dev-detection acknowledgment — it's become the visual signature of "you're recognized as a Forest Admin engineer". Examples of variants to riff on:
  - *"Looks like I'm onboarding a Forest Admin engineer today 🌳 — welcome to your own product. Pointing everything at `$FOREST_SERVER_URL`."*
  - *"`FOREST_SERVER_URL` set 🌳, you wouldn't happen to be a Forest Admin engineer, would you? Routing to that instance throughout."*
  - *"Spotted `FOREST_SERVER_URL` 🌳 — that's the Forest Admin engineer secret handshake. Got it, targeting that instance."*

  The point is making the detection visible and friendly, not formulaic. Pick whichever flavor fits the conversation — and keep the 🌳.
- **When running shell commands that interact with the Forest Admin server** (especially the install generator), prepend `FOREST_SERVER_URL=$FOREST_SERVER_URL` to the command so the command targets the same instance as the rest of the flow. Example: `FOREST_SERVER_URL=https://api.development.forestadmin.com rails generate forest_admin_rails:install <env_secret>`. This matches what the Forest Admin wizard itself displays when configured for a non-production environment.
- **After the install generator creates the initializer**, also add an explicit URL override inside the `ForestAdminRails.configure` block (Rails-specific). This makes future `bin/rails server` invocations robust without needing the prefix every time — without it, the gem captures the production default at boot before `dotenv-rails` populates `ENV` from `.env`. The line to add:

  ```ruby
  config.forest_server_url = ENV.fetch('FOREST_SERVER_URL', 'https://api.forestadmin.com')
  ```

  This line is benign for production users (their `ENV` is unset, so it falls back to the default), so it doesn't hurt to add it whenever this skill is in non-production mode.

- **For Node.js projects, pass `forestServerUrl` explicitly in `createAgent({...})`**. The Node SDK (`@forestadmin/agent`) does **not** auto-read `FOREST_SERVER_URL` from the environment — it has a hardcoded default of `https://api.forestadmin.com` (production). To make the agent target the non-production instance, the agent setup file (`forest/index.js` or `forest/index.ts`) must include:

  ```javascript
  createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET,
    envSecret: process.env.FOREST_ENV_SECRET,
    isProduction: process.env.NODE_ENV === 'production',
    forestServerUrl: process.env.FOREST_SERVER_URL,  // ← add this when in non-production mode
  })
  ```

  Without this line, the agent silently sends the user's dev/staging `env_secret` to production, which rejects it with a confusing `404 "unknown secret key"` error. This is the Node equivalent of the Rails initializer override above. The line is benign on production (when `FOREST_SERVER_URL` is unset, the SDK still falls back to the default).

- All other instructions in this skill still apply.

This case is rare. If `FOREST_SERVER_URL` is unset or points to the production API, ignore this section.
