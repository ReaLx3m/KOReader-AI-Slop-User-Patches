# Build with:
#   docker build --build-arg BOOKORBIT_TAG=v3.14.0 -t bookorbit:custom .
#
# PINNED to a release tag (BOOKORBIT_TAG): clones that exact tag, never `main`.
# To move to a new release, bump BOOKORBIT_TAG and rebuild.
#
# Thirteen local patches are applied, in this order:
#   1. bookorbit-server-expose-community-ratings.patch
#   2. bookorbit_server_series_memberships.patch
#   3. top-folder-comic-groups.patch (B3: Skeleton gets cover-aspect-ratio in folder rows; top folder cards and groups; the series sort also shows folder cards, loose books last in an open folder)
#   4. top-folder-scan-guard.patch (on top of 3: ignores live scan books in top folder mode)
#   5. top-folder-cover-size.patch (on top of 4: own cover size setting for top folder libraries)
#   6. selection-bar-set-field.patch (Set field button on the selection bar, defaults to Series)
#   7. bookorbit_server_topfolders.patch (KOReader catalog: catalogTopFolders capability, top-folders section, group filter)
#   8. bookorbit_server_topfolder_series.patch (KOReader catalog: catalogTopFolderSeries capability, series of one top folder, standalone books)
#   9. top-folder-search-label.patch (search results show the top folder name of a book in a groupByTopFolder library: library grid, list, table and command palette)
#  10. bookorbit_server_list_page_count.patch (KOReader catalog: list items carry pageCount)
#  11. bookorbit_server_discover_exclude_comics.patch (per-user "Keep comics out of Discover" setting: column + migration 0194, web toggle, Discover only; also drops the ledger rows of the old 0185/0186 at startup)
#  12. bookorbit_server_discover_book_count.patch (per-user "Books in Discover" setting, any number 4-50, default 20: column + migration 0195, web number field; replaces the fixed Discover size of 12)
#  13. top-folder-comics-search.patch (on top of 3 and 9: Comics section in search for matching top folders; a folder name alone no longer lists its books under Books)
# (Throttle / goodreads-waf / epub-dc-namespace patches are retired; see handoff.)

ARG NODE_IMAGE=node:26.15.1-alpine3.24@sha256:dd6f241b9c59c6b93629e3b597f4581a834bce342b9834a68cd6cb264abe113f
ARG BOOKORBIT_TAG

# Stage 0: clone the pinned tag fresh and apply the local patches.
# Upstream's Dockerfile assumes the build context is a checkout; this stage
# restores that shape so the patch applies before other stages copy from it.
FROM alpine/git:latest AS source
ARG BOOKORBIT_TAG
RUN test -n "$BOOKORBIT_TAG" || (echo "BOOKORBIT_TAG build arg is required" >&2 && exit 1)
RUN git clone --branch ${BOOKORBIT_TAG} --depth 1 https://github.com/bookorbit/bookorbit.git /src && \
    cd /src && git rev-parse HEAD > /commit-sha.txt && cat /commit-sha.txt
COPY bookorbit-server-expose-community-ratings.patch /tmp/ratings.diff
RUN cd /src && \
    git apply --check /tmp/ratings.diff && \
    git apply /tmp/ratings.diff
COPY bookorbit_server_series_memberships.patch /tmp/series.diff
RUN cd /src && \
    git apply --check /tmp/series.diff && \
    git apply /tmp/series.diff
COPY top-folder-comic-groups.patch /tmp/comic-groups.diff
RUN cd /src && \
    git apply --check /tmp/comic-groups.diff && \
    git apply /tmp/comic-groups.diff
COPY top-folder-scan-guard.patch /tmp/scan-guard.diff
RUN cd /src && \
    git apply --check /tmp/scan-guard.diff && \
    git apply /tmp/scan-guard.diff
COPY top-folder-cover-size.patch /tmp/cover-size.diff
RUN cd /src && \
    git apply --check /tmp/cover-size.diff && \
    git apply /tmp/cover-size.diff
COPY selection-bar-set-field.patch /tmp/selection-bar.diff
RUN cd /src && \
    git apply --check /tmp/selection-bar.diff && \
    git apply /tmp/selection-bar.diff
COPY bookorbit_server_topfolders.patch /tmp/topfolders.diff
RUN cd /src && \
    git apply --check /tmp/topfolders.diff && \
    git apply /tmp/topfolders.diff
COPY bookorbit_server_topfolder_series.patch /tmp/topfolder-series.diff
RUN cd /src && \
    git apply --check /tmp/topfolder-series.diff && \
    git apply /tmp/topfolder-series.diff
COPY top-folder-search-label.patch /tmp/search-label.diff
RUN cd /src && \
    git apply --check /tmp/search-label.diff && \
    git apply /tmp/search-label.diff
COPY bookorbit_server_list_page_count.patch /tmp/list-page-count.diff
RUN cd /src && \
    git apply --check /tmp/list-page-count.diff && \
    git apply /tmp/list-page-count.diff
COPY bookorbit_server_discover_exclude_comics.patch /tmp/discover-exclude-comics.diff
RUN cd /src && \
    git apply --check /tmp/discover-exclude-comics.diff && \
    git apply /tmp/discover-exclude-comics.diff
COPY bookorbit_server_discover_book_count.patch /tmp/discover-book-count.diff
RUN cd /src && \
    git apply --check /tmp/discover-book-count.diff && \
    git apply /tmp/discover-book-count.diff
COPY top-folder-comics-search.patch /tmp/comics-search.diff
RUN cd /src && \
    git apply --check /tmp/comics-search.diff && \
    git apply /tmp/comics-search.diff


FROM ${NODE_IMAGE} AS base
RUN npm install -g pnpm@12.30.1

# Stage 1: Build client
FROM base AS client-builder
WORKDIR /app

COPY --from=source /src/package.json /src/pnpm-workspace.yaml /src/pnpm-lock.yaml ./
COPY --from=source /src/patches/ ./patches/
COPY --from=source /src/packages/types/package.json ./packages/types/
COPY --from=source /src/client/package.json ./client/
RUN --mount=type=cache,id=pnpm,target=/root/.local/share/pnpm/store \
    pnpm install --filter client... --frozen-lockfile

COPY --from=source /src/packages/ ./packages/
# pnpm defaults verifyDepsBeforeRun to "install", so running a script
# re-installs first. Each stage installs its own filtered subset with a frozen
# lockfile, and no stage carries the whole workspace, so that
# re-install is both redundant and wrong: it resolves against a partial
# workspace. In the server stage it is fatal, because only server/ is present and
# the patches for packages it does not install then look unused.
# Vue's SFC compiler needs these declarations to resolve imported prop types.
RUN pnpm --config.verify-deps-before-run=false --filter @bookorbit/types run build

COPY --from=source /src/client/ ./client/
RUN pnpm --config.verify-deps-before-run=false --filter client run build-only

# Stage 2: Build server + create deploy bundle
FROM base AS server-builder
WORKDIR /app

COPY --from=source /src/package.json /src/pnpm-workspace.yaml /src/pnpm-lock.yaml ./
COPY --from=source /src/patches/ ./patches/
COPY --from=source /src/packages/types/package.json ./packages/types/
COPY --from=source /src/server/package.json ./server/
RUN --mount=type=cache,id=pnpm,target=/root/.local/share/pnpm/store \
    pnpm install --filter server... --frozen-lockfile

COPY --from=source /src/packages/ ./packages/
COPY --from=source /src/server/ ./server/
# A published image attests strictly whatever NODE_ENV says. `test -f` fails the build if the file moves.
RUN test -f server/src/modules/app-attest/release-build.ts && \
    printf 'export const RELEASE_BUILD: boolean = true;\n' > server/src/modules/app-attest/release-build.ts
# Local addition: nest build's type-check OOMs on Node's default (~2 GB) heap at v3.9.0.
RUN NODE_OPTIONS=--max-old-space-size=4096 pnpm --config.verify-deps-before-run=false --filter server run build

# pnpm deploy prunes dependencies but copies the whole package folder, including src/, test/ and
# the already-built dist/. Drop them so dist/ is not nested into itself and the sources stay out
# of the runtime image.
RUN pnpm --config.allow-unused-patches=true --filter server deploy --prod --legacy /deploy
RUN rm -rf /deploy/src /deploy/test /deploy/dist && cp -r /app/server/dist /deploy/dist
# Fails the build if the server that ships would take development attestation or unsigned requests.
RUN node -e "const p = require('/deploy/dist/modules/app-attest/app-attest.policy.js'); \
    const ios = p.appAttestPolicy('development'); \
    if (ios.allowDevelopment || ios.acceptUnsigned || p.androidKeyAttestPolicy('development').allowDevelopment) process.exit(1)"
# The migrator only reads the SQL files and meta/_journal.json; the per-migration snapshots are
# drizzle-kit generate inputs and make up most of this folder.
RUN mkdir -p /deploy/migrations && cp -r /app/server/src/db/migrations/. /deploy/migrations/ && \
    rm -f /deploy/migrations/meta/*_snapshot.json

# Stage 3: Runtime image
FROM ${NODE_IMAGE} AS runtime
WORKDIR /app

ARG APP_VERSION=dev
ARG BOOKORBIT_TAG
ENV APP_VERSION=${APP_VERSION}
ENV KOBO_CLOUDSCRAPER_PYTHON=/opt/bookorbit-python/bin/python
ENV KOREADER_PLUGIN_PATH=/app/koreader-plugin/bookorbit.koplugin
LABEL bookorbit.source.tag=${BOOKORBIT_TAG}

COPY --from=source /src/server/requirements/kobo-cloudscraper.txt /tmp/kobo-cloudscraper-requirements.txt

# pip is build-only here. Leaving it installed also leaves pip/_vendor/vendor.txt,
# which Trivy reads as installed msgpack and setuptools and fails the image scan on.
# font-liberation: poppler maps PDF fonts that are not embedded (Helvetica, Times, Courier) to
# system fonts. With none installed, pdftoppm drops that text, exits 0, and the cover is blank.
RUN apk upgrade --no-cache && \
    apk add --no-cache 'libexpat>=2.9.0-r0' poppler-utils font-liberation djvulibre util-linux su-exec ffmpeg python3 py3-pip tini tzdata && \
    python3 -m venv /opt/bookorbit-python && \
    /opt/bookorbit-python/bin/python -m pip install --no-cache-dir -r /tmp/kobo-cloudscraper-requirements.txt && \
    /opt/bookorbit-python/bin/python -m pip uninstall -y pip && \
    apk del py3-pip && \
    rm -f /tmp/kobo-cloudscraper-requirements.txt && \
    rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

ENV NODE_ENV=production
ENV PORT=3000

COPY --from=server-builder --chown=node:node /deploy ./
COPY --from=client-builder --chown=node:node /app/client/dist ./public
# The server reads its own translated text (achievements, monthly challenges) from the web's catalogs.
COPY --from=client-builder --chown=node:node /app/client/src/locales ./locales
COPY --from=server-builder --chown=node:node /app/server/entrypoint.sh /app/server/file-env.sh ./
COPY --from=source --chown=node:node /src/LICENSE /src/NOTICE /src/ADDITIONAL_TERMS.md ./
COPY --from=source --chown=node:node /src/server/bin/kepubify/ ./bin/kepubify/
COPY --from=source --chown=node:node /src/koreader-plugin/bookorbit.koplugin/ ./koreader-plugin/bookorbit.koplugin/
COPY --from=source --chown=node:node /src/server/vendor/foliate/ ./vendor/foliate/

RUN sed -i 's/\r$//' /app/entrypoint.sh /app/file-env.sh && chmod +x /app/entrypoint.sh /app/bin/kepubify/* && mkdir -p /books /data/covers /data/book-bucket /tmp && chown -R node:node /data /tmp

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD host="$(printf '%s' "${HOST:-}" | tr -d '[:space:]')"; \
      case "$host" in \
        ''|0.0.0.0) host=127.0.0.1 ;; \
        ::) host='[::1]' ;; \
        *:*) host="[$host]" ;; \
      esac; \
      wget -q -T 4 -O /dev/null "http://${host}:${PORT:-3000}/api/v1/health"

ENTRYPOINT ["/sbin/tini", "-s", "--"]
CMD ["sh", "/app/entrypoint.sh"]
