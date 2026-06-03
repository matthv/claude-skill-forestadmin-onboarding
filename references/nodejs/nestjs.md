# Installing Forest Admin in a NestJS project

NestJS uses an **async bootstrap pattern** with `NestFactory.create()`. This differs from Express/Koa/Fastify (where the app is set up synchronously), so the agent setup is integrated **inside** the NestJS `bootstrap()` function — after `NestFactory.create()` and before `app.listen()`.

NestJS projects are TypeScript by convention, so this reference uses TypeScript throughout. The JavaScript variant follows the same shape and is briefly noted at the end of Step 4.

Prerequisites are identical to Express — see express.md.

## Step 1 — Identify the ORM or datasource

Same as express.md Step 1. Detect Sequelize, Mongoose, Prisma, TypeORM, or fall back to SQL direct by reading `package.json`. The Prisma / TypeORM caveats from express.md apply identically.

## Step 2 — Install the packages

Same as express.md Step 2. Install `@forestadmin/agent` + the chosen datasource adapter + `dotenv`. Use the project's package manager.

## Step 3 — Set up environment variables

Same as express.md Step 3. Same env var list, same `.env` protocol (gitignore check, ask before overwriting, etc.).

## Step 4 — Create the agent setup file

Create `forest/index.ts` next to your NestJS sources. The function is **async** and **awaits** `.start()`, because the NestJS bootstrap context is async.

### Sequelize — TypeScript

```typescript
// forest/index.ts
import 'dotenv/config';

import { createAgent } from '@forestadmin/agent';
import { createSequelizeDataSource } from '@forestadmin/datasource-sequelize';

import type { INestApplication } from '@nestjs/common';

// Adjust this path to point to the project's Sequelize instance.
import sequelizeInstance from '../models';

export default async (nestApp: INestApplication) => {
  await createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET!,
    envSecret: process.env.FOREST_ENV_SECRET!,
    isProduction: process.env.NODE_ENV === 'production',
    typingsPath: './typings.ts',
    typingsMaxDepth: 5,
  })
    .addDataSource(createSequelizeDataSource(sequelizeInstance))
    .mountOnNestJs(nestApp)
    .start();
};
```

### Mongoose — TypeScript

```typescript
// forest/index.ts
import 'dotenv/config';

import { createAgent } from '@forestadmin/agent';
import { createMongooseDataSource } from '@forestadmin/datasource-mongoose';

import type { INestApplication } from '@nestjs/common';

// Adjust this path to point to the project's Mongoose connection.
import connection from '../mongoose-models';

export default async (nestApp: INestApplication) => {
  await createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET!,
    envSecret: process.env.FOREST_ENV_SECRET!,
    isProduction: process.env.NODE_ENV === 'production',
    typingsPath: './typings.ts',
    typingsMaxDepth: 5,
  })
    .addDataSource(createMongooseDataSource(connection))
    .mountOnNestJs(nestApp)
    .start();
};
```

### SQL / Prisma / TypeORM — TypeScript

```typescript
// forest/index.ts
import 'dotenv/config';

import { createAgent } from '@forestadmin/agent';
import { createSqlDataSource } from '@forestadmin/datasource-sql';

import type { INestApplication } from '@nestjs/common';

export default async (nestApp: INestApplication) => {
  await createAgent({
    authSecret: process.env.FOREST_AUTH_SECRET!,
    envSecret: process.env.FOREST_ENV_SECRET!,
    isProduction: process.env.NODE_ENV === 'production',
    typingsPath: './typings.ts',
    typingsMaxDepth: 5,
  })
    .addDataSource(createSqlDataSource(process.env.DATABASE_URL!))
    .mountOnNestJs(nestApp)
    .start();
};
```

### JavaScript variant

NestJS projects in pure JavaScript are uncommon. If the user is in that case, the templates in express.md Step 4 (JS variants) apply, with two changes:

- Replace `.mountOnExpress(expressApp)` with `.mountOnNestJs(nestApp)`.
- Drop the `module.exports = (expressApp) => createAgent(...)...start();` wrapper in favor of an `async` function `module.exports = async (nestApp) => { await createAgent(...)...start(); };`.

Verify with the user that NestJS-in-JS is actually their setup before producing JS-only code.

## Step 5 — Wire the agent into the NestJS bootstrap

Find the project's `main.ts` (the bootstrap entry, typically created by `nest new`). Add the Forest Admin setup call inside `bootstrap()`, **after** `NestFactory.create()` and **before** `app.listen()`:

```typescript
// main.ts
import 'dotenv/config';

import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import setupForestAdmin from './forest';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Forest Admin MUST initialize before app.listen()
  await setupForestAdmin(app);

  await app.listen(3000);
}
bootstrap();
```

Why this ordering: Forest Admin registers HTTP handlers under `/forest`. They must be wired into the Nest app **while it's being built**, not after it starts accepting requests.

If the project uses a non-default port or a non-trivial bootstrap (configuration providers, custom adapters, middleware/guards/interceptors set globally), preserve those calls — just slot `await setupForestAdmin(app)` between `NestFactory.create(...)` and `app.listen(...)`.

## Step 6 — Start the server

Same as express.md Step 6. NestJS projects typically use `npm run start:dev` (with auto-reload) or `npm run start`.

## Step 7 — Verify in the Forest Admin interface

Same as express.md Step 7 — including the "Request permission" browser security step, the full troubleshooting checklist, and the non-production instance handling via `FOREST_SERVER_URL`. All apply identically.

## Done

End of v1 onboarding flow for NestJS. For customizations, production deployment, or advanced troubleshooting, point the user to <https://docs.forestadmin.com/developer-guide-agents-nodejs>.
