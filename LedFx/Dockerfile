ARG BASE_IMAGE=ghcr.io/home-assistant/base-debian:trixie

# --- Stage 1a: build LedFx-Frontend-v2 from source ---
FROM ${BASE_IMAGE} AS frontend-builder

ARG FRONTEND_REPO=https://github.com/YeonV/LedFx-Frontend-v2.git
ARG FRONTEND_REF=main
ARG FRONTEND_BUILD_CMD="if [ -f pnpm-lock.yaml ]; then corepack enable && COREPACK_ENABLE_DOWNLOAD_PROMPT=0 pnpm install --frozen-lockfile && pnpm run build; elif [ -f yarn.lock ]; then npm install -g yarn --no-audit --no-fund && yarn install && yarn build; elif [ -f package-lock.json ]; then npm ci && npm run build; else npm install --no-audit --no-fund && npm run build; fi"
ARG FRONTEND_DIST_DIR="build"
ARG NODE_MAJOR=22

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    git \
    gnupg \
    python3 \
    make \
    g++ \
    && mkdir -p /etc/apt/keyrings \
    && curl -fsSL "https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key" | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_${NODE_MAJOR}.x nodistro main" > /etc/apt/sources.list.d/nodesource.list \
    && apt-get update && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src/frontend
RUN git clone --depth 1 --branch "${FRONTEND_REF}" "${FRONTEND_REPO}" . \
    && sh -c "${FRONTEND_BUILD_CMD}" \
    && test -f "${FRONTEND_DIST_DIR}/index.html"

# --- Stage 1b: install Python 3.14 + LedFx via uv ---
FROM ${BASE_IMAGE} AS builder

ARG LEDFX_REF=main
ARG APPLY_SENDSPIN_PATCH=0
ARG SENDSPIN_PATCH_URL=https://raw.githubusercontent.com/LedFx/LedFx/d0423a6bd6c4044224515b35149a0e91a865cfe1/ledfx/sendspin/stream.py
ARG FRONTEND_DIST_DIR="build"

ENV DEBIAN_FRONTEND=noninteractive \
    UV_LINK_MODE=copy \
    UV_PYTHON_INSTALL_DIR=/opt/python \
    VIRTUAL_ENV=/opt/venv \
    PATH="/opt/venv/bin:${PATH}"

COPY --from=ghcr.io/astral-sh/uv:0.12.13 /uv /uvx /usr/local/bin/

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    ca-certificates \
    curl \
    git \
    libasound2-dev \
    libportaudio2 \
    libudev1 \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*

RUN uv python install 3.14 \
    && uv venv --python 3.14 /opt/venv \
    && uv pip install --python /opt/venv/bin/python --no-cache \
       "git+https://github.com/LedFx/LedFx.git@${LEDFX_REF}"

COPY --from=frontend-builder /src/frontend /tmp/frontend_src

RUN set -eux; \
    FRONTEND_DIR="$(/opt/venv/bin/python -c 'import ledfx_frontend,os;print(os.path.dirname(ledfx_frontend.__file__))')"; \
    DIST="/tmp/frontend_src/${FRONTEND_DIST_DIR}"; \
    test -f "${DIST}/index.html"; \
    find "${FRONTEND_DIR}" -mindepth 1 ! -name '__init__.py' -exec rm -rf {} +; \
    cp -a "${DIST}/." "${FRONTEND_DIR}/"; \
    rm -rf /tmp/frontend_src; \
    test -f "${FRONTEND_DIR}/index.html"

RUN set -eux; \
    if [ "${APPLY_SENDSPIN_PATCH}" = "1" ]; then \
        TARGET="$(/opt/venv/bin/python -c 'import ledfx,os;print(os.path.dirname(ledfx.__file__))')/sendspin/stream.py"; \
        test -f "${TARGET}"; \
        curl -fsSL "${SENDSPIN_PATCH_URL}" -o "${TARGET}"; \
    fi; \
    /opt/venv/bin/python -c "import ledfx, ledfx_frontend; print('OK:', ledfx.__file__, ledfx_frontend.__file__)"

# --- Stage 2: lean HA App runtime ---
FROM ${BASE_IMAGE}

ENV DEBIAN_FRONTEND=noninteractive \
    UV_PYTHON_INSTALL_DIR=/opt/python \
    VIRTUAL_ENV=/opt/venv \
    PATH="/opt/venv/bin:${PATH}"

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    libasound2t64 \
    libportaudio2 \
    libudev1 \
    nginx \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/python /opt/python
COPY --from=builder /opt/venv /opt/venv
COPY rootfs /

RUN set -eux; \
    if [ -f /etc/nginx/http.d/default.conf ]; then \
        mkdir -p /etc/nginx/conf.d; \
        mv /etc/nginx/http.d/default.conf /etc/nginx/conf.d/default.conf; \
    fi; \
    rm -rf /etc/nginx/http.d; \
    chmod a+x \
        /etc/s6-overlay/s6-rc.d/init/run \
        /etc/s6-overlay/s6-rc.d/ledfx/run \
        /etc/s6-overlay/s6-rc.d/nginx/run