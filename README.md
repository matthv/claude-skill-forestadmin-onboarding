# Forest Admin Onboarding — Claude Code Skill

A [Claude Code](https://claude.com/claude-code) Agent Skill that guides developers through their first Forest Admin integration — from signing up to seeing their data in the admin interface.

## Author

Created and maintained by **Matthieu Videaud** ([@matthv](https://github.com/matthv) · 10195400+matthv@users.noreply.github.com), developer at [Forest Admin](https://forestadmin.com).

## Status

Work in progress. v1 covers the "Within your app" installation mode for Node.js (Express, NestJS, Koa, Fastify) and Ruby on Rails. See [`ROADMAP.md`](./ROADMAP.md) for the full plan.

## Installation

Symlink the skill into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills
ln -s "$(pwd)" ~/.claude/skills/forestadmin-onboarding
```

Then open Claude Code inside your project and ask something like *"Add Forest Admin to my Rails app"* or *"I just signed up for Forest Admin, what next?"*. The skill activates automatically.

## What the skill does

It detects your stack (Node.js or Ruby on Rails) and walks you through:

1. Signing up at [app.forestadmin.com](https://app.forestadmin.com)
2. Installing the Forest Admin agent SDK
3. Connecting to your database (via Sequelize, Mongoose, SQL, Prisma, TypeORM for Node — ActiveRecord for Rails)
4. Running locally and verifying that your data appears

## License

MIT — see [`LICENSE`](./LICENSE).
