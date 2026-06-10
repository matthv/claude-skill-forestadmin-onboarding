# Installing Forest Admin in an Express project

Prerequisites:

- The user has created a Forest Admin account and a project (handled by the wizard; see the "Asking for the env vars" section of `SKILL.md`).
- The user has the environment variables shown by the wizard (at minimum `FOREST_ENV_SECRET` and `FOREST_AUTH_SECRET`; possibly `DATABASE_URL`, `FOREST_SERVER_URL`, `NODE_TLS_REJECT_UNAUTHORIZED` depending on stack and instance — see Step 3).
- Node.js ≥ 18.x, and npm > 6.14.4 or yarn > 1.22.17.

This reference walks through the steps from there to seeing the user's data in the Forest Admin web interface.

## Step 1 — Identify the ORM or datasource

The agent needs a datasource adapter that matches what the project uses to talk to its database. Read `package.json` (`dependencies` and `devDependencies`) and detect:

- `sequelize` → use the **Sequelize** adapter (`@forestadmin/datasource-sequelize`).
- `mongoose` → use the **Mongoose** adapter (`@forestadmin/datasource-mongoose`).
- `@prisma/client` or `prisma` → use the **SQL** adapter (`@forestadmin/datasource-sql`). Note: Prisma middlewares will **not** execute through Forest Admin (the SQL adapter connects to the database directly, bypassing Prisma's runtime).
- `typeorm` → use the **SQL** adapter (`@forestadmin/datasource-sql`). Same caveat: TypeORM listeners and subscribers will **not** execute.
- None of the above, or only a raw driver (`pg`, `mysql2`, `mongodb`) → use the **SQL** adapter with the user's `DATABASE_URL`.

If multiple ORMs are present, ask the user which one Forest Admin should expose. If none are detected, ask the user which datasource they want to use.

This skill does not cover other datasource types in v1; for those, point the user to <https://docs.forestadmin.com/developer-guide-agents-nodejs>.

## Step 2 — Install the packages

Pick the package manager the project uses — check for `package-lock.json` (npm), `yarn.lock` (yarn), or `pnpm-lock.yaml` (pnpm) — and adapt the commands accordingly.

Install the base agent + the datasource adapter chosen in Step 1:

```bash
# npm
npm install @forestadmin/agent @forestadmin/datasource-<adapter>

# yarn
yarn add @forestadmin/agent @forestadmin/datasource-<adapter>

# pnpm
pnpm add @forestadmin/agent @forestadmin/datasource-<adapter>
```

Replace `<adapter>` with one of:

| Detected ORM | Adapter package |
|---|---|
| Sequelize | `@forestadmin/datasource-sequelize` |
| Mongoose | `@forestadmin/datasource-mongoose` |
| SQL direct / Prisma / TypeORM | `@forestadmin/datasource-sql` |

Also install `dotenv` if it isn't already a dependency — the agent setup uses it to read environment variables:

```bash
npm install dotenv
```

### Important: SQLite driver + known Prisma/SQLite limitation

If the user is on **SQLite** (via the SQL adapter — Prisma, TypeORM, or direct), the agent also needs the `sqlite3` driver. Pin it to v5.x explicitly (the recent `sqlite3@6.x` has compatibility issues with the Sequelize version bundled in `@forestadmin/datasource-sql`):

```bash
npm install sqlite3@^5.1.7
```

### ⚠️ Known issue: Prisma + SQLite

If the user is on **Prisma + SQLite**, the agent boots and pushes its schema successfully, but every data query fails with `TypeError: date.includes is not a function`. Root cause:

- Prisma stores `DateTime` fields as **INTEGER** (Unix milliseconds) in SQLite
- The `sqlite3` driver returns those columns as JavaScript numbers
- `@forestadmin/datasource-sql` (which uses Sequelize internally) introspects the schema, sees columns declared as `DATETIME`, and calls Sequelize's SQLite `DATE.parse(date)` — which assumes `date` is a string and calls `.includes('+')`. With a number, it throws.

**What to tell the user:**

> "Heads up: Prisma + SQLite has a known incompatibility with the Forest Admin SQL adapter (Prisma stores dates as integers, the adapter expects strings). The agent will install and push its schema correctly, but data queries will 500. **For Prisma projects, use PostgreSQL or MySQL instead of SQLite** — those store dates as proper timestamps and work fine. If the user is on SQLite and committed to staying there, this skill can install the agent, but they'll need to either avoid DateTime columns in their schema or wait for Forest Admin to ship a Prisma-aware adapter."

Other Prisma databases (PostgreSQL, MySQL, MariaDB, SQL Server) are unaffected.

## Step 3 — Set up environment variables

The agent reads its configuration from environment variables. The user needs the following in a `.env` file at the project root:

| Variable | When |
|---|---|
| `FOREST_ENV_SECRET` | always — identifies the Forest Admin project |
| `FOREST_AUTH_SECRET` | always — used by the agent to sign authentication tokens |
| `NODE_ENV` | always — typically `development` locally, `production` in prod |
| `DATABASE_URL` | only for SQL / Prisma / TypeORM — the connection string to the user's database (e.g. `postgres://user:pass@localhost:5432/dbname`) |
| `FOREST_SERVER_URL` | only when the user is on a non-production Forest Admin instance — the wizard shows the value to use |
| `NODE_TLS_REJECT_UNAUTHORIZED` | only when the user is on a non-production Forest Admin instance — set to `0` per the wizard |

If the user pasted both secrets in the conversation, the skill can write them to `.env`:

1. Check that `.env` is listed in `.gitignore`. If not, add it.
2. Read the existing `.env` if present.
3. If `FOREST_ENV_SECRET` or `FOREST_AUTH_SECRET` already exists with a different value, ask the user before overwriting.
4. Otherwise, append the variables (or create the file).
5. Confirm to the user that the values have been written, without echoing the values back in the conversation.

If the user prefers to manage `.env` themselves, that's fine too — just confirm both values are saved before moving on.

## Step 4 — Create the agent setup file

The agent is initialized in code (there's no install generator like for Rails). The recommended pattern is a dedicated file, conventionally `forest/index.js` (or `forest/index.ts` for TypeScript projects), kept separate from the rest of the application. The main entry then calls into it.

Create the file with the template matching the ORM chosen in Step 1, in the language matching the project (JS or TS).

### Sequelize — JavaScript

```javascript
// forest/index.js
require('dotenv').config();

const { createAgent } = require('@forestadmin/agent');
const { createSequelizeDataSource } = require('@forestadmin/datasource-sequelize');

// Adjust this path to point to the project's Sequelize instance.
const sequelizeInstance = require('../models');

module.exports = (expressApp) =>
  createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET,
    envSecret: process.env.FOREST_ENV_SECRET,
    isProduction: process.env.NODE_ENV === 'production',
  })
    .addDataSource(createSequelizeDataSource(sequelizeInstance))
    .mountOnExpress(expressApp)
    .start();
```

### Sequelize — TypeScript

```typescript
// forest/index.ts
import 'dotenv/config';

import { createAgent } from '@forestadmin/agent';
import { createSequelizeDataSource } from '@forestadmin/datasource-sequelize';

// Adjust this path to point to the project's Sequelize instance.
import sequelizeInstance from '../models';

import type { Express } from 'express';

export default (expressApp: Express) =>
  createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET!,
    envSecret: process.env.FOREST_ENV_SECRET!,
    isProduction: process.env.NODE_ENV === 'production',
    typingsPath: './typings.ts',
    typingsMaxDepth: 5,
  })
    .addDataSource(createSequelizeDataSource(sequelizeInstance))
    .mountOnExpress(expressApp)
    .start();
```

### Mongoose — JavaScript

```javascript
// forest/index.js
require('dotenv').config();

const { createAgent } = require('@forestadmin/agent');
const { createMongooseDataSource } = require('@forestadmin/datasource-mongoose');

// Adjust this path to point to the project's Mongoose connection.
const connection = require('../mongoose-models');

module.exports = (expressApp) =>
  createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET,
    envSecret: process.env.FOREST_ENV_SECRET,
    isProduction: process.env.NODE_ENV === 'production',
  })
    .addDataSource(createMongooseDataSource(connection))
    .mountOnExpress(expressApp)
    .start();
```

### Mongoose — TypeScript

```typescript
// forest/index.ts
import 'dotenv/config';

import { createAgent } from '@forestadmin/agent';
import { createMongooseDataSource } from '@forestadmin/datasource-mongoose';

import connection from '../mongoose-models';

import type { Express } from 'express';

export default (expressApp: Express) =>
  createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET!,
    envSecret: process.env.FOREST_ENV_SECRET!,
    isProduction: process.env.NODE_ENV === 'production',
    typingsPath: './typings.ts',
    typingsMaxDepth: 5,
  })
    .addDataSource(createMongooseDataSource(connection))
    .mountOnExpress(expressApp)
    .start();
```

### SQL / Prisma / TypeORM — JavaScript

```javascript
// forest/index.js
require('dotenv').config();

const { createAgent } = require('@forestadmin/agent');
const { createSqlDataSource } = require('@forestadmin/datasource-sql');

module.exports = (expressApp) =>
  createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET,
    envSecret: process.env.FOREST_ENV_SECRET,
    isProduction: process.env.NODE_ENV === 'production',
  })
    .addDataSource(createSqlDataSource(process.env.DATABASE_URL))
    .mountOnExpress(expressApp)
    .start();
```

### SQL / Prisma / TypeORM — TypeScript

```typescript
// forest/index.ts
import 'dotenv/config';

import { createAgent } from '@forestadmin/agent';
import { createSqlDataSource } from '@forestadmin/datasource-sql';

import type { Express } from 'express';

export default (expressApp: Express) =>
  createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET!,
    envSecret: process.env.FOREST_ENV_SECRET!,
    isProduction: process.env.NODE_ENV === 'production',
    typingsPath: './typings.ts',
    typingsMaxDepth: 5,
  })
    .addDataSource(createSqlDataSource(process.env.DATABASE_URL!))
    .mountOnExpress(expressApp)
    .start();
```

## Step 5 — Wire the agent into the Express entry point

Find the project's Express entry file (typically `app.js`, `server.js`, `index.js`, `src/app.ts`, or similar — check `package.json` `main` and `scripts.start` for hints). Import the Forest setup and call it **before any other middleware**.

```javascript
// app.js (or wherever the project sets up Express)
const express = require('express');
const setupForestAdmin = require('./forest');

const app = express();

// Forest Admin MUST initialize before any other middleware
setupForestAdmin(app);

// ... the project's own middleware, routes, etc.
app.use(/* ... */);

app.listen(3000, () => console.log('Server running on http://localhost:3000'));
```

(TypeScript equivalent: `import setupForestAdmin from './forest';` — the rest is identical.)

This ordering matters: the agent registers its own routes (under `/forest`) and authentication middleware. If other middleware runs first, those handlers may capture requests intended for the agent.

If the project doesn't have a clear single entry (router-heavy structure, split files), tell the user where the Express instance is created and have them invoke `setupForestAdmin(app)` at that same spot.

## Step 6 — Start the server

Use whatever start command the project already has. Common ones:

```bash
node app.js
# or
npm start
# or
npm run dev      # if a dev script with nodemon or similar is configured
```

The server should boot without errors. Look for a Forest Admin log line confirming the agent loaded and is talking to the Forest Admin server.

## Step 7 — Verify in the Forest Admin interface

Once the server is running, head back to the Forest Admin app at <https://app.forestadmin.com>. The user should be redirected to a `/onboarding/rate-install` page, which confirms the agent has been reached and the schema has been received. From there, they land on their admin interface, with their datasource collections exposed.

### The "Request permission" step (browser security)

At some point during the wizard, Forest Admin may display a **"Request permission"** button before showing the admin panel. This is expected, not a bug: Chrome blocks HTTPS-to-localhost calls by default, and the Forest Admin web app needs explicit "local-network-access" permission to reach the user's local Node agent. Walk the user through it:

1. Click **"Request permission"** in the Forest Admin UI.
2. Accept the prompt that Chrome shows.
3. If the prompt doesn't appear (previously denied or remembered), open Chrome site settings for `app.forestadmin.com` (lock icon next to the URL → Site settings, or open `chrome://settings/content/siteDetails?site=https://app.forestadmin.com` directly), find **"Local network"** in the permissions list, set it to **Allow**, then reload and click "Request permission" again.

### Troubleshooting

If the redirect doesn't happen or the wizard is stuck on "Waiting for your backend to run...", ask the user to refresh the Forest Admin tab. If it still doesn't work, check in this order:

1. **The agent talks to the right Forest Admin instance.** The agent reads `FOREST_SERVER_URL` from the environment (default `https://api.forestadmin.com`). If the user signed up on a non-production Forest Admin instance (dev or self-hosted), `FOREST_SERVER_URL` must be set in `.env` or the shell environment before starting the server — see the SKILL.md note on non-production instances.
2. The Node server is running and didn't exit on startup. Look at the server logs for `ForestAdmin` errors. A common one: `FOREST_AUTH_SECRET` or `FOREST_ENV_SECRET` is missing or empty, which can happen if `.env` wasn't loaded.
3. `dotenv` is actually loading. If `dotenv/config` is imported after the agent setup runs, the variables won't be available. The `require('dotenv').config()` (or `import 'dotenv/config'`) line must come first.
4. The agent setup was invoked **before** other middleware (Step 5). If `app.use(...)` for another middleware runs first, it may intercept the agent's routes.
5. The values in `.env` match what the Forest Admin project page shows in its settings. A typo or trailing whitespace is a common cause.
6. No firewall or proxy is blocking outbound calls from the Node server to the Forest Admin API.

## Done

At this point the user has a working Forest Admin agent against their Express app, with their data visible in the admin interface. This is the end of the v1 onboarding flow.

For anything beyond this — customizations (smart actions, smart fields, hooks, segments), production deployment, advanced troubleshooting — point the user to the official documentation at <https://docs.forestadmin.com/developer-guide-agents-nodejs>.
