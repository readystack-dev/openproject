# OpenProject v17.9.8 — ReadyStack release `v17.9.8-CE-ubuntu24.04-r7`

Generated 2026-12-09 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/openproject:v17.9.8-CE-ubuntu24.04-r7` (linux/amd64). Index digest `sha256:cbae7ee20f353afe8989f492e7ebc19ff7078f4811fe7e8179907d2c94bc8eac` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:d4ad1038dc5de5af22a8432a8ab822511c8fe10ea4c12406b9320daa87ac26d9` [`TARGET_DIGEST.txt`].
- **Upstream:** OpenProject v17.9.8 built from source at `v17.9.8` of https://github.com/opf/openproject — upstream notes: https://github.com/opf/openproject/releases/tag/v17.9.8 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `app`.
- **Build:** `source-rebuild-ruby`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v17.9.8-CE-ubuntu24.04-r6`.

## What changed in this release

- Upstream version unchanged (v17.9.8); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `msgpack` at least `1.8.7` (shipped: `1.8.7`)
  - `websocket-driver` at least `0.9.2` (shipped: `0.9.2`)
  - `websocket-extensions` at least `0.2.0` (shipped: `0.3.0`)
- OpenProject v17.9.8 is unchanged from the release this supersedes (v17.9.8-CE-ubuntu24.04-r6); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (CVE-2026-136270); libc-bin moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (UBUNTU-CVE-2026-100290, UBUNTU-CVE-2026-115819, UBUNTU-CVE-2026-121758, UBUNTU-CVE-2026-124024, ...); libexpat1 moves from 2.6.1-2ubuntu0.8 to 2.6.1-2ubuntu0.9 (CVE-2026-139881, CVE-2026-141595, CVE-2026-141596, UBUNTU-CVE-2026-139881, ...); libicu74 moves from 74.2-1ubuntu3.2 to 74.2-1ubuntu3.3 (CVE-2025-5222, UBUNTU-CVE-2025-5222, USN-9584-1); libpq5 moves from 16.15-0ubuntu0.24.04.1 to 16.16-0ubuntu0.24.04.1 (CVE-2026-116303, CVE-2026-116304, CVE-2026-116306, CVE-2026-116307, ...). Settings, ports and data volumes are those of v17.9.8-CE-ubuntu24.04-r6: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-09)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `app` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/openproject:v17.9.8-CE-ubuntu24.04-r7` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Known default credential (upstream behaviour, kept):** `admin` / `admin` — upstream's default password for the administrator `admin` that the seeder (./docker/prod/seeder, rake db:seed) creates when OPENPROJECT_SEED_ADMIN_USER_PASSWORD is not set (config/constants/settings/definition.rb seed_admin_user_password, default "admin"; app/seeders/admin_user_seeder.rb). OpenProject forces a new password at the first sign-in unless OPENPROJECT_SEED_ADMIN_USER_PASSWORD_RESET=false (seed_admin_user_password_reset, default true). Measured on readystack/openproject@sha256:e2307444 (2026-10-20): a seeder run without the variable left admin with password admin, force_password_change true. Set OPENPROJECT_SEED_ADMIN_USER_PASSWORD for the seeder, and sign in before exposing the instance. Change it before exposing the service.
- **Before exposing this service:** If OPENPROJECT_SEED_ADMIN_USER_PASSWORD is not set when the seeder runs, the administrator `admin` gets the upstream default password `admin` (changed at first sign-in): set it, and sign in before exposing the instance.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:d4ad1038dc5de5af22a8432a8ab822511c8fe10ea4c12406b9320daa87ac26d9`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against a container of this image started with `bash -c ./docker/prod/seeder && exec ./docker/prod/web` after the image name instead of the image's default command (`./docker/prod/web`) [`docs/validation/test-results.json`]. A container started the default way can answer differently.
- The cases are `GET /health_check` (200), `GET /login` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): Ships a known default credential (admin) [`RSD-openproject-2d68f1ec4e`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/openproject:v17.9.8-CE-ubuntu24.04-r7
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

