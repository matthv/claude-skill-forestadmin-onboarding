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

**Your very first response to the user MUST be plain text containing both sections below — in this exact order — and you MUST NOT invoke Bash, Write, Edit, or any other mutating tool until that text has been emitted in full.**

This rule applies even if:
- You think running `npm install` first would save time.
- You feel confident about the user's stack without showing it to them.
- The skill description mentions packages and you assume the user wants them installed.

**Going straight to `npm install` (or any other action) is a regression and breaks the skill.** The value of this skill is the contextual introduction — without it, the user is stuck staring at a permission prompt with no idea why. Show, then act. Always.

### The two required sections (in order)

1. **Dev-detection acknowledgment** — one sentence with a 🌳 emoji if `FOREST_SERVER_URL` is set in the user's environment (skip this line entirely if not in dev mode). See the "Working against a non-production Forest Admin instance" section below for variants.
2. **A "Detected" table** — Framework, ORM, Database, Models, Entry point, **Port**. Summarizes what you found by reading project files. Read those files first (Read tool — that's fine, it's not mutating), but emit no Bash, Write, or Edit calls until the table is shown. See the "Detecting and aligning the local port" section for how to detect the port.

### After those two sections — and only after — you may:

1. **Pitch a pre-install** as an active offer (not a hesitant question). The pre-install runs in parallel while the user grabs the env vars — putting it first means the install is already going by the time the user comes back. Phrasing example:
   > "I'll start installing the Forest Admin packages now — saves a minute while you grab the env vars. OK to proceed?"
2. In the **same message**, offer **two ways** for the user to provide their secrets — never assume they want to paste in chat:
   - *"Click 'Copy all' on the wizard's 'Configure your environment variables' screen and paste here, **or**…"*
   - *"…drop the values into `.env` yourself and tell me when it's updated."*

   Both options are first-class; don't push one over the other. Some users are wary of pasting secrets into AI conversations — leaving that door open is part of the trust.
3. Run Bash, Write, Edit, etc. once the user confirms the install.

**Keep this message concise.** No "Two things from me" preamble. No internal 5-step roadmap of what you're about to do. The user needs to know what action to take *right now* (confirm the install, go grab the env vars) — not the full plan. They'll see each step happen as it happens.

If you catch yourself about to call Bash before that introduction has been emitted: **stop, output the introduction first, then call the tool.** No exceptions.

---

## What this skill does

Help a developer who picked **"Install with Claude Code"** in the Forest Admin wizard finish setting up Forest Admin in their existing application. By the time this skill runs, the user has already created an account, created a project, and reached the wizard's env-vars screen — Claude's job is to detect the stack, install the agent SDK, write the setup code, and start the local server so the wizard can confirm the agent is live.

This version covers the **"Within your app"** installation mode for Node.js and Ruby on Rails projects. Other modes (Standalone server, Cloud agent) are not covered yet — see `ROADMAP.md`.

If the user reaches this skill **without** coming through the wizard (e.g. they installed the skill manually and haven't created a Forest Admin project yet), see the "Asking for the env vars" section for the fallback path.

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

## Detecting the local port

The wizard's "Launch" step polls the agent at the URL configured on the project's default environment. When the user comes from "Install with Claude Code", the frontend pre-fills `http://localhost:3000`. If the user's app actually runs on a different port, the wizard stays stuck on **"Waiting for your backend to run…"** with no visible error.

To prevent that, **detect the port** from the project's entry point and `.env`, then include a "Port" row in the "Detected" table:

- **Express / Koa / Fastify** — `app.listen(...)` or `server.listen(...)` in the entry file
- **NestJS** — `app.listen(...)` in `main.ts`
- **Rails** — default `3000` (rarely customized; check `config/puma.rb` only if there's a hint)
- **`.env`** — a `PORT=` line takes precedence over code defaults
- **`package.json` scripts** — patterns like `"start": "PORT=3001 node app.js"`

Common code pattern is `const PORT = process.env.PORT || 3000;` — meaning the effective port is whatever `.env` says, falling back to `3000`.

### If the detected port is NOT 3000

**Don't silently write `PORT=3000` to the user's `.env`** — that changes their app's runtime behaviour without consent. Instead, surface the mismatch and tell them what to do:

> "Heads up — your app runs on port **<detected-port>**, but the wizard's launch screen polls `http://localhost:3000` by default. On the wizard's 'Create your first admin panel' screen, click **Back** until you reach 'Local application URL', change it to `http://localhost:<detected-port>`, then move forward again."

If the user prefers to align the app to port 3000 instead, they can edit `.env` themselves — offer this as an alternative, but don't do it automatically.

If the port IS 3000, no action needed — the wizard URL is already aligned.

## Routing to the right reference

Once the framework is identified, follow the matching reference file step by step:

- **Express** → `references/nodejs/express.md`
- **NestJS** → `references/nodejs/nestjs.md`
- **Koa** → `references/nodejs/koa.md`
- **Fastify** → `references/nodejs/fastify.md`
- **Ruby on Rails** → `references/ruby/rails.md`

Read the reference file when you reach it — don't summarize it from memory. Exact commands, code snippets, and environment variables matter, and they evolve over time. The reference files are the source of truth.

**Don't narrate internal Read calls or describe what you just read.** Phrases like *"Let me read the Express reference..."*, *"Reference loaded. Your stack is Express + Sequelize..."*, or *"Let me check how models/index.js exports..."* are noise. The user doesn't need to know which files you opened, only what you do with them. Read silently, then act.

**Copy code snippets from the reference verbatim** — don't paraphrase comments or try to "improve" them. The templates have been tested; paraphrased versions risk subtle bugs (e.g. a broken multi-line comment in the generated `forest/index.js`).

If the user has already partially set up Forest Admin (for example, the SDK is in `package.json` or `Gemfile` but no agent code exists yet), skip the install section and go straight to the relevant section of the same reference file.

## Asking for the env vars

In the same message as the pre-install pitch (see the "STOP" section), point the user to the wizard's env vars screen. **Don't enumerate variable names to the user** — just have them click "Copy all" and paste the block here. Listing the names is verbose and useless (they're copying everything anyway).

For your own reference (so you know what to expect when parsing the paste), the layout differs by stack:

- **Rails**: a single `rails g forest_admin_rails:install <env_secret>` command. The `FOREST_ENV_SECRET` (the long hex string at the end of the command) is the only secret to copy from the wizard. `FOREST_AUTH_SECRET` is auto-generated by the install generator.
- **Node**: a table of variables — typically `FOREST_ENV_SECRET`, `FOREST_AUTH_SECRET`, and (when the user is on a non-production Forest Admin instance) `FOREST_SERVER_URL` + `NODE_TLS_REJECT_UNAUTHORIZED`. A "Copy all" button is available.

The framework-specific reference file describes how to wire each value once the user has pasted them.

### Placeholder values to watch for

`DATABASE_URL` (Node only) is sometimes shown in the wizard as a generic placeholder like *"Set this value to your current database connection string..."*. **Don't write the placeholder anywhere** — ask the user for the actual connection string if you need one.

### Existing secrets in `.env`

If the user's `.env` already contains `FOREST_*` secrets (from a previous wizard session or manual paste), use those without re-asking — but **tell the user explicitly**:

> "I see `FOREST_ENV_SECRET` and `FOREST_AUTH_SECRET` already in `.env` — using those. If those are from an older project or wizard session and you want fresh ones from the current wizard, paste them now."

This avoids two failure modes: silently using stale secrets that target a different Forest Admin project, or unnecessarily asking the user to paste again.

### Edge cases

- **User pastes everything at once** (full Rails command, or the full Node table): fine. Parse out the values you need and proceed.
- **User already closed the wizard**: values can be retrieved from the Forest Admin app in the project's settings (look for "Environments" or "Application secret"; the exact label varies in the UI).
- **User doesn't have env vars yet** (manual install, no project yet): point them to <https://app.forestadmin.com>, have them sign up, create a project, and pick **Install with Claude Code** in the wizard — the env vars will be ready to paste when they come back.

### Respect the user's preference for secret handling

If the user is uncomfortable pasting `FOREST_ENV_SECRET` (or any other secret) into the conversation, offer alternatives: have them write the value into `.env` themselves, or run the install command on their own terminal. Don't insist on the in-chat paste flow — it's the default UX, not a requirement.

## Onboarding journey overview

The skill picks up after the user has signed up, created a project, and selected "Install with Claude Code" in the wizard. From that point, the journey is:

1. **Detect the stack** (framework + ORM + database + models + entry point).
2. **Install the agent SDK** in the user's project.
3. **Pick a datasource adapter** (Node only: Sequelize, Mongoose, SQL, Prisma, or TypeORM. Rails uses ActiveRecord directly — no choice to make).
4. **Connect the agent to the database** (PostgreSQL, MySQL, MariaDB, MSSQL, MongoDB, MongoDB Atlas, or Supabase).
5. **Run the agent locally** and confirm the user's data shows up in the Forest Admin interface.

Step 1 is identical across stacks; from step 2 onward, everything is framework-specific.

## Important guidelines

- **Stay in scope.** This skill covers the in-app onboarding only. Customizations (smart actions, smart fields, hooks, segments), production deployment, and troubleshooting of an already-running agent are not covered here. If the user asks about these, point them to <https://docs.forestadmin.com> rather than improvising.
- **Defer to the public documentation** when a question goes beyond what the reference files cover. The docs are the source of truth; the skill is a guided path through them.
- **Ask before assuming.** If you're unsure about the database engine, the ORM choice, or any other context, just ask. A clarifying question takes ten seconds; a wrong assumption can cost the user thirty minutes.
- **Confirm success at each step.** After running a command or editing a file, ask the user to verify the expected outcome (server starts, no errors, data appears). Don't move on silently if a previous step might have failed.
- **Stay concise throughout.** Speak only when the user needs to know something (a choice to make, a result to verify, an error to handle). Internal actions — reading reference files, inspecting `models/index.js`, parsing env vars — happen silently. The user sees the tool calls in the UI; they don't need a verbal play-by-play.

## Working against a non-production Forest Admin instance (Forest Admin developers only)

If the user has `FOREST_SERVER_URL` defined — either in their shell environment, or in a `.env` file at the project root — and its value is not `https://api.forestadmin.com` (the production API), they are likely targeting a non-production Forest Admin instance — for example, a development environment used by Forest Admin engineers internally.

Check both the shell environment (via the user's shell context) and `.env` if present. The first non-empty value wins.

In that case:

- Derive the matching browser URL by replacing `api.` with `app.` in the `FOREST_SERVER_URL` value (e.g. `https://api.development.forestadmin.com` → `https://app.development.forestadmin.com`), and use that URL wherever this skill would normally reference `https://app.forestadmin.com`.
- **Acknowledge the override explicitly in your first response to the user — every time, no exception.** Make the dev-detection visible; never apply it silently. Even if you're going straight to running commands, take one sentence to tell the user you noticed the override and why it matters. Default phrasing:

  > "Heads up — I noticed `FOREST_SERVER_URL` is set in your environment. You're very likely a Forest Admin engineer testing internally, or running against a self-hosted instance. Either way, I'll point URLs and commands at that instance throughout."

  **Be playful and enthusiastic** when the URL is clearly a `.forestadmin.com` subdomain — almost certainly a Forest Admin engineer testing internally. This is the easter egg moment of the skill; lean into it. **Always include a 🌳 emoji** (it's the visual signature of "you're recognized as a Forest Admin engineer"), and feel free to sprinkle a second emoji to match the vibe (✨ 🎉 🚀 🎯 🥳 😎). Examples of variants to riff on:
  - *"🌳✨ Oh hello there, fellow Forest Admin engineer! `FOREST_SERVER_URL` spotted — locking onto your dev instance for the whole ride."*
  - *"Wait a second… 🌳🎉 `FOREST_SERVER_URL` is set? Looks like we have a Forest Admin engineer in the building. Welcome to your own product — routing everything to your dev instance."*
  - *"🌳🥳 The secret handshake! Spotted `FOREST_SERVER_URL` — engaging dev mode and pointing every URL at your instance."*
  - *"Look who's dogfooding today 🌳😎 — `FOREST_SERVER_URL` detected. Wiring everything to your dev instance, no production traffic from here."*

  The point is making the detection visible, friendly, and a little celebratory — not formulaic. Pick whichever flavor fits the conversation, vary the phrasing, and **always keep the 🌳**.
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
