
# DEPENDENCIES
FROM ghcr.io/home-assistant/base-python

RUN apk update && apk upgrade --no-cache && apk add --no-cache \
    alsa-plugins-pulse \
    cargo \
    g++ \
    gcc \
    git \
    linux-headers \
    make \
    nginx \
    portaudio-dev \
    python3-dev \
    eudev-dev \
    rust \
    unzip

# APP
RUN pip install --no-cache-dir \
    "git+https://github.com/LedFx/LedFx.git@main"

# FRONTEND
RUN set -eux; \
    FRONTEND_DIR="$(python -c 'import ledfx_frontend,os;print(os.path.dirname(ledfx_frontend.__file__))')"; \
    wget -qO /tmp/ledfx_frontend.zip \
      "https://github.com/YeonV/LedFx-Frontend-v2/releases/download/2.2.0-b16/ledfx_frontend_hass.zip"; \
    find "${FRONTEND_DIR}" -mindepth 1 ! -name '__init__.py' -exec rm -rf {} +; \
    unzip -q /tmp/ledfx_frontend.zip -d /tmp/ledfx_frontend; \
    cp -a /tmp/ledfx_frontend/ledfx_frontend_hass/. "${FRONTEND_DIR}/"; \
    rm -rf /tmp/ledfx_frontend /tmp/ledfx_frontend.zip; \
    test -d "${FRONTEND_DIR}/favicon"; \
    test -f "${FRONTEND_DIR}/index.html"

# SENDSPIN FIX
RUN wget -qO "$(python -c 'import ledfx,os;print(os.path.dirname(ledfx.__file__))')/sendspin/stream.py" \
    https://raw.githubusercontent.com/LedFx/LedFx/d0423a6bd6c4044224515b35149a0e91a865cfe1/ledfx/sendspin/stream.py

# FILES
COPY rootfs /

RUN chmod a+x \
    "/etc/s6-overlay/s6-rc.d/init/run" \
    "/etc/s6-overlay/s6-rc.d/ledfx/run" \
    "/etc/s6-overlay/s6-rc.d/nginx/run"
