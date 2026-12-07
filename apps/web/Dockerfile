# syntax=docker/dockerfile:1
# Imagem da Home: o build do Next roda aqui dentro, e o nginx serve o export.
# Contexto de build: a raiz do repositório (a web lê `docs/design/system/`).

FROM node:24.22.3-trixie-slim@sha256:4d00acb4bcc42c454c4eb801526f7ad7f772ea3bd4fd168c5cc2e384abcbb9d4 AS build
# Na `main`, a SBOM da imagem publicada cobre também este estágio, com as dependências da build.
ARG BUILDKIT_SBOM_SCAN_STAGE=true
WORKDIR /repo
ENV NEXT_TELEMETRY_DISABLED=1

# O pnpm vem da versão fixada em `packageManager`, a mesma da máquina e da CI.
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/web/package.json apps/web/
RUN npm install --global "$(node -p "require('./package.json').packageManager")"
# Sem scripts de instalação: o único liberado é o do lefthook, que instala os ganchos do git.
RUN --mount=type=cache,id=pnpm-store,target=/pnpm-store \
    pnpm install --frozen-lockfile --filter web --store-dir /pnpm-store --ignore-scripts

COPY docs/design/system docs/design/system
COPY apps/web apps/web
RUN pnpm --filter web build

# O commit entra depois do build, para não invalidar o cache do passo acima.
ARG COMMIT
RUN printf '%s' "$COMMIT" | grep -Eq '^[0-9a-f]{40}$' \
      || { echo "COMMIT precisa ser o SHA de 40 caracteres do commit" >&2; exit 1; } \
 && printf '{"commit":"%s"}\n' "$COMMIT" > apps/web/out/version.json

FROM ghcr.io/nginx/nginx-unprivileged:1.31.10-alpine-slim@sha256:9e566993fed30927f10e31dfceb22912b5390f1d8b475f7a804ae38d9fdeb69c
COPY apps/web/nginx/ /etc/nginx/conf.d/
COPY --from=build /repo/apps/web/out/ /usr/share/nginx/html/
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q --spider http://127.0.0.1:8080/ || exit 1
