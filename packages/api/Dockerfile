# -----------------------------------------------------------------------------
# Nodea API — single-stage Node 24 + pnpm.
#
# The API runs TypeScript directly via `tsx` (see `packages/api/package.json`
# → `start`), so there is no dedicated compile step. Migrations run once on
# container start before the HTTP server boots.
# -----------------------------------------------------------------------------
FROM node:24-alpine

# Patch the base-image OS packages the Docker-build Trivy gate flags HIGH
# (e.g. busybox CVE-2026-124747): node:24-alpine lags behind the alpine
# repo's security fixes. Same blanket upgrade as packages/web/Dockerfile.
# Runs as root, before the USER switch below.
RUN apk upgrade --no-cache

WORKDIR /app

# pnpm (via corepack) installs the workspace at build time; neither npm
# nor pnpm runs at runtime (see CMD). Stripping the bundled npm out of
# the image removes its own vendored dep tree (where Trivy keeps
# flagging things like picomatch CVE-2026-33671 we can't override) and
# reduces the image's attack surface by a small but free margin.
RUN corepack enable && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

# Ensure pnpm installs devDeps (`tsx`, `drizzle-kit`) regardless of any
# stray NODE_ENV=production in the build env. Reset to `production` AFTER
# install (below) so the install-time value never becomes the runtime
# default.
ENV NODE_ENV=development

# Build-time metadata surfaced by `GET /version`. Pass these from CI :
#   docker build \
#     --build-arg BUILD_COMMIT="$(git rev-parse HEAD)" \
#     --build-arg BUILD_BRANCH="$(git rev-parse --abbrev-ref HEAD)" \
#     --build-arg BUILD_DATE="$(date -Iseconds)" \
#     ...
# All three default to `unknown` so a manual `docker build` (without
# the args) still produces a runnable image — `/version` just reports
# `unknown` for the missing fields.
ARG BUILD_COMMIT=unknown
ARG BUILD_BRANCH=unknown
ARG BUILD_DATE=unknown
ENV BUILD_COMMIT=${BUILD_COMMIT}
ENV BUILD_BRANCH=${BUILD_BRANCH}
ENV BUILD_DATE=${BUILD_DATE}

# Root config needed by the workspace + api tsconfig.
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json tsconfig.base.json ./
COPY packages ./packages

# Drop the pnpm that corepack fetched for this install (in root's
# cache) in the same layer: it vendors its own dep tree (tar, undici,
# …) that Trivy flags and that we can't patch, and nothing needs it
# once node_modules is on disk. The `pnpm` shim stays, so an operator's
# `docker compose exec api pnpm …` still works (corepack fetches pnpm
# on demand into the `node` user's cache); the documented admin
# commands call node directly instead.
RUN pnpm install --frozen-lockfile --prod=false \
    && rm -rf /root/.cache/node/corepack

# Fail-secure runtime default (audit 2026-06 passe 2, 3.12). The image
# runs `tsx` at runtime, but devDeps are already on disk from the install
# above — NODE_ENV no longer needs to be `development` past this point.
# Baking `development` into the runtime meant any deploy that forgot to
# set NODE_ENV (anything but the repo's own compose, which overrides to
# `production`) ran with the dev posture : credentialed localhost CORS
# accepted, the SMTP→console email fallback allowed, etc. Default to
# `production` here so a bare `docker run` is safe ; compose / dev still
# override freely.
ENV NODE_ENV=production

# OPS-03 : drop privileges before the long-running process starts.
# The official `node:24-alpine` image already ships a `node` user
# (UID 1000). We chown the workspace + the pnpm store so the
# unprivileged process can read them, then switch via USER. The
# api binds on 3000 (unprivileged port) so no CAP_NET_BIND_SERVICE
# is needed. Migrations also run as `node` — Drizzle just needs
# DB credentials, no host privileges.
RUN chown -R node:node /app
WORKDIR /app/packages/api
USER node

EXPOSE 3000

# Apply any pending migration, then start the HTTP server. The image is
# deterministic across restarts: if every migration is already applied the
# migrate step is a no-op.
#
# Equivalent to the api's `db:migrate:docker` / `start:docker` scripts
# (keep them in step), called through node directly rather than `pnpm run`:
# - no pnpm at boot: the build-time copy is gone (see the install step),
#   and the `node` user's corepack cache is empty, so `pnpm` here would
#   fetch pnpm from the npm registry on every fresh container.
# - `exec` makes the server PID 1, so `docker stop`'s SIGTERM goes straight
#   to its shutdown hook and the drain completes (« http server closed »,
#   exit 0). Under `pnpm start:docker`, pnpm relayed the signal but exited
#   (ELIFECYCLE, exit 1) as soon as the server got it, tearing the
#   container down before the drain finished.
# The env comes from compose, not a `.env` file, so neither command passes
# `--env-file-if-exists` (it would only log « not found » at every boot).
CMD ["sh", "-c", "node --import tsx/esm src/db/migrate.ts && exec node --import tsx/esm src/index.ts"]
