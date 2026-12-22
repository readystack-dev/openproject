# GENERATED L-009 hermetic Ruby build (--network=none, SBOM+SLSA-attestation-producing).
# Compiles CRuby 4.0.10 from the vendored ruby-lang.org tarball and the native gems from vendor/cache, then
# copies Ruby + the installed bundle onto the pinned base with only runtime debs: no compiler, headers or Node.
FROM ubuntu:24.04@sha256:71ce974fca8456629225ce15108a7d8907a5a24da3afc1d45936d043dbf0d8eb AS rubybuild
ENV DEBIAN_FRONTEND=noninteractive LANG=C.UTF-8
RUN --mount=type=bind,source=vendored/debs,target=/tmp/debs --mount=type=bind,source=vendored/build-debs,target=/tmp/bdebs \
    set --; for f in /tmp/debs/*.deb /tmp/bdebs/*.deb; do [ -e "$f" ] && set -- "$@" "$f"; done; \
    for pass in 1 2 3 4 5; do [ $# -eq 0 ] || dpkg -i --skip-same-version "$@" >/dev/null 2>&1 && break; done; \
    dpkg --configure -a && bad= && for d in "$@"; do p=$(dpkg-deb -f "$d" Package) v=$(dpkg-deb -f "$d" Version); \
      case "$(dpkg-query -W -f='${Version} ${db:Status-Abbrev}' "$p" 2>/dev/null)" in "$v ii"*) ;; *) bad="$bad $p=$v" ;; esac; done && \
    { [ -z "$bad" ] || { echo "vendored debs not installed at their vendored version:$bad" >&2; false; }; }
ARG SOURCE_DATE_EPOCH=1797919627
ENV SOURCE_DATE_EPOCH=${SOURCE_DATE_EPOCH}
COPY vendored/ruby/ /tmp/ruby/
RUN cd /tmp/ruby && echo 'b53eef3371fa5d3e3b74340edcd015f06d5d8853968d4e539a5264fce41ed9f1  ruby-4.0.10.tar.gz' | sha256sum -c - && \
    tar -xzf ruby-4.0.10.tar.gz && cd ruby-4.0.10 && \
    ./configure --prefix=/usr/local --enable-shared --disable-install-doc --disable-install-static-library && \
    make -j"$(nproc)" && make install && \
    cd / && rm -rf /tmp/ruby && \
    find /usr/local/lib/ruby \( -name gem_make.out -o -name mkmf.log \) -delete && \
    ruby --version | grep -qF 'ruby 4.0.10'
COPY kitforge-ruby-gems.rb /tmp/kitforge-ruby-gems.rb
COPY vendored/ruby-gems/ /tmp/ruby-gems/
RUN ruby /tmp/kitforge-ruby-gems.rb install /tmp/ruby-gems json=2.21.2 && \
    find /usr/local/lib/ruby \( -name gem_make.out -o -name mkmf.log \) -delete && \
    rm -rf /tmp/ruby-gems /tmp/kitforge-ruby-gems.rb
WORKDIR /app
COPY vendored/openproject-src/ /app/
RUN bundle install --local --jobs "$(nproc)" && bundle check && \
    rm -rf vendor/cache vendor/bundle/ruby/*/cache && \
    find vendor/bundle \( -name '*.o' -o -name '*.a' -o -name mkmf.log -o -name gem_make.out \) -delete && \
    chmod -R go-w vendor/bundle && \
    bundle check
# the schema the vendor stage generated (source.schema_dump) is in the vendored tree: no database server here
RUN test -s db/structure.sql && test -s db/schema_cache.yml
RUN find vendor/bundle -path '*/gems/appsignal-*/ext/install.report' -delete
FROM ubuntu:24.04@sha256:71ce974fca8456629225ce15108a7d8907a5a24da3afc1d45936d043dbf0d8eb
ENV DEBIAN_FRONTEND=noninteractive LANG=C.UTF-8 RAILS_ENV=production RAILS_LOG_TO_STDOUT=1 RAILS_SERVE_STATIC_FILES=1 DOCKER=1 APP_USER=app APP_PATH=/app APP_DATA_PATH=/var/openproject/assets BUNDLE_WITHOUT=development:test USE_JEMALLOC=false PGVERSION=16 OPENPROJECT_EDITION=standard OPENPROJECT_INSTALLATION__TYPE=docker OPENPROJECT_ATTACHMENTS__STORAGE__PATH=/var/openproject/assets/files OPENPROJECT_RAILS__CACHE__STORE=file_store
RUN --mount=type=bind,source=vendored/debs,target=/tmp/debs \
    set --; for f in /tmp/debs/*.deb; do [ -e "$f" ] && set -- "$@" "$f"; done; \
    for pass in 1 2 3 4 5; do [ $# -eq 0 ] || dpkg -i --skip-same-version "$@" >/dev/null 2>&1 && break; done; \
    dpkg --configure -a && bad= && for d in "$@"; do p=$(dpkg-deb -f "$d" Package) v=$(dpkg-deb -f "$d" Version); \
      case "$(dpkg-query -W -f='${Version} ${db:Status-Abbrev}' "$p" 2>/dev/null)" in "$v ii"*) ;; *) bad="$bad $p=$v" ;; esac; done && \
    { [ -z "$bad" ] || { echo "vendored debs not installed at their vendored version:$bad" >&2; false; }; } && \
    rm -rf /var/lib/apt/lists/* \
           /var/log/dpkg.log /var/log/alternatives.log /var/log/apt /var/cache/ldconfig/aux-cache /var/cache/fontconfig
ARG SOURCE_DATE_EPOCH=1797919627
RUN groupadd -r app && useradd -r -g app -s /bin/sh -d /home/app -m app && \
    : "${SOURCE_DATE_EPOCH:?SOURCE_DATE_EPOCH must be set for a reproducible build}" && \
    sed -ri "s/^([^:]*:[^:]*):[0-9]*:/\1:$((SOURCE_DATE_EPOCH/86400)):/" /etc/shadow && \
    rm -f /etc/passwd- /etc/shadow- /etc/group- /etc/gshadow-
COPY --from=rubybuild /usr/local/bin/ /usr/local/bin/
COPY --from=rubybuild /usr/local/lib/ /usr/local/lib/
COPY --from=rubybuild --chown=app:app /app /app
RUN mkdir -p /var/openproject/assets /app/tmp /tmp/op_uploaded_files && chown -R app:app /var/openproject/assets /app/tmp /tmp/op_uploaded_files && \
    ldconfig && rm -f /var/cache/ldconfig/aux-cache && \
    ruby --version | grep -qF 'ruby 4.0.10'
LABEL org.opencontainers.image.title="OpenProject"
LABEL org.opencontainers.image.description="OpenProject built from source on Ubuntu 24.04 (upstream's slim shape): non-root Puma web; the same image runs the good_job worker; needs PostgreSQL"
LABEL org.opencontainers.image.version="v17.9.8-CE-ubuntu24.04-r13"
LABEL org.opencontainers.image.revision="3f94937cd2d24d053167c5fee25ff84934ea8ff2"
LABEL org.opencontainers.image.licenses="GPL-3.0-only"
LABEL org.opencontainers.image.source="https://github.com/readystack-dev/openproject"
LABEL org.opencontainers.image.vendor="ReadyStack.dev"
LABEL readystack.product="openproject"
LABEL readystack.edition="CE"
LABEL readystack.build_method="source-rebuild-ruby"
LABEL readystack.upstream.source="https://github.com/opf/openproject"
LABEL org.opencontainers.image.url="https://readystack.dev/products/openproject"
LABEL org.opencontainers.image.documentation="https://github.com/readystack-dev/openproject#readme"
LABEL org.opencontainers.image.authors="ReadyStack <contact@readystack.dev>"
HEALTHCHECK --interval=10s --timeout=30s --start-period=120s \
  CMD curl -fsS -o /dev/null http://127.0.0.1:8080/health_check || exit 1
USER app
WORKDIR /app
EXPOSE 8080
ENTRYPOINT ["./docker/prod/entrypoint-slim.sh"]
CMD ["./docker/prod/web"]
