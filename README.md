# n8n 2 on Railway

Railway template for n8n 2 (pinned release in `N8N_VERSION`, currently
2.49.8, the newest stable 2.x tag), the workflow automation platform
from n8n GmbH. The version is pinned to an exact tag and stated up
front, here and on the template page. A redeploy never pulls a surprise
upgrade.

This is the stable-line sibling of the n8n 3 draft
(`n8n-3-railway-template`). The two templates differ by pin only: same
two services, same variables, same regular-mode shape. n8n 2 is the
line for users who want the current stable release; n8n 3 is the
breaking next major, still in pre-release at the time of writing.

The deployer guide is [TEMPLATE_OVERVIEW.md](TEMPLATE_OVERVIEW.md). The
template definition is [template.json](template.json).

## What you get

Two services:

- **n8n**: the official image, `n8nio/n8n` at the pinned tag, serving
  the editor and the API on port 5678. It carries no volume, on purpose:
  the live test on the sibling template showed Railway mounts volumes
  root owned while n8n runs as an unprivileged user, so a volume on its
  data directory crash loops the app. Everything worth keeping lives in
  Postgres instead. Local files written inside the n8n container do not
  survive a redeploy.
- **Postgres**: Railway's Postgres 18 image. Workflows, credentials and
  execution history live here, on their own volume.

n8n can run on its built in SQLite database. This template uses Postgres
instead, because Postgres is what n8n itself recommends once an instance
holds real workflows, and because execution history grows fast.

## The defaults, and why

- **Encryption key generated at deploy.** n8n stores the credentials you
  give it (API keys, OAuth tokens) encrypted with `N8N_ENCRYPTION_KEY`.
  The template generates a random key at deploy time. Read the warning
  below before you do anything else.
- **Public address wired for you.** `N8N_HOST`, `N8N_PROTOCOL` and
  `N8N_WEBHOOK_URL` point at your Railway domain, so webhooks and OAuth
  callbacks work from the first boot with nothing to edit. If you attach
  a custom domain later, update all three.
- **Proxy, cookie and bind settings set for Railway.** `N8N_PROXY_HOPS=1`
  and `N8N_SECURE_COOKIE=true` match the single HTTPS proxy Railway puts
  in front of the app, and `N8N_LISTEN_ADDRESS=0.0.0.0` makes the app
  reachable through the gateway. The live test on the sibling template
  proved the last one the hard way: on the default bind the app
  reported ready and the gateway still returned 502.
- **Task runners on by default.** n8n 2 runs Code node work in separate
  runner processes by default; there is no variable to set. The
  JavaScript runner works on the official image. The Python runner was
  not verified on this pin (on the sibling's 3.3.0 test it did not start
  in internal mode, because the official image carries no Python);
  treat Python Code nodes as unverified here, not as proven to work.
- **Execution data pruning on.** Every run writes execution data to
  Postgres. Left alone, that table grows until the database is the
  biggest cost of the install. Pruning keeps 14 days and at most 10,000
  executions (`EXECUTIONS_DATA_PRUNE`, `EXECUTIONS_DATA_MAX_AGE=336`,
  `EXECUTIONS_DATA_PRUNE_MAX_COUNT=10000`). Raise the numbers if you
  need longer history, and know that you are trading disk for history.
- **Timezone set to UTC.** `GENERIC_TIMEZONE` controls schedules and
  timestamps. UTC is a neutral default, not a recommendation. Set it to
  your own timezone before you build schedules that fire at local times.

## Back up the encryption key

This is the one warning that matters.

Everything n8n stores for you is encrypted with `N8N_ENCRYPTION_KEY`,
which lives on the n8n service under Variables. Copy it somewhere safe
outside Railway on the day you deploy.

If the key is lost or changed, every stored credential becomes
unreadable. There is no recovery path. A database backup does not help,
because the backup holds the same encrypted data and the key is not in
it. Workflows survive; the credentials inside them do not, and each one
has to be entered again by hand.

## Coming from n8n 1.x

n8n 2 is the current stable line, so there is no breaking upgrade
involved in deploying it fresh. If you are moving an existing 1.x
instance to this template, back up your database and save your current
encryption key first. This template is a fresh install; it does not
migrate an existing database for you.

n8n ends support for 1.x on 31 December 2026. Version 2 keeps security
fixes for 12 months after 3.0 stable ships, so staying on the 2.x line
is an option with a deadline, not a permanent choice. The sibling
n8n 3 template is the path when you are ready for the next major.

## What is not included

**Queue mode and workers are not in this template.** n8n runs in regular
mode: one process serves the editor and runs every execution.

That is a deliberate choice, not a missing feature. Regular mode is one
service to watch, one place logs go, and no Redis to run or pay for. It
is the right default for most self hosted instances, and it is the mode
where every n8n feature behaves the way the docs describe. If you
outgrow it, you will know from execution times, and moving to workers
later is a change to a working install, not a rescue of a broken one.

**No volume on the n8n service.** Some other n8n templates on Railway
mount a volume on the n8n data directory and work around the root
owned mount with a start command that hands the directory to the
`node` user. This template does not do that: the 2026-11-23 live test
on the sibling template showed a volume on the data directory crash
loops the app with a permission error on its config file, and the
workaround is one more moving part in the deploy path. Workflows,
credentials and execution history live in Postgres, which is what
needs to persist; local files inside the n8n container do not survive
a redeploy either way.

## Status

Current pin: **2.49.8**, the newest non-prerelease 2.x tag, published
2026-11-27. This template is a DRAFT until Ahmed says publish.

## Live verification

No live Railway deploy has run on this pin yet. The sibling n8n 3
draft passed a live test on 2026-11-23 (pin 3.3.0, throwaway project,
deleted after): both services online, owner setup completed, a webhook
workflow returned its marker JSON, and a restart kept everything.
That test covers the shape of this template, which is identical, but
it is not a pass for this image. This pin gets its own fresh live test
before the template is published.

## Update policy

The version is pinned to an exact tag, in `N8N_VERSION` and in
`template.json`. It never floats. A bump is a deliberate change: update
both places, record the new index digest, check the release notes for
anything that touches the database, the encryption key or execution
behavior, run a live test deploy, and republish only after the test
passes. This template tracks the 2.x stable line; 3.x pins belong in
the sibling repo.

## License

The template files in this repo are Apache-2.0. See
[LICENSE](LICENSE) and [NOTICE](NOTICE). n8n itself is a product of
n8n GmbH under the Sustainable Use License; this repo contains no n8n
code and only references the official public Docker image. This is a
community template; it is not made, endorsed or supported by n8n GmbH.
