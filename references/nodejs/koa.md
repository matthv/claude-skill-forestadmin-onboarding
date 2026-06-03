# Installing Forest Admin in a Koa project

This reference covers the Koa-specific bits. Every step shares structure and rationale with `references/nodejs/express.md` — only Step 4 (agent setup file) and Step 5 (entry point wiring) have framework-specific differences.

Prerequisites and verification rules are identical to Express. See express.md for those.

## Step 1 — Identify the ORM or datasource

Same as express.md Step 1. Detect Sequelize, Mongoose, Prisma, TypeORM, or fall back to SQL direct by reading `package.json`.

## Step 2 — Install the packages

Same as express.md Step 2. Install `@forestadmin/agent` + the chosen datasource adapter + `dotenv`.

## Step 3 — Set up environment variables

Same as express.md Step 3. Same env var list, same `.env` protocol (gitignore check, ask before overwriting existing values, etc.).

## Step 4 — Create the agent setup file

Follow the templates in express.md Step 4 (six combos: Sequelize / Mongoose / SQL × JS / TS) with the following substitutions throughout:

| Express | Koa |
|---|---|
| `.mountOnExpress(expressApp)` | `.mountOnKoa(koaApp)` |
| TypeScript: `import type { Express } from 'express';` | TypeScript: `import type Koa from 'koa';` |
| Parameter name: `expressApp` | Parameter name: `koaApp` (cosmetic but readable) |

For reference, here's what the SQL TypeScript template looks like adapted for Koa:

```typescript
// forest/index.ts
import 'dotenv/config';

import { createAgent } from '@forestadmin/agent';
import { createSqlDataSource } from '@forestadmin/datasource-sql';

import type Koa from 'koa';

export default (koaApp: Koa) =>
  createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET!,
    envSecret: process.env.FOREST_ENV_SECRET!,
    isProduction: process.env.NODE_ENV === 'production',
    typingsPath: './typings.ts',
    typingsMaxDepth: 5,
  })
    .addDataSource(createSqlDataSource(process.env.DATABASE_URL!))
    .mountOnKoa(koaApp)
    .start();
```

For other ORM/language combos, apply the substitutions above to the matching block in express.md Step 4.

## Step 5 — Wire the agent into the Koa entry point

Find the project's Koa entry file (typically `app.js`, `server.js`, `src/app.ts`, or similar). Import the Forest setup and call it **before any other middleware**.

```javascript
// app.js (or wherever the project sets up Koa)
const Koa = require('koa');
const setupForestAdmin = require('./forest');

const app = new Koa();

// Forest Admin MUST initialize before any other middleware
setupForestAdmin(app);

// ... the project's own middleware, routes, etc.
app.use(async (ctx, next) => { /* ... */ });

app.listen(3000, () => console.log('Server running on http://localhost:3000'));
```

(TypeScript equivalent: `import Koa from 'koa';` — the rest is identical.)

The ordering rule is the same as in Express: the agent must register its routes before other middleware can capture them.

## Step 6 — Start the server

Same as express.md Step 6. `node app.js`, `npm start`, `npm run dev`, whatever the project uses.

## Step 7 — Verify in the Forest Admin interface

Same as express.md Step 7 — including the "Request permission" browser security step, the full troubleshooting checklist, and the non-production instance handling via `FOREST_SERVER_URL`. All apply identically.

## Done

End of v1 onboarding flow for Koa. For customizations, production deployment, or advanced troubleshooting, point the user to <https://docs.forestadmin.com/developer-guide-agents-nodejs>.
