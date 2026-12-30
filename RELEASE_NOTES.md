# OpenProject v17.9.8 — ReadyStack release `v17.9.8-CE-ubuntu24.04-r15`

Generated 2026-12-30 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/openproject:v17.9.8-CE-ubuntu24.04-r15` (linux/amd64). Index digest `sha256:7482cbd050249d98d7dfb41c4634d7a03152f78f883bf8601ac3e09bf8097470` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:4c94c3ca0a0a41c9aadd0d6e465e49fc2fbb18bdb67918be3eab654490e7ff91` [`TARGET_DIGEST.txt`].
- **Upstream:** OpenProject v17.9.8 built from source at `v17.9.8` of https://github.com/opf/openproject — upstream notes: https://github.com/opf/openproject/releases/tag/v17.9.8 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `app`.
- **Build:** `source-rebuild-ruby`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v17.9.8-CE-ubuntu24.04-r14`.

## What changed in this release

- Upstream version unchanged (v17.9.8); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `msgpack` at least `1.8.7` (shipped: `1.8.8`)
  - `websocket-driver` at least `0.9.2` (shipped: `0.9.2`)
  - `websocket-extensions` at least `0.2.0` (shipped: `0.3.0`)
- OpenProject v17.9.8 is unchanged from the release this supersedes (v17.9.8-CE-ubuntu24.04-r14); this release rebuilds it. Changes: curl moves from 8.5.0-2ubuntu10.17 to 8.5.0-2ubuntu10.18 (UBUNTU-CVE-2026-8286); libcurl3t64-gnutls moves from 8.5.0-2ubuntu10.17 to 8.5.0-2ubuntu10.18 (UBUNTU-CVE-2026-8286); libcurl4t64 moves from 8.5.0-2ubuntu10.17 to 8.5.0-2ubuntu10.18 (UBUNTU-CVE-2026-8286). Settings, ports and data volumes are those of v17.9.8-CE-ubuntu24.04-r14: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-29)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `app` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/openproject:v17.9.8-CE-ubuntu24.04-r15` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Known default credential (upstream behaviour, kept):** `admin` / `admin` — upstream's default password for the administrator `admin` that the seeder (./docker/prod/seeder, rake db:seed) creates when OPENPROJECT_SEED_ADMIN_USER_PASSWORD is not set (config/constants/settings/definition.rb seed_admin_user_password, default "admin"; app/seeders/admin_user_seeder.rb). OpenProject forces a new password at the first sign-in unless OPENPROJECT_SEED_ADMIN_USER_PASSWORD_RESET=false (seed_admin_user_password_reset, default true). Measured on readystack/openproject@sha256:e2307444 (2026-10-20): a seeder run without the variable left admin with password admin, force_password_change true. Set OPENPROJECT_SEED_ADMIN_USER_PASSWORD for the seeder, and sign in before exposing the instance. Change it before exposing the service.
- **Before exposing this service:** If OPENPROJECT_SEED_ADMIN_USER_PASSWORD is not set when the seeder runs, the administrator `admin` gets the upstream default password `admin` (changed at first sign-in): set it, and sign in before exposing the instance.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:4c94c3ca0a0a41c9aadd0d6e465e49fc2fbb18bdb67918be3eab654490e7ff91`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against a container of this image started with `bash -c ./docker/prod/seeder && exec ./docker/prod/web` after the image name instead of the image's default command (`./docker/prod/web`) [`docs/validation/test-results.json`]. A container started the default way can answer differently.
- The cases are `GET /health_check` (200), `GET /login` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): Ships a known default credential (admin) [`RSD-openproject-d9e45a12f1`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/openproject:v17.9.8-CE-ubuntu24.04-r15
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

