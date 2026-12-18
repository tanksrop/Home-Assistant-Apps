# FRONTEND BUILD
FROM node:22-alpine AS frontend

RUN apk add --no-cache git curl

RUN corepack enable

WORKDIR /frontend

RUN git clone https://github.com/YeonV/LedFx-Frontend-v2.git .

RUN yarn install
RUN yarn build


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
RUN pip install --no-cache-dir ledfx

# FRONTEND
# Destination needs verification against the installed package.
COPY --from=frontend /frontend/build/ /tmp/ledfx-frontend/

# SENDSPIN FIX
RUN wget -qO "$(python -c 'import ledfx,os;print(os.path.dirname(ledfx.__file__))')/sendspin/stream.py" \
    https://raw.githubusercontent.com/LedFx/LedFx/d0423a6bd6c4044224515b35149a0e91a865cfe1/ledfx/sendspin/stream.py

# FILES
COPY rootfs /

RUN chmod a+x \
    "/etc/s6-overlay/s6-rc.d/init/run" \
    "/etc/s6-overlay/s6-rc.d/ledfx/run" \
    "/etc/s6-overlay/s6-rc.d/nginx/run"