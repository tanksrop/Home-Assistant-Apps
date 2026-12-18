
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


# DEPENDENCIES
FROM ghcr.io/home-assistant/base-python

RUN apk update && apk upgrade --no-cache && apk add --no-cache \
    alsa-plugins-pulse \
    g++ \
    gcc \
    git \
    linux-headers \
    make \
    nginx \
    portaudio-dev \
    python3-dev \
    eudev-dev


# APP
ARG LEDFX_COMMIT=bbf514a380bb044fe3c6b4457af984a7dcc37239

RUN pip install --no-cache-dir \
    "ledfx @ git+https://github.com/LedFx/LedFx.git@${LEDFX_COMMIT}"


# SENDSPIN IS BROKEN IN CURRENT RELEASE,
# APPLYING FIX FROM MAINBRANCH
RUN wget -qO "$(python -c 'import ledfx,os;print(os.path.dirname(ledfx.__file__))')/sendspin/stream.py" \
    https://raw.githubusercontent.com/LedFx/LedFx/d0423a6bd6c4044224515b35149a0e91a865cfe1/ledfx/sendspin/stream.py


# FRONTEND V2
COPY --from=frontend /frontend/build/ /tmp/ledfx-frontend/

RUN FRONTEND_DIR="$(python -c 'import ledfx_frontend,os;print(os.path.dirname(ledfx_frontend.__file__))')" \
    && find "${FRONTEND_DIR}" -mindepth 1 ! -name '__init__.py' -exec rm -rf {} + \
    && cp -a /tmp/ledfx-frontend/. "${FRONTEND_DIR}/" \
    && rm -rf /tmp/ledfx-frontend


# FILES
COPY rootfs /

RUN chmod a+x \
    "/etc/s6-overlay/s6-rc.d/init/run" \
    "/etc/s6-overlay/s6-rc.d/ledfx/run" \
    "/etc/s6-overlay/s6-rc.d/nginx/run"
