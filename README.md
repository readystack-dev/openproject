[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fopenproject-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/openproject) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/openproject)](https://hub.docker.com/r/readystack/openproject) [![Grade at release](https://img.shields.io/badge/grade%20at%20release-A%20%2894%25%29-2ea44f)](https://readystack.dev/products/openproject) [![Signed: cosign](https://img.shields.io/badge/signed-cosign-2ea44f)](https://readystack.dev/keys/cosign.pub) ![SBOM: SPDX](https://img.shields.io/badge/SBOM-SPDX-2ea44f) ![Provenance: SLSA v1](https://img.shields.io/badge/provenance-SLSA%20v1-2ea44f) ![Offline rebuild: verified](https://img.shields.io/badge/offline%20rebuild-verified-2ea44f)

# OpenProject: ReadyStack build kit

The offline build kit for the Docker image `readystack/openproject:v17.9.8-CE-ubuntu24.04-r11`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v17.9.8-CE-ubuntu24.04-r11](https://github.com/readystack-dev/openproject/releases/tag/v17.9.8-CE-ubuntu24.04-r11)
- Image: [`docker.io/readystack/openproject:v17.9.8-CE-ubuntu24.04-r11`](https://hub.docker.com/r/readystack/openproject/tags), manifest digest `sha256:932bbdbd703ffdbc6260654705ebc5521c5a7f413772dc1b3b02ad708eb309be`
- Product page: https://readystack.dev/products/openproject
- Source and build recipe: https://readystack.dev/products/openproject/recipe
- Build trail: https://readystack.dev/products/openproject/trail/v17.9.8-CE-ubuntu24.04-r11
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=openproject

## The image

Two containers from this one image, plus your PostgreSQL: the web server (default command, Puma on port 8080, non-root user app) and the background worker (`./docker/prod/worker`, good_job). Both are required: jobs never run without the worker. A one-time seeder (`./docker/prod/seeder`) prepares an empty database. No PostgreSQL, memcached, Redis, Apache or hocuspocus inside the image.

## Who uses OpenProject and why

Teams and organisations that plan and track projects and want their project data on their own servers.

OpenProject is web-based project management software for tasks, bugs, roadmaps, Gantt-chart scheduling, time tracking, wikis and meeting minutes in a single platform.

A typical use: A public agency runs several projects whose deadlines depend on each other. In OpenProject each project's work is planned on a Gantt chart, team members log the time they spend, meeting minutes sit next to the tasks, and the data stays on the agency's own servers.

From the upstream project's own description: https://github.com/opf/openproject.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-12-17 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 157 packages with copyleft licences (CDDL, GPL, LGPL, MPL), 146 of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`app`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-12-17; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/openproject.

OpenProject is distributed under its upstream licence (GPL-3.0-only); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v17.9.8-CE-ubuntu24.04-r11 release](https://github.com/readystack-dev/openproject/releases/tag/v17.9.8-CE-ubuntu24.04-r11): `ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r11.tar.gz` (1011.7 MB), SHA-256 `7d5abf6fcbbc80b99c2ef433718d3189ea288d14872d7429020ce455991e2c11`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r11.rebuild.json.sigstore ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r11.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r11.tar.gz
cd v17.9.8-CE-ubuntu24.04-r11
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r11.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/openproject/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
