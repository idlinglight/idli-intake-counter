# ---- Build stage ----
#
# Maven comes from the wrapper (./mvnw), not from a maven image: the image is
# then built by the same Maven version as CI's tests and a developer's
# machine, and that version is the one line in .mvn/wrapper/ that says which
# download to accept (distributionSha256Sum). The base is the plain JDK,
# pinned by digest like the runtime base below, so Dependabot proposes its
# updates too; tag and digest policy are the same as described there.
#
# --platform=$BUILDPLATFORM: the jar is the same for every architecture, so
# this stage runs once, natively on the machine that builds, instead of once
# per target platform (the arm64 pass under emulation). Only the runtime
# stage below is per platform.
FROM --platform=$BUILDPLATFORM eclipse-temurin:21.0.13.1_2-jdk-resolute@sha256:bafa85c7fec16609937ed516e7d9218ff5b9a1f09eb8d61fb58be9ecbcf37b67 AS build

# The wrapper script verifies the checksum of the .zip distribution, and
# without unzip it silently switches to the .tar.gz — whose checksum is a
# different one. The JDK image has curl, tar and sha256sum, but no unzip.
# It is the one unpinned input of this stage: whatever version the Ubuntu
# archive serves on the day this layer is built.
RUN apt-get update \
    && apt-get install -y --no-install-recommends unzip \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace

# Fetch and verify Maven in a layer of its own: it changes only when the
# wrapper files do. The unzip check is there for its message: without unzip
# the wrapper would stop at "Failed to validate Maven distribution SHA-256,
# your Maven distribution might be compromised" — a false alarm with a
# misleading name.
COPY mvnw ./
COPY .mvn .mvn
RUN command -v unzip >/dev/null \
    || { echo "unzip is missing: ./mvnw would fetch the .tar.gz, which the pinned checksum does not match" >&2; exit 1; } \
    && ./mvnw -B -v

# Cache dependencies: resolve them from the pom before copying sources.
COPY pom.xml .
RUN ./mvnw -B -q dependency:go-offline

COPY src ./src
RUN ./mvnw -B -DskipTests package

# ---- Runtime stage ----
#
# Pinned by full version AND digest, so a base update is a visible change (a
# Dependabot PR) instead of something that rides along unseen with the next
# build. The tag says which Java (major and flavour are a deliberate choice,
# kept in sync with the build stage above, pom.xml and CI) and which Ubuntu
# release; the digest says which build of it. A new Java patch release shows
# up as a tag move, a rebuild for OS-package fixes as a digest move.
#
# Why this tag and not `21-jre` (which it was until 2026-12-11): the channel
# tag's index also carries Windows images, and every re-push of the tag —
# also one that rebuilt only those — restarts Dependabot's cooldown for it.
# The pin then went without a proposal for two weekly runs while the tag
# already carried a newer JRE. `-resolute` is the Linux-only index with the
# same Linux images. The costs: the Ubuntu release is now part of the pin
# and moves by hand, on both FROM lines of this file together; and the
# update depends on Dependabot reading the compound Java version
# (21.0.13.1_2). Both, and what to check when: .github/MAINTENANCE.md.
#
# The digest is the one of the multi-arch image index, not of one
# architecture's manifest — CI builds amd64 + arm64. To check or move it by
# hand: `docker buildx imagetools inspect eclipse-temurin:<tag>`, top-level
# "Digest:" line. Which Java a digest is: `docker run --rm --entrypoint java
# eclipse-temurin@<digest> -version`.
FROM eclipse-temurin:21.0.13.1_2-jre-resolute@sha256:894c3a4a5504a844f6b51d2c6c4b15cff27b5a87641cb8d2d89c810a82782be2

# A fixed uid/gid, and USER by number: Kubernetes' `runAsNonRoot` (set by the
# chart) can only verify a numeric user — with `USER app` the kubelet refuses
# to start the container, because it cannot know that the name is not root.
# The process needs no home and writes nothing but temp files under /tmp, so
# the image also runs with a read-only root filesystem and a writable /tmp.
RUN groupadd --gid 10001 app && useradd --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin app
USER 10001:10001

WORKDIR /app
COPY --from=build /workspace/target/*.jar app.jar

# Last, because it differs for every commit: this way the user-creation layer
# above stays cached, and is the same in every image on the same base.
ARG GIT_SHA=dev
ENV GIT_SHA=${GIT_SHA}

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
