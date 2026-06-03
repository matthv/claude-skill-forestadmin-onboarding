# Signing up and creating a Forest Admin project

This skill handles the entire installation in the user's code. The user's only job in the Forest Admin web app is to create an account and a project — the rest happens here, in their project.

## Step 1 — Create an account

Open <https://app.forestadmin.com/signup> and create an account (email/password or SSO).

## Step 2 — Walk the user through the wizard

After signing in, click **"Create a new project"**. Forest Admin shows a multi-step wizard. Walk the user through each screen explicitly — don't just say "pick anything". Each choice has a small reason behind it:

| Wizard step | What to tell the user | Why |
|---|---|---|
| **Choose hosting solution** | Pick **"Within your app"** | Mandatory. v1 of this skill only covers in-app installation. If the user wants "Standalone server" or "Cloud agent", stop here and point them to <https://docs.forestadmin.com>. |
| **Select stack** | Pick the user's actual stack — **Node.js** or **Ruby on Rails** | Branches the rest of the wizard. You've already detected this from `SKILL.md` routing; the wizard choice should match. |
| **Select framework** *(Node only)* | Pick the user's actual framework — **Express / NestJS / Koa / Fastify** | Affects which install snippet the wizard displays in the "Initialize" step (which this skill ignores anyway), but match for consistency. |
| **Select ORM** *(Node only)* | Pick the ORM the user actually uses — **Sequelize / Mongoose / Prisma / TypeORM / SQL database** | Same: cosmetic in our flow; the skill writes its own code adapted to the real ORM detected in `package.json`. Match the user's actual setup. |
| **What database are you using?** *(only shown for SQL-based ORMs — Sequelize / Prisma / TypeORM / SQL direct; skipped entirely for Mongoose since MongoDB is implicit)* | The wizard filters the options based on the ORM chosen the previous screen. For SQL-based ORMs it shows: **PostgreSQL / MySQL / MariaDB / Microsoft SQL Server / Supabase / Other**. Pick the user's actual database. | The agent reads `DATABASE_URL` from `.env` regardless of this choice — this screen is mostly cosmetic for the in-app skill flow. The skill writes the correct connection string in the next steps based on what's actually in the project. |
| **Local application URL** | **Ask the user explicitly which port their local server will run on.** Don't assume the default — confirm. Rails typically runs on `3000`, Node apps often vary (Express on `3000`, NestJS on `3000`, custom ports for projects that need them). Enter `http://localhost:<their-port>` in the wizard. | The wizard polls this URL from the browser to verify the agent is reachable. A wrong port leaves the wizard stuck on "Waiting for your backend to run…" — and the cause is invisible to the user (the agent is up, just not where the wizard is looking). |
| **Install your Forest Admin agent** *(Node only — shows the `npm install …` command)* | **Tell the user to skip this step.** The skill installs the packages itself, often with extra version pins (e.g. `sqlite3@^5.1.7`) or peer deps (e.g. `@fastify/express`) that the wizard's snippet doesn't include. Running both in parallel risks pulling unpinned versions and breaking the setup. | Keeps a single source of truth for what gets installed. |
| **Initialize Forest Admin** *(the code step, shown after Install)* | **Tell the user to skip this step too.** The wizard displays code snippets to add to `app.js` / `main.ts` — this skill writes its own version, adapted to the user's actual project (dedicated `forest/` folder, exported function, async-aware for NestJS, etc.). Following the wizard's snippet AND the skill's code at the same time would create duplication or conflicts. | Avoids two parallel setup paths. |
| **Configure environment variables** | Have the user paste the displayed values into the conversation (or save to `.env` themselves). See Step 3 below for the details of what to copy. | The wizard shows a table with individual copy buttons and a "Copy all" button. |
| **Create your first admin panel (Launch)** | The skill will start the server itself after writing the code. The wizard polls the agent and, once it sees it, shows a green **"Your admin panel is now configured!"** toast. Have the user click **Next/Done** at that point to enter the actual admin panel. | The user doesn't have to copy or run anything at this step. The green toast = success signal. |

For **Rails**, the wizard is shorter — it skips the framework and ORM screens (Rails is the framework, ActiveRecord is the ORM, both implicit). The hosting, stack, local URL, environment variables, and launch screens still apply.

> "I'll walk you through the wizard step by step. The choices in the framework/ORM/URL screens should match your actual project (I'll tell you exactly what to pick each time), and I'll have you skip the 'Initialize Forest Admin' code step entirely since I write that part myself."

## Step 3 — Have the user copy the env vars from the wizard

The wizard's setup step shows the environment variables the agent needs. **The layout differs by stack** — adapt the ask accordingly:

- **Rails**: a single `rails g forest_admin_rails:install <env_secret>` command. The `FOREST_ENV_SECRET` is the long hex string at the end of the command (the wizard highlights it). That's the only value the user needs to copy from the wizard — the install generator auto-creates `auth_secret` in the initializer.
- **Node**: a table of variables with individual copy buttons and a "Copy all" button. The table typically contains `FOREST_ENV_SECRET`, `FOREST_AUTH_SECRET`, and (depending on the user's wizard choices and the target Forest Admin instance) `DATABASE_URL`, `FOREST_SERVER_URL`, `NODE_TLS_REJECT_UNAUTHORIZED`.

Ask the user to paste the values into the conversation. The framework-specific reference (next step) handles them from there.

### Watch out for placeholder values

Some env vars in the wizard are shown as **placeholders**, not actual values:

- `DATABASE_URL` (Node) is shown as a generic placeholder like "Set this value to your current data...". The user must replace it with their real database connection string (e.g. `postgres://user:pass@localhost:5432/dbname`). If they paste the placeholder verbatim, ask them for the actual URL before writing it anywhere.

### If the user pastes everything at once

Whether it's the full Rails command or the full Node table, that's fine. Parse out the values you need and proceed. No need to ask them to re-paste piece by piece.

### If the user already closed the wizard

The values can be retrieved from the Forest Admin app in the project's settings (look for "Environments" or "Application secret"; the exact label varies in the UI).

## Step 4 — Hand off to the framework-specific reference

Once the credentials are noted, ignore everything else the wizard shows. Move on to the matching framework reference:

- **Express** → `references/nodejs/express.md`
- **NestJS** → `references/nodejs/nestjs.md`
- **Koa** → `references/nodejs/koa.md`
- **Fastify** → `references/nodejs/fastify.md`
- **Rails** → `references/ruby/rails.md`
