# Build context: the packed addon (hindsight-librechat.tgz), its matching
# package-lock.json, and librechat-source.tar, made with
#   git archive --format=tar "$LIBRECHAT_SOURCE_COMMIT" > librechat-source.tar
# from the LibreChat commit the pinned image was built from. No credentials or
# application configuration belong in the build context.
ARG LIBRECHAT_IMAGE=registry.librechat.ai/librechat-ai/librechat-api@sha256:10cffffb4925a28b7554240558da571382cd1f8922b8d7346aab5b5f5acf9739
ARG LIBRECHAT_SOURCE_COMMIT=d4e85d2205c78413ee27d631d7e3b7313556f21d
ARG LIBRECHAT_SOURCE_SHA256=9506a8bd9f2482c15839448e67464fe01c440452c2284373979f4031e0d94e88
ARG CLIENT_PATCH_SHA256=5659fcb8f9dd42a6e6a1a649f278cce75cd0d3864e2965eea668c1f17657b829

# The per-chat Hindsight controls live in the browser bundle, which the pinned
# image ships prebuilt. Rebuild only client/dist from that image's own source
# plus the hash-pinned client patch, on the image's own Node runtime, following
# the client stages of upstream Dockerfile.multi.
FROM ${LIBRECHAT_IMAGE} AS client-build
ARG LIBRECHAT_SOURCE_SHA256
ARG CLIENT_PATCH_SHA256
ENV SCARF_ANALYTICS=false
WORKDIR /build
COPY librechat-source.tar hindsight-librechat.tgz ./
RUN echo "${LIBRECHAT_SOURCE_SHA256}  librechat-source.tar" | sha256sum -c - \
    && tar -xzf hindsight-librechat.tgz package/patches/librechat-v0.8.9-client.patch \
    && echo "${CLIENT_PATCH_SHA256}  package/patches/librechat-v0.8.9-client.patch" | sha256sum -c - \
    && apk add --no-cache git \
    && mkdir src \
    && tar -xf librechat-source.tar -C src \
    && cd src \
    && git apply --check ../package/patches/librechat-v0.8.9-client.patch \
    && git apply ../package/patches/librechat-v0.8.9-client.patch
WORKDIR /build/src
RUN npm ci --no-audit --no-fund \
    && npm run build:data-provider \
    && npm run build:client-package \
    && npm run build:chat \
    && cd client \
    && NODE_OPTIONS=--max-old-space-size=6144 npm run build

FROM ${LIBRECHAT_IMAGE}
ADD hindsight-librechat.tgz /opt/hindsight-librechat/
COPY package-lock.json /opt/hindsight-librechat/package/package-lock.json
RUN cd /opt/hindsight-librechat/package \
    && npm ci --omit=dev --ignore-scripts --no-audit --no-fund \
    && node dist/install.js --root /app --apply \
    && rm -rf /app/client/dist
# Replaced, not merged, so no stale hashed assets of the stock bundle remain.
COPY --from=client-build /build/src/client/dist /app/client/dist

# Inherit the pinned image's command, working directory and runtime user unchanged.
