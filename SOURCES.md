# Sources

The source repository these docs are written from, and the releases they have been checked
against. The Classic docs refresh in smatechnologies/landing-page (`automation/run-refresh.sh`)
reads this file, and the refresh (`automation/refresh-prompt.md` there) writes it. Nothing here is
published: the site mirrors `docs/`, `static/` and `sidebars.js` only.

## Source repository

- **Product:** OpCon Deploy
- **Repo:** https://github.com/Continuous-GHE/Deploy (private)
- **Integration branch:** `develop`. Code there is not documented until a release contains it.
- **A release is** a tag matching `^[0-9]+\.[0-9]+\.[0-9]+(\.[0-9]+)?$`.
- **Clone:** the automation's own, at `~/src/classic-sources/Deploy` unless `REFRESH_SOURCE`
  says otherwise. Cloned without a checkout and never written to. Never a developer's working clone.

## Release ledger

Every release listed here has been handled: documented by the refresh, or already covered by the
docs when the automation was installed. A release in the source that is **not** listed is a new
release, and the next run documents it. The refresh adds each version it documents, newest first.
**Never remove one**: the run would document that release again.

<!-- release-ledger:start -->
26.0.7
26.0.6
26.0.5
26.0.4
26.0.3
26.0.2
26.0.1
26.0.0
25.3.0
25.2.2
25.2.0
25.1
25.0.0
23.1.0
23.0.0
21.2.0
21.1.0
21.0.0
20.7.0
20.6.0
20.5.0
20.4.0
20.3.0
20.2.0
20.1.1
20.1.0
20.0.1
20.0.0
19.1.8
19.1.7
19.1.6
19.1.5
19.1.4
19.1.3
19.0.9
19.0.8
19.0.7
19.0.6
18.3.11
18.3.10
18.3.9
18.3.8
18.3.4
18.3.3
18.3.2
<!-- release-ledger:end -->

## Baseline (2026-12-18)

The automation was installed on 2026-12-18. The newest release in the release notes is **26.0.5**. Releases up to it are in the ledger.

**Released but not yet in the release notes.** These are left out of the ledger, so the first run
documents them, oldest first. The refresh removes each line once it is documented.

*None remaining: 26.0.6 and 26.0.7 were documented on 2026-12-18.*


The pages were **not** re-verified against the latest release at install. A full check does
that, and runs only when someone asks for it (`run-refresh.sh --repo <name> --full`).

**Setup note:** Release-notes headings read "Version 26.0.4".

## Upcoming on `develop`

Rewritten by each weekly full check: doc-impacting changes on `develop` that no release
contains yet. Early warning for writers, not documentation.

Checked 2026-12-18 at 26.0.7 (`26.0.7..origin/develop`, 3 commits):

- (no ticket, 6adf8f69e8) Database install: when the opcondeploy login already exists but the
  database is new, the install now creates the database user before adding role memberships, so
  it no longer fails. Likely page: `docs/release-notes.md` only.
- (no ticket, 4650c015d7) Database backup scripts write to the SQL Server instance's default backup
  folder unless `DeployBackupDirectory` is set; the installer writes the fully qualified server
  name for the Deploy database server and keeps the stored instance on upgrade. Likely pages:
  `docs/installation.md`, `docs/release-notes.md`.
- CON-3042: CI only, no doc impact.

**Removed from `docs/` as unreleased (restore when 27.0.0 ships).** Both changes are only on
`origin/feature/27.0.0-Develop`: in no release, and not yet on `develop`. The text is in git
history at 7ba4302 / 363fbcc / 4789789 in this repo.

- CON-2766 (CA-issued certificates for the Deploy - ImpEx2 connection): the whole page
  `docs/administration/using-ca-issued-certificates.md` (ImpEx2 `web.ssl.keystore.*` settings,
  `--sslCredentials`, migration steps) and its `sidebars.js` entry under Administration.
- CON-2802 (Delete button for transformation rules): in `docs/transformations/transformation-rules.md`,
  the Create/Edit bullet said it can also "delete exsiting transformation rules", and a bullet
  described selecting **Delete** in the **Create or edit a transformation** dialog, allowed only
  when no server or deployment references the rule. At 26.0.7 the editor refuses every delete.

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

- 2026-12-18 — **26.0.7** (previous: 26.0.6). Changed: none. The existing 26.0.7 release-notes
  section (CON-3187, embedded JRE updated to 17.0.21) matches the delta; no page states the
  embedded JRE version. No doc impact: version bump.

- 2026-12-18 — **26.0.6** (previous: 26.0.5). Changed: `docs/release-notes.md` (added a Fixes entry
  to the existing 26.0.6 section: an upgrade with no opcondeploy password entered keeps the existing
  password instead of failing; commit b1f0d3dc77, no ticket key). The existing CON-2953 entry
  matches the delta (JVM option disabling Base64 intrinsics in every shipped executable). No other
  page states the changed behavior. No doc impact: version bump.

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

_No coverage check has run yet._

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

*None yet.*
