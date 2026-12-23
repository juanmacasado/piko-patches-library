# Modifications

This is a modified version of [Piko Patches Library](https://github.com/crimera/piko-patches-library),
maintained at https://github.com/juanmacasado/piko-patches-library (branch `mount`). It is not
affiliated with or endorsed by the upstream authors.

Modifications Copyright (C) 2026 juanmacasado, licensed under the same terms as the library: the
GNU General Public License v3.0 or later, with the attribution term in [NOTICE](NOTICE). NOTICE is
kept exactly as upstream ships it.

## 2026-11-27

- Added `app.morphe.extension.crimera.mount.MountComponents`, which hosts extension activities and
  receivers in non-exported stock components so they work on mount (root) installs.
- The downloader folder picker and notification receivers route their intents through
  `MountComponents`.

## 2026-12-23

- This list moved here from NOTICE, which is again identical to upstream's.
- Added `.github/workflows/sync-upstream.yml`, which merges upstream releases into `mount` daily.

The full list of changes is in the git history of the fork.
