# Rules for this repo

- **Never commit a real secret.** No real `N8N_ENCRYPTION_KEY`, Postgres
  password, or any other credential in any file, including tests,
  examples and the compose test file. Values in `template.json` are
  `secret()` expressions or references to them; test files use obvious
  placeholder values only. Run a secret scan before every push.
- **Pinned upstream image only.** The n8n service references the official
  image `docker.n8n.io/n8nio/n8n` at the exact tag in `N8N_VERSION`.
  Never float to `latest` or any moving tag. This repo ships no n8n
  code; it only references the official public image.
- **Stable 2.x line only.** This template tracks the n8n 2.x stable
  line. The pin in `N8N_VERSION` is always the newest non-prerelease
  2.x tag, verified live against the Docker Hub registry at pin time.
  Never pin a 3.x tag here: the 3.x line lives in the sibling repo
  `n8n-3-railway-template`. The two templates differ by pin only — same
  services, same variables, same regular-mode shape.
- **Patches are a pin bump plus a retest.** A new 2.x patch means:
  update `N8N_VERSION` and `template.json`, record the new index
  digest, check the release notes for anything that touches the
  database, the encryption key or execution behavior, run a live test
  deploy, and republish only after the test passes.
- **No push, publish or deploy from this repo.** Pushing to GitHub,
  publishing or updating the Railway template, and test deployments are
  separate, human-approved steps. Build and validate locally only.
  This template is a DRAFT until Ahmed says publish.
- **Honesty in docs.** State plainly that the pin is the stable 2.x
  tag, and state plainly that this variant has had no live Railway
  test yet on its own pin: the 2026-11-23 live test ran on the sibling
  n8n 3 draft (pin 3.3.0) with the identical shape, which is evidence
  about the shape, not a pass for this image. State regular-mode-only
  plainly: no queue mode, no workers. Never claim a live verification
  that has not run.
