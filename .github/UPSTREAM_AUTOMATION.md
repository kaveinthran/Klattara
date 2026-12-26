# Automatic original Klattara builds

This community fork tracks **RetroBunn/Klattara**, the original project. It checks upstream main at minute 37 of every hour, building and publishing only when the source commit has no complete published release. GitHub schedules can be delayed. These jobs use no Codex/model tokens and run on standard public-repository GitHub runners. No personal access token, paid runner or runtime AI service is needed.

- [Latest release](https://github.com/kaveinthran/Klattara/releases/latest)
- [Latest installer](https://github.com/kaveinthran/Klattara/releases/latest/download/klattara.nvda-addon)
- [Workflow status and manual run](https://github.com/kaveinthran/Klattara/actions/workflows/upstream-nvda.yml)

## Build and support

The add-on includes **both x64 and x86 DLLs** and preserves the upstream minimum NVDA **2019.3** and last-tested **2026.3** declarations. The Rust/static-CRT configuration, engine and driver remain upstream code. The automated community build changes only manifest packaging metadata: an increasing numeric community version, label and homepage.

The test setup is pinned in `nvda-test-sources.json`. The upstream builder builds the x64 DLL with stable Rust and the x86 DLL for `i686-win7-windows-msvc` with nightly Rust and `rust-src`. It runs the x64 driver suite against NVDA 2026.3 with Python 3.13, and the x86 suites against NVDA 2025.1 and 2024.4 with Python 3.11 and NVDA 2023.3 and 2019.3 with Python 3.7. The fork uses the pinned 2026.3 release in the builder's `nvda-master` folder to match the declared last-tested release. The launcher adapter routes each selector to the exact interpreter installed by setup-python. Release-mode Rust tests also run for the x64 workspace and for the engine and C interface on the standard i686 Windows target.

The package contains the manifest, synthesizer driver, settings plugin, both DLLs and the upstream licence files. Validation checks the exact payload and compares each entry to the build inputs. NVDA sources are test dependencies and are excluded from the add-on. The driver suites use real NVDA modules with stand-ins for runtime and audio services. Live installation, speech and the settings panel require separate verification.

## Releases and change information

Each upstream source commit gets an immutable `upstream-<full-SHA>` release. Community versions use `YEAR.MONTHDAY.RUN_NUMBER` (UTC), retaining the original upstream version and source commit in provenance and release notes. An interrupted draft retains its original numeric version and asset name across retries.

The public release title and versioned installer filename use the upstream version, such as Klattara 1.9.6 and `klattara-1.9.6.nvda-addon`. The manifest retains the increasing community version for NVDA updates. The existing 1.9.6 release also keeps its original versioned URL as a compatibility alias.

Every release attaches a versioned installer, stable klattara.nvda-addon alias, SHA256SUMS.txt, source.json, MIT licence, third-party notices, INSTALL.txt, full CHANGELOG.md and CURRENT_FEATURES.md. The first release includes all upstream commit messages; later releases include every full message since the previous successful automated build, plus comparison/diff links. CURRENT_FEATURES.md is an exact upstream README snapshot. Large notes remain complete in attachments if they exceed the inline-description budget.

## Permissions, failure and maintenance

Only trusted fork scripts run with write access in the sync/publish jobs. Upstream code runs in a separate read-only build job, with checkout credentials not persisted. Publish treats downloaded artifacts as data and revalidates the package, licences, both PE architectures, provenance and hashes. It uploads/verifies a draft before publication, then anonymously checks the public installer. All official actions are pinned by SHA, jobs have timeouts and runs are serialized.

The normal source merge preserves the fork-owned .github directory so upstream cannot replace privileged automation. Unresolved source conflicts fail rather than force-push. Existing public releases are preserved on failures; later hourly runs retry an unpublished source. A small status commit initially and at most every 28 days avoids GitHub's 60-day inactivity disabling. No hourly empty commits are created.

Use the workflow page to inspect failures, retry manually or disable the schedule. Future upstream package-layout/build/API changes may require maintenance. The stable download is the latest successful build; no local NVDA installation, settings or restart is automated.

## Mirror listing

The Serrebi mirror requires a distinct ID for an intentionally included fork. A separate optional pin uses kaveinthran-klattara and the versioned installer asset, retaining the package's compatibility declarations. The mirror's existing repackager changes the manifest ID for that listing. Inclusion requires maintainer acceptance and deployment; publishing a GitHub release alone does not establish live store inclusion.

## References

- [Original Klattara source](https://github.com/RetroBunn/Klattara)
- [GitHub scheduling rules](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)
- [Public-repository runner billing](https://docs.github.com/en/actions/concepts/billing-and-usage)
- [Job token permissions](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token)

## Branch discovery and replaced history

The check reads the exact `refs/heads/main` advertisement with `git ls-remote`, validates its full SHA and fetches that immutable commit. Release detection still requires a complete published `upstream-<SHA>` release and a matching tag; the fork HEAD and maintenance status file are not release baselines. A failed ref lookup fails the job rather than silently skipping a build.

If upstream replaces its entire Git history, the sync joins both histories with a normal merge commit and imports the exact new source snapshot outside `.github`, including source deletions. The fork's automation and old commits are retained; no force push is used. Ordinary source conflicts in related histories still stop for review. If the previous release commit is absent from a fresh upstream checkout, the changelog explicitly reports divergence and includes the complete current history.

To verify after an automation update, open the workflow page linked above, choose **Run workflow**, select **main**, and run it. The check summary must show the currently advertised upstream SHA. A missing or draft release must produce `build_needed=true` and run both build and publish jobs. A complete release must produce `build_needed=false` and skip those jobs. Verify the release's `source.json`, `upstream-<full-SHA>` tag and final public-download verification in the publish log. A green check-only run is not evidence of publication.

The hourly cron expresses the requested frequency, not a delivery guarantee. GitHub may delay or drop scheduled events under load. No external scheduler or additional credentials are configured.

## Release notes layout

Release pages show the download and NVDA requirement, then a newest-first index of upstream commit titles, followed by build verification. Full commit messages remain in the checksummed CHANGELOG.md attachment, with an overview and heading navigation in new builds. First builds describe included history. Replaced histories show the five most recent upstream entries and explicitly warn that the full history is not an all-new change list. Normal updates show up to twenty commit titles and link to the complete attachment.

After verifying an existing current-source release and its tag, the check job can migrate its old description once. It verifies the published changelog's size and SHA-256 before editing only the release body and verifies the response and unchanged assets. Already formatted descriptions are skipped without extra downloads or writes. Existing installers, attachments, tags and checksums are preserved.
