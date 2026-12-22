# Build stage
#
# Pinned by full version AND digest, like the runtime base below: node does
# not end up in the served image, but it runs `npm ci` and the build, so what
# it is decides what the bundle is. With a floating `26-alpine` every build
# took whatever had been pushed, at any age; now a new node, or a rebuild of
# the same version, arrives as a Dependabot PR after the cooldown. The major
# is a decision made by hand (.github/dependabot.yml).
FROM node:26.15.1-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33 AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts
COPY . .
# Baked into the bundle so the served page can show which frontend build it is
# (CI passes the commit sha; local builds fall back to "dev" in the UI).
ARG VITE_GIT_SHA
RUN npm run build

# Runtime stage
#
# Base: the nginx project's own unprivileged image (Docker Hub org `nginx`, a
# verified publisher — not a Docker Official Image, those have no org prefix).
# It runs as uid 101 instead of root, listens on 8080 instead of 80, and keeps
# its pid and temp files under /tmp, so it also runs with a read-only root
# filesystem as long as /tmp is writable. `-slim` leaves out optional modules
# this image does not use.
#
# Pinned by version AND digest, so a base update is a visible change (a
# Dependabot PR) instead of something that rides along unseen with the next
# build. The digest is the one of the multi-arch image index, not of one
# architecture's manifest — CI builds amd64 + arm64. To check or move it by
# hand: `docker buildx imagetools inspect nginx/nginx-unprivileged:<tag>`,
# top-level "Digest:" line. Channel policy: .github/dependabot.yml.
FROM nginx/nginx-unprivileged:1.30.9-alpine-slim@sha256:2f4941bde3c236817a85477f838e0a327cca4f221a20d01bcd49d5b34153636f
COPY nginx.conf /etc/nginx/conf.d/default.conf
# Nothing else validates nginx.conf before a pod tries to start with it:
# fail the image build instead.
RUN nginx -t
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
