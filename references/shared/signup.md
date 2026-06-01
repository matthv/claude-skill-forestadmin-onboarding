# Signing up and creating a Forest Admin project

This skill handles the entire installation in the user's code. The user's only job in the Forest Admin web app is to create an account and a project — the rest happens here, in their project.

## Step 1 — Create an account

Open <https://app.forestadmin.com/signup> and create an account (email/password or SSO).

## Step 2 — Create a project

After signing in, click **"Create a new project"**. Forest Admin walks the user through a setup wizard that asks about their stack, framework, ORM, and database. Tell the user upfront:

> "The wizard will ask you a few questions about your stack. You can answer to match your real project, or just pick anything that gets you to the end — this skill will reinstall everything in your actual code afterward. The only choice that matters is **'Within your app'** for the hosting mode, since that's what this skill covers."

## Step 3 — Have the user copy the FOREST_ENV_SECRET from the wizard

On the wizard's **"Setup environment variables"** step, Forest Admin displays an install command. The `FOREST_ENV_SECRET` is the long hex string at the end of that command — the wizard highlights it visually. Ask the user to copy that value and paste it into the conversation.

### What about `FOREST_AUTH_SECRET`?

For Rails, the user does **not** need to copy `FOREST_AUTH_SECRET`. The install generator creates one automatically when it writes the initializer. For Node frameworks, the wizard may display an auth secret explicitly — copy what's shown.

### If the user pastes the whole wizard command

That's fine too. Extract the `env_secret` from the end of the command and proceed. No need to ask them to re-paste.

### If the user already closed the wizard

The `env_secret` can be retrieved from the Forest Admin app in the project's settings (look for "Environments" or "Application secret"; the exact label varies in the UI).

## Step 4 — Hand off to the framework-specific reference

Once the credentials are noted, ignore everything else the wizard shows. Move on to the matching framework reference:

- **Express** → `references/nodejs/express.md`
- **NestJS** → `references/nodejs/nestjs.md`
- **Koa** → `references/nodejs/koa.md`
- **Fastify** → `references/nodejs/fastify.md`
- **Rails** → `references/ruby/rails.md`
