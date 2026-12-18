# ROMD DAT data

Complete, uncompressed catalogs live at stable platform paths, such as
`redump/psx/discs.dat`. The signed latest index and RSS are served by this
repository's GitHub Pages site. RSS is a notification hint; ROMD verifies the
signed metadata and exact document bytes before reviewing an update.

The publishing implementation and platform definitions live in
[romd-dat-catalogs](https://github.com/MoonlarkStudios/romd-dat-catalogs).
The small caller workflow pins both that implementation and its tooling checkout
to the same commit. Update both pins together. Configure Pages for Actions and
follow the tooling repository's deployment runbook before enabling the schedule.
The existing root/online keys must be preserved when migrating an existing site.
Pull requests check the caller against the template at the pinned tooling revision.

## Acquisition and renewal

Daily acquisition runs No-Intro on a dedicated read-only macOS runner. The
Ubuntu publisher verifies its inputs, checks Redump, signs the directory and
deploys Pages. If two consecutive catalogs exhaust their attempts
with the same connection failure, the publisher skips that provider for the
rest of the run. See the
[runner runbook](https://github.com/MoonlarkStudios/romd-dat-catalogs/blob/main/docs/deployment.md#dedicated-no-intro-acquisition)
for the connectivity check and `DAT_NOINTRO_DEDICATED=false` fallback.

A separate check every four hours renews valid signed metadata when 18 hours
or less remain. It reuses the published commit and preserves provider health,
DAT bytes and check times.
Both schedules honor `DAT_PUBLISH_ENABLED` and share a single publication lock.

For manual dispatch, keep `renewal` set to `off` for acquisition or checkpoint
recovery. Use `if-due` to run the freshness check or `now` for an early renewal.
Expiry requires [verified checkpoint recovery](https://github.com/MoonlarkStudios/romd-dat-catalogs/blob/main/docs/deployment.md#publication-failure-and-pause).

Only extracted DAT changes produce data commits. Metadata renewal uses Pages
artifacts, without data-branch commits. Never force-push, rewrite commits,
enable Git LFS for DATs or trim history while signed indexes may reference
it. ROMD retains its installed document locally.

Keep credentials and private keys out of this repository. Qualify new sources
before enabling them. The [No-Intro SNES qualification](https://github.com/MoonlarkStudios/romd-dat-catalogs/blob/069bff51587ead4bcc62e6942af2bc8364ce3af0/docs/nointro-snes-qualification.md)
records an example of redistribution review and public catalog reconciliation.
