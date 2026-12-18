
# FRONTEND BUILD
FROM node:22-alpine AS frontend

WORKDIR /frontend

ARG FRONTEND_COMMIT=24ea55a39000204efad078196059eecffbbaf889

RUN apk add --no-cache git curl \
    && git clone https://github.com/YeonV/LedFx-Frontend-v2.git . \
    && git checkout "${FRONTEND_COMMIT}"

RUN corepack enable \
    && corepack prepare yarn@1.22.22 --activate

RUN yarn install --frozen-lockfile --ignore-scripts
RUN yarn buildledfx


# LEDFX SOURCE (CACHED SEPARATELY)
FROM alpine/git AS ledfx-source

ARG LEDFX_COMMIT=bbf514a380bb044fe3c6b4457af984a7dcc37239

RUN git clone https://github.com/LedFx/LedFx.git /LedFx \
    && cd /LedFx \
    && git checkout "${LEDFX_COMMIT}"


# RUNTIME
FROM ghcr.io/home-assistant/base-debian:trixie AS runtime

ENV PIP_BREAK_SYSTEM_PACKAGES=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    python3-dev \
    python3-pip \
    gcc \
    g++ \
    make \
    pkg-config \
    cmake \
    nginx \
    portaudio19-dev \
    libasound2-dev \
    libudev-dev \
    && rm -rf /var/lib/apt/lists/*

RUN python3 -m pip install --no-cache-dir uv


# COPY SOURCE
COPY --from=ledfx-source /LedFx /opt/LedFx


# SENDSPIN PATCH
RUN curl -fsSL \
    https://raw.githubusercontent.com/LedFx/LedFx/d0423a6bd6c4044224515b35149a0e91a865cfe1/ledfx/sendspin/stream.py \
    -o /opt/LedFx/ledfx/sendspin/stream.py


# FRONTEND V2
COPY --from=frontend /frontend/build/ /tmp/ledfx-frontend/

RUN FRONTEND_DIR="/opt/LedFx/ledfx_frontend" \
    && find "${FRONTEND_DIR}" -mindepth 1 ! -name '__init__.py' -exec rm -rf {} + \
    && cp -a /tmp/ledfx-frontend/. "${FRONTEND_DIR}/" \
    && rm -rf /tmp/ledfx-frontend


# INSTALL LEDFX
RUN cd /opt/LedFx \
    && uv pip install --system --break-system-packages --index-strategy unsafe-best-match .


# FILES
COPY rootfs /

RUN chmod a+x \
    "/etc/s6-overlay/s6-rc.d/init/run" \
    "/etc/s6-overlay/s6-rc.d/ledfx/run" \
    "/etc/s6-overlay/s6-rc.d/nginx/run"
