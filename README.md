# Kernel — GitHub Organization Disaster Backup

Copyright (c) CrCLARE Studio
Maintained by Linkest Foundation
SPDX-License-Identifier: MIT

Licensed under the MIT License. See the LICENSE file at the repository root
for the full permission notice and disclaimer.

Kernel is a self-hosted disaster-recovery mirror for GitHub organizations. It
runs a daily backup Action that enumerates every repository in a source
organization (public + private), snapshots code and metadata, publishes
versioned Releases, and keeps a public status page. If the primary
organization fails, snapshots can be recovered by request.

**Production instance:** <https://kernel.linkest.org> — the live status page
running on Linkest Foundation's own organization. Use it as a working
reference for what this deployment looks like.

This release ships four files at the repository root:

| File | Purpose |
|------|---------|
| `backup.yml` | The daily backup GitHub Action (place it at `.github/workflows/backup.yml` in your chosen repo) |
| `index.html` | The public, read-only backup status page (English only) |
| `LICENSE` | MIT license full text |
| `README.md` | This guide |

---

## How it works

1. **Daily run** — at 02:00 UTC every day (or on manual dispatch), the
   workflow enumerates every repository in the source organization.
2. **Snapshot** — for each repo it backs up code plus metadata: issues,
   pull requests, discussions, releases and assets, wiki, labels,
   milestones, attachments, repository settings, branch protection,
   rulesets, environments, webhooks, deploy keys, collaborators, teams,
   Actions permissions, and org-level settings.
3. **Git strategy (automatic per repo)** —
   - Full-history mirror clone when history size ≤ `GIT_FULL_MAX_MB`
     (default 500 MB).
   - If history exceeds the threshold, fall back to a `--depth 1` shallow
     snapshot (current code only, no history).
   - Metadata (issues / PRs / discussions / releases / wiki) is always
     backed up in full regardless of git mode. Each repo entry in the
     internal manifest carries `git_mode: "full" | "shallow"`.
4. **Publish** — one GitHub Release per run (tag `v<UTC timestamp>`) with
   one `.tar.gz` per repo; a private internal `manifest.json` to the
   private Backup repo; a public summary `manifest.json` to the public
   Website repo.
5. **Retention** — keep the latest N releases, delete older ones.

---

## Part 1 — Set up the backup Action

`backup.yml` ships at the repository root of this distribution. This
distribution repo does not itself run the backup — you place the file yourself
where Actions can run it.

### Repository layout expected (recommended)

Create a dedicated backup organization with three repos, split by purpose:

```
BACKUP_ORG/
  ├── Automation  (public)  — runs the backup workflow; holds backup.yml + secrets
  ├── Website     (public)  — public summary manifest.json (status page)
  └── Backup      (private) — internal manifest.json + Release assets
```

- **Automation (public)** — home for `backup.yml` and the Action secrets. Run
  the workflow here.
- **Website (public)** — serves the public summary manifest read by the status
  page.
- **Backup (private)** — stores the internal manifest and Release assets.

> If you do not want a separate Automation repo, put `backup.yml` in the public
> Website repo instead. Do **not** run the workflow from the private Backup
> repo: private repos have stricter Actions minutes limits.

### Where to put backup.yml

GitHub runs a workflow only from `.github/workflows/`. So in whichever repo you
choose (Automation, or Website if you skip Automation), place the file at:

```
.github/workflows/backup.yml
```

The file content is unchanged; only its location inside your chosen repo must
be `.github/workflows/backup.yml`.

### Required secrets

Settings → Secrets and variables → Actions → Repository secrets:

| Secret | Required | Description |
|--------|----------|-------------|
| `BACKUP_TOKEN` | yes | A personal access token. Either a classic PAT (`ghp_...`) or a fine-grained PAT (`github_pat_...`); do **not** mix the two styles. The preflight only checks that the token still authenticates (401 = expired / revoked / malformed); scope and permission level are yours to choose — grant whatever can read the source org and write the destination repos. |
| `BACKUP_TARGET_ORG` | yes | The source organization to enumerate and back up. Example: `MyOrg`. |
| `BACKUP_ORG` | yes | The destination organization holding the Backup and Website repos. Keep it isolated from the source org so a source-org outage does not take the mirror down with it. Example: `MyOrg-Backup`. |
| `BACKUP_PRIVATE_REPO` | yes | Private repo inside `BACKUP_ORG` storing the internal manifest and Release assets. Example: `Backup`. |
| `BACKUP_PUBLIC_REPO` | yes | Public repo inside `BACKUP_ORG` storing the public summary manifest (served by the status page). Example: `Website`. |

### Optional secrets

| Secret | Default | Description |
|--------|---------|-------------|
| `BACKUP_RETENTION` | `3` | Positive integer: maximum number of Releases to keep. Unset, blank, or non-numeric falls back to `3`. |
| `BACKUP_COMMIT_NAME` | `kernel-bot` | Git author name used when pushing manifests. |
| `BACKUP_COMMIT_EMAIL` | `kernel-bot@example.com` | Git author email used when pushing manifests. |

### Optional repository variable

Settings → Secrets and variables → Actions → Repository variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `GIT_FULL_MAX_MB` | `500` | Full-history size ceiling in MB. Repos whose mirror clone exceeds this are downgraded to `--depth 1` shallow snapshots. |

### Quick start

1. Create `BACKUP_ORG` with three repos: `Automation` (public, runs the
   workflow), `Website` (public, serves the status page + manifest), and
   `Backup` (private, holds internal manifest + Release assets). If you prefer
   to skip Automation, use `Website` as the workflow repo instead.
2. Drop `backup.yml` at `.github/workflows/backup.yml` in your workflow repo
   (Automation, or Website if you skipped Automation).
3. Add the required secrets above under Settings → Secrets and variables →
   Actions → Repository secrets of that workflow repo.
4. Trigger the workflow manually (`workflow_dispatch`) to verify; the daily
   02:00 UTC schedule then takes over.

> Do not run the workflow from the private Backup repo: private repos have
> stricter Actions minutes limits.
>
> Org admin endpoints (org webhooks, teams, rulesets, org secrets/variables)
> need owner/admin scope and will 403-skip without it (non-fatal).

---

## Part 2 — Set up the status page

`index.html` is a static, English-only, read-only overview. It fetches the
public summary `manifest.json` from the same origin and renders latest
backup time, repo count, frequency, retention, and the snapshot timeline.
It has no API, no login, and no download endpoint.

### Configure `SITE_CONFIG`

Edit the `SITE_CONFIG` block at the top of the `<script>`:

```js
const SITE_CONFIG = {
  siteName: "Projects Backup",            // top bar + browser tab title
  logoUrl: "logo.svg",                    // logo image URL (relative path or https://)
  recoveryEmail: "admin@example.com",     // "Request Recovery" mailto: target
  manifestUrl: "/manifest.json",          // public summary manifest path (same origin)
  copyrightHolder: "CrCLARE Studio",       // footer copyright holder
  homeUrl: ""                             // footer home link ("" to omit)
};
```

| Field | Meaning |
|-------|---------|
| `siteName` | Shown in the top bar and browser tab. |
| `logoUrl` | Logo image URL used in the top bar and hero. Relative path (e.g. `logo.svg`) or full `https://` URL. |
| `recoveryEmail` | Recovery mailbox; the "Request Recovery" button `mailto:` target. |
| `manifestUrl` | Public summary manifest path served from this origin (read-only). |
| `copyrightHolder` | Copyright holder printed in the footer. |
| `homeUrl` | Footer home link; leave `""` to omit. |

> The "Powered By Kernel" credit and its link to
> `https://github.com/Linkest-FDT/Kernel` are fixed and must not be changed.
> Remove the whole credit block only if you remove it entirely.

### Recovery flow

Recovery is granted by request only. The visitor emails the address in
`recoveryEmail`; after an administrator verifies identity and authorization,
the requested backup file is provided directly (email attachment for
smaller files, cloud storage for larger ones). The public page never serves
downloads itself.

---

## Not covered by backup · keep these yourself

The platform does not expose these values, or shows them only once at
creation. The mirror cannot store them — keep your own secure copy:

- **Secret plaintext values** — repository, organization, and environment
  Secrets are only readable by name; their actual values are never returned
  by the API.
- **Webhook signing secrets** — the secret used to sign incoming webhook
  payloads is shown once at creation and cannot be read back.
- **Deploy key private keys** — only the public key is backed up; the
  private key half of a deploy key never leaves your account.
- **OAuth App / GitHub App credentials** — client secrets, app private
  keys, and webhook secrets are displayed only once when created and cannot
  be re-read.
- **Billing, usage, and paid quota** — payment plans, usage limits, and
  billing records are not part of the repository mirror.
- **Already deleted data** — deleted issues, PRs, comments, and release
  assets are gone from the source and cannot be recovered from here.
- **Enterprise SAML SSO / SCIM** — enterprise identity configuration is
  outside the repository backup.

If any item above is lost, the disaster mirror cannot restore it. Rotate or
reissue through the provider before they expire, and store copies in your own
password manager or sealed vault.

---

## License

MIT. Full text is in the `LICENSE` file at the repository root. The short
copyright header (CrCLARE Studio / Maintained by Linkest Foundation /
SPDX-License-Identifier: MIT) appears inside each source file.
