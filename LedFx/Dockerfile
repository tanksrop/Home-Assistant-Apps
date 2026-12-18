ARG BASE_IMAGE=ghcr.io/home-assistant/base-debian:trixie

# --- Stage 1: install Python 3.14, LedFx + frontend bundle via uv ---
FROM ${BASE_IMAGE} AS builder

ARG LEDFX_REF=main
ARG FRONTEND_URL=https://github.com/YeonV/LedFx-Frontend-v2/releases/download/2.2.0-b16/ledfx_frontend_hass.zip
ARG FRONTEND_SHA256=da02f6ff96ccb20c90d61a718b12f135742c5628effca52e99b191de585ea8d4
ARG APPLY_SENDSPIN_PATCH=0
ARG SENDSPIN_PATCH_URL=https://raw.githubusercontent.com/LedFx/LedFx/d0423a6bd6c4044224515b35149a0e91a865cfe1/ledfx/sendspin/stream.py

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
    unzip \
    && rm -rf /var/lib/apt/lists/*

RUN uv python install 3.14 \
    && uv venv --python 3.14 /opt/venv \
    && uv pip install --python /opt/venv/bin/python --no-cache \
       "git+https://github.com/LedFx/LedFx.git@${LEDFX_REF}"

RUN set -eux; \
    FRONTEND_DIR="$(/opt/venv/bin/python -c 'import ledfx_frontend,os;print(os.path.dirname(ledfx_frontend.__file__))')"; \
    curl -fsSL "${FRONTEND_URL}" -o /tmp/ledfx_frontend.zip; \
    echo "${FRONTEND_SHA256}  /tmp/ledfx_frontend.zip" | sha256sum -c -; \
    rm -rf /tmp/ledfx_frontend; \
    mkdir -p /tmp/ledfx_frontend; \
    unzip -q /tmp/ledfx_frontend.zip -d /tmp/ledfx_frontend; \
    find "${FRONTEND_DIR}" -mindepth 1 ! -name '__init__.py' -exec rm -rf {} +; \
    cp -a /tmp/ledfx_frontend/ledfx_frontend_hass/. "${FRONTEND_DIR}/"; \
    rm -rf /tmp/ledfx_frontend /tmp/ledfx_frontend.zip; \
    test -d "${FRONTEND_DIR}/favicon"; \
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