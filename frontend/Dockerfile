# syntax=docker/dockerfile:1

FROM node:26.13.1-alpine AS builder
WORKDIR /app

RUN apk add --no-cache git openssh && npm install -g pnpm@12.18.0

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
RUN --mount=type=cache,target=/pnpm/store \
    pnpm install --frozen-lockfile --store-dir=/pnpm/store
COPY . .

ARG VITE_BACKEND_PUBLIC_URL
ARG VITE_VISUALIZER_URL
ARG VITE_FORTY_TWO_CLIENT_ID
ARG VITE_MEDIA_URL
ARG VITE_S3_REPLAYS_BUCKET_URL
ARG CURRENT_BRANCH
ENV CURRENT_BRANCH=$CURRENT_BRANCH

# A secret mount keeps the token out of the public image and its history.
RUN --mount=type=secret,id=github_token \
    GITHUB_TOKEN="$(cat /run/secrets/github_token 2>/dev/null || true)" \
    STATIC_BUILD=true \
    VITE_BACKEND_PUBLIC_URL="${VITE_BACKEND_PUBLIC_URL}" \
    VITE_VISUALIZER_URL="${VITE_VISUALIZER_URL}" \
    VITE_FORTY_TWO_CLIENT_ID="${VITE_FORTY_TWO_CLIENT_ID}" \
    VITE_S3_REPLAYS_BUCKET_URL="${VITE_S3_REPLAYS_BUCKET_URL}" \
    VITE_MEDIA_URL="${VITE_MEDIA_URL}" \
    pnpm run build

FROM nginx:1.31.10-alpine AS runner

EXPOSE 3000

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --chmod=755 assets-archive.sh /docker-entrypoint.d/40-assets-archive.sh
COPY --from=builder /app/dist/client /usr/share/nginx/html
