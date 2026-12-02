# Deploy and Host n8n on Railway

n8n is a workflow automation platform. You connect apps, APIs and AI
models into workflows that run on triggers, on schedules, or when you
call them. Version 2 is the maintenance line: new deploys get the
newest 2.x release, 2.50.6 today, via the floating "2" tag, which
stays inside the 2.x line.

This is the 2.x sibling of the n8n 3 template. The two differ by
version line only: same two services, same variables, same
regular-mode shape. n8n 3 is the current major, stable since
1 December 2026; the 2.x line is for workflows that still need the
legacy nodes version 3 removed, or for staying on 2.x while it
keeps receiving security fixes.

## About Hosting n8n

This template runs the official n8n image at the current 2.x
release, 2.50.6 today, stated on this page and in the repo, with a
Postgres database. Two services:

- **n8n**: the editor, the API and workflow execution. The only service
  with a public URL.
- **Postgres**: workflows, credentials and execution history, on their
  own volume. This is the state that matters, and it survives
  redeploys. Local files written inside the n8n container do not.

The version is the floating "2" tag, so new deploys always get the
newest 2.x release and never a 3.x build. The repo records the
version it resolved to on the last live test, and the version watch
retests each new 2.x release.

## Why Deploy

- You get n8n itself, not an unnamed version. The page and the repo
  state the exact version.
- The parts people usually get wrong are already set: the encryption
  key is generated, the public address is wired to your Railway domain,
  and execution data pruning is on, so the database does not grow
  without limit.
- It is a small, honest shape: two services, regular mode, no Redis,
  no worker fleet to feed. You pay for what this page describes.

## What is included

- n8n at the current 2.x release, 2.50.6 (see Status below), from
  the official image `n8nio/n8n`
- Postgres 18 with SSL, from Railway's own Postgres image, on a volume
- A generated encryption key for stored credentials
- Webhook and OAuth callback addresses wired to your Railway domain
- Task runners, on by default in n8n (JavaScript Code nodes; the
  Python runner is unverified on the current release)
- Execution data pruning: 14 days, at most 10,000 executions

## After you deploy

1. Wait until both services are green.
2. Open the n8n service's public URL.
3. Create the owner account. The first account created owns the
   instance, so do this promptly: the setup page is open to anyone who
   finds the URL first.
4. Open the **n8n** service in Railway, go to **Variables**, and copy
   `N8N_ENCRYPTION_KEY` somewhere safe outside Railway. The warning
   below explains why this cannot wait.
5. Build your first workflow, or import one.

## Back up the encryption key

Credentials you store in n8n are encrypted with `N8N_ENCRYPTION_KEY`,
generated for you at deploy time. Keep a copy of that value somewhere
safe, outside Railway. Never change it: if it changes or is lost, every
stored credential becomes unreadable, and a database backup cannot
recover them, because the backup holds the same encrypted data and the
key is not in it.

## Coming from n8n 1.x

The 2.x line is the maintenance line, so deploying it fresh involves
no breaking upgrade. If you are moving an existing 1.x instance to
this template, back up your database and your current encryption key
first. Support for 1.x ends on 31 December 2026, and 2.x keeps
security fixes for 12 months from December 2026, when 3.0 went
stable. This template is a fresh install; it does not migrate an
existing database. The sibling n8n 3 template is the path when you
are ready for the current major.

## Trade-offs, stated plainly

- **Regular mode only.** No queue mode, no workers, no Redis. One
  process serves the editor and runs every execution. That is the
  right default for most self hosted instances. Heavy parallel loads
  are the case for a worker setup, and this template does not pretend
  to be one.
- **Local files do not persist.** Workflows, credentials and execution
  history live in Postgres and survive redeploys. Files a workflow
  writes inside the n8n container are gone at the next redeploy; send
  anything you need to keep to storage outside the container.
- **Redeployed in early December? Read this.** n8n tagged 3.4.1 as
  stable on 1 December 2026, and for a short window this template's
  old tag served 3.x. If you redeployed then and your instance came
  up on 3.x, the move is one way: a database migrated by 3.x cannot
  go back to 2.x. Restore from a backup taken before the redeploy,
  or move forward to the n8n 3 template. New deploys from this page
  get 2.x only.
- **Live tested 2026-11-30 on 2.49.9.** Owner setup, webhook proof
  before and after an n8n-only restart. See Status below.
- **You run it.** Database backups, the encryption key backup, and
  watching disk use past the pruning window are yours.

## Status

This template uses the floating **"2"** tag (n8nio/n8n:2), so new
deploys always get the newest 2.x release and never a 3.x build. As
of 2026-12-02 that is **2.50.6**. The 2.x line is the maintenance
line: security fixes for 12 months from December 2026. The version
you are getting is always the newest 2.x release at deploy time; the
repo records the version it resolved to on the last live test.

## Common Use Cases

- Hand offs between apps: CRM updates, lead alerts, invoice filing
- Scheduled reports pulled from APIs into a sheet or a chat channel
- Webhook endpoints that glue services together
- AI workflows that summarize, classify and route messages with the
  model you choose

## Dependencies for n8n Hosting

- Postgres (included)
- Nothing else. Model provider keys are optional, and only needed for
  AI nodes.

### Deployment Dependencies

- [n8n repository](https://github.com/n8n-io/n8n)
- [n8n documentation](https://docs.n8n.io/)
- Template source: this repository
