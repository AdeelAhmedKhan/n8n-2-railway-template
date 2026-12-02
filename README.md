# n8n 2 on Railway

Railway template for n8n 2 (current release in `N8N_VERSION`,
currently 2.50.6, the newest 2.x release), the workflow automation
platform from n8n GmbH. The image floats on the "2" tag, which stays
inside the 2.x line, and the resolved version is stated up front,
here and on the template page.

This is the 2.x sibling of the n8n 3 template
(`n8n-3-railway-template`). The two templates differ by version line
only: same two services, same variables, same regular-mode shape.
n8n 3 is the current major, stable since 1 December 2026; n8n 2 is
the maintenance line, for workflows that still need the legacy nodes
version 3 removed. It keeps security fixes for 12 months from
December 2026.

The deployer guide is [TEMPLATE_OVERVIEW.md](TEMPLATE_OVERVIEW.md). The
template definition is [template.json](template.json).

## What you get

Two services:

- **n8n**: the official image, `n8nio/n8n` at the floating "2" tag,
  serving the editor and the API on port 5678. It carries no volume, on purpose:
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

n8n 2 is the maintenance line, so there is no breaking upgrade
involved in deploying it fresh. If you are moving an existing 1.x
instance to this template, back up your database and save your current
encryption key first. This template is a fresh install; it does not
migrate an existing database for you.

n8n ends support for 1.x on 31 December 2026. Version 2 keeps security
fixes for 12 months from December 2026, when 3.0 went stable, so
staying on the 2.x line is an option with a deadline, not a permanent
choice. The sibling n8n 3 template is the path when you are ready for
the current major.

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

Current tag: **n8nio/n8n:2**, a floating tag inside the 2.x line
(Ahmed's call 2026-12-02), so new deploys always get the newest 2.x
release and never a 3.x build. As of 2026-12-02 it resolves to
**2.50.6**. The template is published at
https://railway.com/deploy/n8n-2-1 (published 2026-11-30).

Why the tag changed: n8n tagged 3.4.1 as stable on 1 December 2026,
so the old `stable` tag this template floated on began serving 3.x.
If you redeployed a 2.x instance between 1 December and this fix and
it came up on 3.x, that move is one way: a database migrated by 3.x
cannot go back to 2.x. Restore from a backup taken before the
redeploy, or move forward to the n8n 3 template.

## Live verification

Run on Railway on 2026-11-30, floating tag `n8nio/n8n:stable`, resolved
to **2.49.9**, from the PUBLISHED template page
(https://railway.com/deploy/n8n-2-1), in a throwaway project that was
deleted after the test:

- Both services came online. The n8n logs showed "Version: 2.49.9"
  and "Cluster aligned on version 2.49.9". The deployed image was the
  floating stable tag, and no healthcheck was set.
- The owner account setup completed and landed in the editor.
- A webhook workflow (Webhook trigger into a Set node) was saved,
  published, and called at its production URL. It returned exactly
  {"proof":"n8n-2-stable-ok"}, before and after an n8n-only restart.
- Memory at test time: about 608 MB for n8n, with an about 900 MB
  startup spike.

Run on Railway on 2026-11-30, pin 2.49.8, from the PUBLISHED template
page (https://railway.com/deploy/n8n-2-1), in a throwaway project that
was deleted after the test:

- Both services came online. The n8n logs showed "Version: 2.49.8"
  and the ready signal "Editor is now accessible via:" plus the public
  URL (2.49.8 does not log the literal 1.x line "n8n ready on 0.0.0.0,
  port 5678"). The deployed image was the exact digest pin, and no
  healthcheck was set.
- The owner account setup completed and landed in the editor.
- A webhook workflow (Webhook trigger into a Set node) was saved,
  published, and called at its production URL. It returned exactly
  {"proof":"n8n-2-pub-ok"}, before and after an n8n-only restart.
- Memory at test time: about 447 MB for n8n, with an about 880 MB
  startup spike and about 460 to 500 MB steady state.

Earlier run on Railway on 2026-11-27, pin 2.49.8, deployed from this
draft as project n8n-2-stable (deleted by Ahmed 2026-11-29): all checks
passed (owner setup, webhook proof n8n-2-ok before and after an
n8n-only restart).

## Update policy

The image is the floating tag `n8nio/n8n:2` in `template.json`. It
never sits on a fixed version: every new deploy pulls the newest 2.x
release, and the tag cannot cross into 3.x. `N8N_VERSION` records the
version the tag resolved to on the last live test, not a pin. When
the version watch reports a new 2.x release, run a live test deploy
and record the new resolved version. This template tracks the 2.x
maintenance line; 3.x pins belong in the sibling repo. Never put the
`stable`, `latest`, `beta` or `next` tags here: `stable` and `latest`
serve 3.x since 1 December 2026, and `beta` and `next` point at
pre-releases.

## License

The template files in this repo are Apache-2.0. See
[LICENSE](LICENSE) and [NOTICE](NOTICE). n8n itself is a product of
n8n GmbH under the Sustainable Use License; this repo contains no n8n
code and only references the official public Docker image. This is a
community template; it is not made, endorsed or supported by n8n GmbH.
