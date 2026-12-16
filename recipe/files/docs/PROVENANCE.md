# Provenance — OpenProject (`v17.9.8-CE-ubuntu24.04-r10`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/opf/openproject
- Revision built: `v17.9.8` (commit `3f94937cd2d24d053167c5fee25ff84934ea8ff2`)
- Source tree: `1738d060da84dfcada0b314c465a0547f1a456626c5ba849336d963267f96f25` over 23585 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-ruby`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1797444144` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/openproject:v17.9.8-CE-ubuntu24.04-r10` — index digest `sha256:eac437311e1d4120f36361f962b785d8b3b695adf37c58d516bf1836b14752e0` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:c3ea9f9b103f32cd02094b85114936b7fc37f9310570e5760b06366c95be2f12` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/openproject:v17.9.8-CE-ubuntu24.04-r10`

## Pinned inputs, and why

- 37 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 1, image digests 1, language runtimes and toolchains 2, dependency versions readystack sets 23, pins in the kit's dockerfiles 4, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 1).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r10.trail.json`, published beside this archive and signed with the release key (`ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r10.trail.json.sigstore`), and readable at https://readystack.dev/products/openproject/trail/v17.9.8-CE-ubuntu24.04-r10.

