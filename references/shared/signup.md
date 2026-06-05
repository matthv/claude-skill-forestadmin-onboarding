# Signing up and creating a Forest Admin project

This skill handles the entire installation in the user's code. The user's only job in the Forest Admin web app is to create an account and a project — the rest happens here, in their project.

## Step 1 — Create an account

Open <https://app.forestadmin.com/signup> and create an account (email/password or SSO).

## Step 2 — Walk the user through the wizard

After signing in, click **"Create a new project"**. Forest Admin shows a multi-step wizard.

**Always render the wizard walkthrough table below verbatim in the conversation, every time.** Don't summarize, don't replace it with a one-line pointer, don't decide that the user already knows what to click. The table is the bridge between the terminal (where you help) and the browser (where the user is alone in the Forest Admin web app); without it, they're guessing at each screen.

**Critical: in the "Pick" column, write the user's actual detected value, not the menu of options.** The user has one stack, not a list. If you've detected Express + Sequelize, write "Express" and "Sequelize" — never "Express / NestJS / Koa / Fastify". This is the difference between an actionable instruction and an abstract reference. **Skip the rows that don't apply** (e.g. drop the Framework / ORM / Database rows entirely for Rails).

Here's the **template** (replace `<…>` with the user's actual detected values; drop any row that doesn't apply):

| Wizard step | Pick | Why |
|---|---|---|
| Hosting solution | Within your app | Required — it's what we're installing |
| Stack | `<Node.js or Ruby on Rails>` | Matches your project |
| Framework | `<Express / NestJS / Koa / Fastify>` | Matches your project |
| ORM | `<Sequelize / Mongoose / Prisma / TypeORM / SQL database>` | Matches your project |
| Database | `<user's actual DB, or "Other" if SQLite isn't listed>` | Cosmetic — I'll write the real connection config myself |
| Local application URL | `http://localhost:<port>` | The wizard polls this URL to detect your agent |
| "Install your Forest Admin agent" (npm install command) | Skip it | I'll install the packages myself, with the right version pins |
| "Initialize Forest Admin" (code snippet) | Skip it too | I'll write the agent setup adapted to your project |
| Configure environment variables | Copy the values | That's what I need from you |
| Create your first admin panel (Launch) | Nothing — wait for the green toast | I'll start the server; the wizard detects automatically |

### Notes for some screens

- **Hosting solution**: if the user picks Standalone or Cloud, stop and point them to <https://docs.forestadmin.com> — this skill only covers in-app in v1.
- **Database**: this screen is skipped entirely for Mongoose (MongoDB is implicit). For SQLite, the wizard doesn't list it — pick "Other".
- **Local application URL**: ask the user explicitly which port their server runs on. Don't assume 3000. Wrong port = wizard stuck on "Waiting for your backend to run…" with no visible error.
- **Install + Initialize** steps: even if curious, the user should skip both. Skill installs with extra pins (`sqlite3@^5.1.7`) and peer deps (`@fastify/express`) the wizard's snippet doesn't include, and writes its own code adapted to the project (dedicated `forest/` folder, exported function, async-aware for NestJS).
- **Configure environment variables**: watch for placeholder values like `DATABASE_URL = "Set this value to your current database connection string..."` — that's not a real value, ignore it. See Step 3.
- **Create your first admin panel**: the green toast **"Your admin panel is now configured!"** is the success signal. Have the user click Next/Done at that point.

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
