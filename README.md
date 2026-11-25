# OpenProject: ReadyStack build kit

The offline build kit for the Docker image `readystack/openproject:v17.9.8-CE-ubuntu24.04-r2`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v17.9.8-CE-ubuntu24.04-r2](https://github.com/readystack-dev/openproject/releases/tag/v17.9.8-CE-ubuntu24.04-r2)
- Image: [`docker.io/readystack/openproject:v17.9.8-CE-ubuntu24.04-r2`](https://hub.docker.com/r/readystack/openproject/tags), manifest digest `sha256:a20cc9adede1a9665cc4afc76c548b938cb098d7f4e7209755e6b08a52e378b9`
- Product page: https://readystack.dev/products/openproject
- Source and build recipe: https://readystack.dev/products/openproject/recipe
- Build trail: https://readystack.dev/products/openproject/trail/v17.9.8-CE-ubuntu24.04-r2
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=openproject

## The image

Two containers from this one image, plus your PostgreSQL: the web server (default command, Puma on port 8080, non-root user app) and the background worker (`./docker/prod/worker`, good_job). Both are required: jobs never run without the worker. A one-time seeder (`./docker/prod/seeder`) prepares an empty database. No PostgreSQL, memcached, Redis, Apache or hocuspocus inside the image.

## Who uses OpenProject and why

Teams and organisations that plan and track projects and want their project data on their own servers.

OpenProject is web-based project management software for tasks, bugs, roadmaps, Gantt-chart scheduling, time tracking, wikis and meeting minutes in a single platform.

A typical use: A public agency runs several projects whose deadlines depend on each other. In OpenProject each project's work is planned on a Gantt chart, team members log the time they spend, meeting minutes sit next to the tasks, and the data stays on the agency's own servers.

From the upstream project's own description: https://github.com/opf/openproject.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-11-25 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 157 packages with copyleft licences (CDDL, GPL, LGPL, MPL), 146 of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`app`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-11-25; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/openproject.

OpenProject is distributed under its upstream licence (GPL-3.0-only); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v17.9.8-CE-ubuntu24.04-r2 release](https://github.com/readystack-dev/openproject/releases/tag/v17.9.8-CE-ubuntu24.04-r2): `ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r2.tar.gz` (1012.1 MB), SHA-256 `82567581a31a68607aa2b0ad4452ad3e6c0384b21023896f5d647d430b066c56`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r2.rebuild.json.sigstore ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r2.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r2.tar.gz
cd v17.9.8-CE-ubuntu24.04-r2
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-openproject-v17.9.8-CE-ubuntu24.04-r2.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/openproject/recipe. The complete kit is the release download. Each release is a tag here.

— ReadyStack · https://readystack.dev
