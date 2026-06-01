# Development

Notes for Forest Admin engineers maintaining this skill.

## Testing against a non-production instance

To test the skill against a non-production Forest Admin (e.g. the internal development environment), set `FOREST_SERVER_URL` in your test project's environment:

```bash
export FOREST_SERVER_URL=https://api.development.forestadmin.com
```

The skill detects this and adapts all URLs in its instructions automatically — no need to edit any reference file.

If your dev instance uses a self-signed certificate that the Rails agent refuses, you can temporarily set `NODE_TLS_REJECT_UNAUTHORIZED=0` in your test environment.

## Gotcha: dotenv-rails and FOREST_SERVER_URL load order

If you set `FOREST_SERVER_URL` in a `.env` file (loaded by `dotenv-rails`) instead of exporting it in your shell, the Forest Admin gem may capture the production default *before* `dotenv-rails` populates `ENV`. The agent then talks to production even though `.env` says otherwise.

This happens whenever `dotenv-rails` is required *after* the Forest Admin gems in the Gemfile, which is the default Rails layout.

### What the skill does (by default)

When running through the skill, Claude already applies fix #3 below automatically (it adds the `config.forest_server_url = ENV.fetch(...)` line to the generated initializer whenever dev-detection is active). So if you go through the standard skill flow, you shouldn't need to do anything yourself — the load-order trap is already neutralized.

The fixes below are listed for context (and for setups where you choose not to use the skill, or for cleanup if multiple devs in your team prefer a different approach).

### Pick one fix

1. **Move `dotenv-rails` to the top of the Gemfile** (the cleanest, recommended by dotenv-rails itself):

   ```ruby
   gem "dotenv-rails", groups: [:development, :test]

   # ... other gems further down ...
   gem "forest_admin_rails", ">= 1.0.0"
   ```

2. **Export `FOREST_SERVER_URL` in your shell** instead of `.env`:

   ```bash
   export FOREST_SERVER_URL=https://api.development.forestadmin.com
   bin/rails server
   ```

   No load-order concern, but the variable doesn't persist across shell sessions unless added to your shell config.

3. **Force-read the value in the initializer** (least clean, but works as a quick workaround):

   ```ruby
   # config/initializers/forest_admin_rails.rb
   config.forest_server_url = ENV.fetch('FOREST_SERVER_URL', 'https://api.forestadmin.com')
   ```

### How to verify

After install, run:

```bash
bin/rails runner 'puts ForestAdminRails.config[:forest_server_url]'
```

If it prints `https://api.forestadmin.com` while you expected the dev URL, you've hit this gotcha.

## Local install for testing

Symlink the skill into your global Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills
ln -s "$(pwd)" ~/.claude/skills/forestadmin-onboarding
```

Changes you make in the repo are picked up immediately by Claude Code — no need to reinstall.

## Adding a new framework reference

When adding a new framework (e.g. a new Node.js framework or another Ruby framework):

1. Add a new file under `references/<stack>/<framework>.md`, following the pattern of existing references (intro with prerequisites, numbered steps, troubleshooting, done).
2. Update `SKILL.md` in two places: the stack detection section and the routing section.
3. Update `ROADMAP.md` if it changes the supported matrix.
4. Test the new reference end-to-end on a real project before merging.

## Updating the supported matrix

The list of supported options is mirrored from the product onboarding wizard:

- **Hosting modes**: `in-app` (v1), `microservice` (v2), `cloud` (v3)
- **Node.js frameworks**: Express, NestJS, Koa, Fastify
- **Node.js ORMs**: Sequelize, Mongoose, SQL, Prisma, TypeORM
- **Ruby framework**: Rails
- **Databases**: PostgreSQL, MySQL, MariaDB, Microsoft SQL Server, MongoDB, MongoDB Atlas, Supabase

If the wizard adds or removes options in the product, update both the relevant skill references and `ROADMAP.md`.

## Releasing

When migrating this repo from a personal account to the Forest Admin organization on GitHub:

1. Confirm copyright in `LICENSE` is set to Forest Admin (already done).
2. Transfer the repo via GitHub UI.
3. Update the install snippet in `README.md` to reflect the new URL.
4. Consider publishing as a Claude Code marketplace plugin.
