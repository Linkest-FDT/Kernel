# RESTORE — Recovery Runbook

Copyright (c) CrCLARE Studio
Maintained by Linkest Foundation
SPDX-License-Identifier: MIT

Licensed under the MIT License. See the LICENSE file at the repository root
for the full permission notice and disclaimer.

This file: the recovery runbook. A snapshot that has never been restored is a
hypothesis, not a backup. Drill this procedure at least once a month against a
throwaway organization and log the result.

---

## Before you start

1. **Use a throwaway target org.** Never restore straight onto the live
   organization during a drill. Create a scratch org (or scratch repos) that
   can be deleted afterwards.
2. **Have a token with write scope on the target.** Reuse the same PAT shape
   described in the README (`repo` full scope on the destination).
3. **Pick the snapshot.** Find the release tag you want in the private Backup
   repo's `manifest.json` → `history[]` (or `latest`). Each entry carries
   `release_tag`, `published_at`, `repo_total`, and the per-repo list with
   `git_mode: "full" | "shallow"`.
4. **Download the assets.** From the matching GitHub Release
   (`v<UTC timestamp>`), pull every `<repo>.tar.gz` plus that run's
   `manifest.json`. Keep them in one working directory.

---

## Step 1 — Verify the snapshot

Do not unpack an unverified archive. Check the integrity before trusting it.

```bash
# List what you downloaded and record sizes against the manifest.
ls -lh ./packages

# If the release publishes a checksum sidecar, verify it:
sha256sum -c checksums.txt

# Otherwise, recompute and eyeball against the manifest's size_mb per repo.
sha256sum ./packages/*.tar.gz
```

A mismatch (missing file, wrong size, checksum drift) means the asset is
corrupted or truncated — re-download from the Release before continuing. Do
not force a restore on a bad archive.

## Step 2 — Unpack

Each `<repo>.tar.gz` contains one top-level folder named after the repo, with:

```
<repo>/
  repository/                 # the git clone (full mirror or depth=1)
  issues/  pulls/  discussions/  releases/  wiki/   # metadata exports
  attachments/                # issue / PR / discussion attachments
  settings/                   # repo.json, branches.json, branch_protection/,
                              # rulesets.json, environments/, webhooks.json,
                              # deploy_keys.json, collaborators.json, teams.json,
                              # actions_permissions.json, variables.json
_organization/                # org-level settings bundle (kind=org_settings)
```

```bash
mkdir -p ./restore
for f in ./packages/*.tar.gz; do
  tar -xzf "$f" -C ./restore
done
```

Detect each repo's git mode before re-pushing:

```bash
# shallow marker present?
find ./restore -path '*/repository/.git/shallow' -o -path '*/repository/shallow'
```

A hit means `git_mode: "shallow"`; no marker means `git_mode: "full"`. Cross
check against the manifest entry — they must agree.

## Step 3 — Re-push the code

The two modes take different actions. Pushing a shallow clone with
`--mirror` would silently drop history and is wrong.

### Full snapshot (`git_mode: "full"`)

The `repository/` folder is a bare-style mirror clone. Re-push it as a mirror:

```bash
cd ./restore/<repo>/repository
git remote add target "https://github.com/<SCRATCH_ORG>/<repo>.git"
git push --mirror target
cd -
```

`--mirror` pushes every branch, tag, and ref and mirrors the ref namespace.

### Shallow snapshot (`git_mode: "shallow"`)

`repository/` is a `--depth 1` checkout with no history. Do **not** use
`--mirror`. Push the current tree as a fresh import:

```bash
cd ./restore/<repo>/repository
git checkout --detach
# Re-point origin to the empty scratch repo and push HEAD as the default branch.
git remote add target "https://github.com/<SCRATCH_ORG>/<repo>.git"
git push target HEAD:main
cd -
```

History cannot be reconstructed from a depth=1 snapshot; the restored repo
starts from this point. That is expected — record it in the drill log.

## Step 4 — Re-import metadata

Code alone is not a recovery. Re-import the exported metadata into the
scratch repos. The exports are JSON; use the GitHub API or a migration tool
(`gh` CLI, `github-backup`, or your own script) to recreate:

- **Issues, comments, events, labels, milestones** — from `issues/`.
- **Pull requests, reviews, review comments, commits** — from `pulls/`.
- **Discussions** — from `discussions/`.
- **Releases and assets** — from `releases/` (re-upload binaries).
- **Wiki pages** — from `wiki/` (push as a wiki repo).
- **Attachments** — re-host or re-link from `attachments/`.
- **Settings** — apply `settings/repo.json`, `branches.json`,
  `branch_protection/`, `rulesets.json`, `environments/`, `webhooks.json`,
  `deploy_keys.json` (public keys only), `collaborators.json`, `teams.json`,
  `actions_permissions.json`, `variables.json` by hand or via API.

> Secret values, webhook signing secrets, deploy-key private halves, and
> OAuth / GitHub App credentials are never in the snapshot. Restore those
> from your own offline vault; the mirror cannot supply them.

## Step 5 — Reconcile against the manifest

This is the step that turns files into a verified restore.

1. Count restored code repos (exclude the `_organization/` settings bundle):

```bash
ls -d ./restore/*/ | grep -v '_organization' | wc -l
```

2. Compare to the manifest entry's `repo_total` / `repositories[]` count.
3. For each repo, confirm: code pushed, issues/PRs/discussions/releases
   re-imported, settings applied. Mark any gap in the drill log.
4. A restore counts as successful only when the repo count matches and no
   metadata category failed to re-import.

## Step 6 — Log the drill

Append a record to `restore-log.json` (keep it alongside the status page or
in the private Backup repo):

```json
{
  "drilled_at": "2026-12-05T02:00:00Z",
  "release_tag": "v20261205-020000",
  "target_org": "scratch-org",
  "repos_expected": 12,
  "repos_restored": 12,
  "metadata_ok": true,
  "failures": [],
  "status": "success"
}
```

Surface the last successful drill date on the public status page. If a drill
fails, fix the gap before advertising the mirror as recoverable.

---

## Recovery by request (production)

On a real outage, the visitor emails the `recoveryEmail` configured in
`index.html`. An administrator verifies identity and authorization, then
follows this runbook to a real (not scratch) target and delivers files
directly — small archives as email attachments, large ones via cloud storage.
The public status page never serves downloads itself.
