# Installing Forest Admin in a Fastify project

This reference covers the Fastify-specific bits. Every step shares structure and rationale with `references/nodejs/express.md` — only Step 4 (agent setup file) and Step 5 (entry point wiring) have framework-specific differences.

Prerequisites and verification rules are identical to Express. See express.md for those.

## Step 1 — Identify the ORM or datasource

Same as express.md Step 1. Detect Sequelize, Mongoose, Prisma, TypeORM, or fall back to SQL direct by reading `package.json`.

## Step 2 — Install the packages

Same as express.md Step 2 (install `@forestadmin/agent` + the chosen datasource adapter + `dotenv`), with **one Fastify-specific extra**: also install `@fastify/express`. The Forest Admin agent's `.mountOnFastify(app)` method requires this plugin to bridge Express-style middleware into Fastify — without it, the server fails to start with a confusing peer-dep error.

```bash
npm install @fastify/express
```

(Equivalent yarn/pnpm commands work too.)

## Step 3 — Set up environment variables

Same as express.md Step 3. Same env var list, same `.env` protocol.

## Step 4 — Create the agent setup file

Follow the templates in express.md Step 4 with the following substitutions throughout:

| Express | Fastify |
|---|---|
| `.mountOnExpress(expressApp)` | `.mountOnFastify(fastifyApp)` |
| TypeScript: `import type { Express } from 'express';` | TypeScript: `import type { FastifyInstance } from 'fastify';` |
| Parameter name: `expressApp` | Parameter name: `fastifyApp` (cosmetic but readable) |

For reference, here's what the SQL TypeScript template looks like adapted for Fastify:

```typescript
// forest/index.ts
import 'dotenv/config';

import { createAgent } from '@forestadmin/agent';
import { createSqlDataSource } from '@forestadmin/datasource-sql';

import type { FastifyInstance } from 'fastify';

export default (fastifyApp: FastifyInstance) =>
  createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET!,
    envSecret: process.env.FOREST_ENV_SECRET!,
    isProduction: process.env.NODE_ENV === 'production',
    typingsPath: './typings.ts',
    typingsMaxDepth: 5,
  })
    .addDataSource(createSqlDataSource(process.env.DATABASE_URL!))
    .mountOnFastify(fastifyApp)
    .start();
```

For other ORM/language combos, apply the substitutions above to the matching block in express.md Step 4.

## Step 5 — Wire the agent into the Fastify entry point

Find the project's Fastify entry file (typically `app.js`, `server.js`, `src/app.ts`, or similar). Import the Forest setup and call it **before any other middleware or route**.

```javascript
// app.js (or wherever the project sets up Fastify)
const Fastify = require('fastify');
const setupForestAdmin = require('./forest');

const app = Fastify();

// Forest Admin MUST initialize before any other middleware/route
setupForestAdmin(app);

// ... the project's own routes, plugins, hooks, etc.
app.get('/', async (request, reply) => { /* ... */ });

app.listen({ port: 3000 }, (err, address) => {
  if (err) {
    app.log.error(err);
    process.exit(1);
  }
  console.log(`Server running on ${address}`);
});
```

(TypeScript equivalent: `import Fastify from 'fastify';` — the rest is identical.)

The ordering rule is the same as in Express: the agent must register its routes before other handlers can capture them. Note that Fastify's `.listen()` takes an options object with `port`, not a port number directly like Express.

## Step 6 — Start the server

Same as express.md Step 6. `node app.js`, `npm start`, `npm run dev`, whatever the project uses.

## Step 7 — Verify in the Forest Admin interface

Same as express.md Step 7 — including the "Request permission" browser security step, the full troubleshooting checklist, and the non-production instance handling via `FOREST_SERVER_URL`. All apply identically.

## Done

End of v1 onboarding flow for Fastify. For customizations, production deployment, or advanced troubleshooting, point the user to <https://docs.forestadmin.com/developer-guide-agents-nodejs>.
