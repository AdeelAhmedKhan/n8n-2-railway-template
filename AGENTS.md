# Rules for this repo

- **Never commit a real secret.** No real `N8N_ENCRYPTION_KEY`, Postgres
  password, or any other credential in any file, including tests,
  examples and the compose test file. Values in `template.json` are
  `secret()` expressions or references to them; test files use obvious
  placeholder values only. Run a secret scan before every push.
- **Floating "2" tag only.** The n8n service references the official
  image `n8nio/n8n:2` (Docker Hub). Ahmed's call 2026-12-02: float
  inside the 2.x line so new deploys always get the newest 2.x
  release (2.50.6 on 2026-12-02). Never use `stable` or `latest`:
  both followed 3.x when n8n tagged 3.4.1 stable on 2026-12-01,
  which is why this template left the `stable` tag. Never use `beta`
  or `next` (pre-releases, 3.5.1 on 2026-12-02). This repo ships no
  n8n code; it only references the official public image. The
  version watch checks Docker Hub tag digests daily; when the "2"
  tag moves, retest and record the new resolved version.
- **2.x maintenance line only.** This template tracks the n8n 2.x
  line, which receives security fixes for 12 months from Dec 2026.
  `N8N_VERSION` records the version the "2" tag resolved to on the
  last live test, verified against Docker Hub at test time. Never
  put a 3.x tag here: the 3.x line lives in the sibling repo
  `n8n-3-railway-template`. The two templates differ by version line
  only — same services, same variables, same regular-mode shape.
- **New 2.x releases are picked up automatically, then retested.**
  The floating `:2` tag moves on its own inside the 2.x line, so
  there is no pin bump to make. When the version watch reports a new
  2.x release, run a live test deploy, record the new resolved
  version in `N8N_VERSION` and the docs, and check the release notes
  for anything that touches the database, the encryption key or
  execution behavior.
- **No push, publish or deploy from this repo.** Pushing to GitHub,
  publishing or updating the Railway template, and test deployments are
  separate, human-approved steps. Build and validate locally only.
  Published 2026-11-30 at https://railway.com/deploy/n8n-2-1 (Ahmed
  said publish 2026-11-30).
- **Honesty in docs.** State plainly that the tag is the floating
  "2" tag inside the 2.x maintenance line, and keep the December
  2026 one-way redeploy warning on the page: a database migrated by
  3.x cannot go back to 2.x. Live tests PASSED 2026-11-30 on the old
  `stable` tag (resolved to 2.49.9, webhook n8n-2-stable-ok before
  and after an n8n-only restart), 2026-11-30 on the 2.49.8 pin
  (webhook n8n-2-pub-ok), and 2026-11-27 from the draft (project
  n8n-2-stable, webhook n8n-2-ok; project deleted by Ahmed
  2026-11-29). State regular-mode-only plainly: no queue mode, no
  workers. Never claim a live verification that has not run.
