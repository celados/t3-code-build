# syntax=docker/dockerfile:1
# Toolchain for building the T3 Code Android APK from upstream source.
# Pinned SDK packages match what upstream's Expo/React Native versions ask for; when
# upstream bumps them, AGP downloads the missing package at build time (slower, still
# green) and the build log names it — bump the list below then.
FROM eclipse-temurin:17-jdk-noble

ARG NODE_MAJOR=24
ARG CMDLINE_TOOLS=13114758
ARG ANDROID_NDK="ndk;27.1.12297006"
ARG ANDROID_BASE_PACKAGES="platform-tools cmake;3.22.1"
ARG ANDROID_SDK_PACKAGES="platforms;android-37.0 build-tools;37.0.0"

ENV ANDROID_HOME=/opt/android-sdk \
    ANDROID_SDK_ROOT=/opt/android-sdk \
    COREPACK_ENABLE_DOWNLOAD_PROMPT=0
ENV PATH=$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$PATH

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl git unzip xz-utils python3 build-essential \
    && curl -fsSL "https://deb.nodesource.com/setup_${NODE_MAJOR}.x" | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && corepack enable \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install cmdline-tools and base tools in their own layer, NDK in a separate large layer,
# and platform/build-tools in the top layer so future SDK bumps only push the small top layer.
RUN set -eu; umask 000 \
    && mkdir -p "$ANDROID_HOME/cmdline-tools" \
    && curl -fsSL --retry 5 --retry-delay 5 --retry-all-errors -o /tmp/cmdline-tools.zip \
        "https://dl.google.com/android/repository/commandlinetools-linux-${CMDLINE_TOOLS}_latest.zip" \
    && unzip -q /tmp/cmdline-tools.zip -d "$ANDROID_HOME/cmdline-tools" \
    && mv "$ANDROID_HOME/cmdline-tools/cmdline-tools" "$ANDROID_HOME/cmdline-tools/latest" \
    && rm /tmp/cmdline-tools.zip \
    && proxy="${HTTPS_PROXY:-${https_proxy:-}}" \
    && proxy_args="" \
    && if [ -n "$proxy" ]; then \
         hostport="${proxy#*://}"; hostport="${hostport%%/*}"; \
         host="${hostport%:*}"; port="${hostport##*:}"; \
         proxy_args="--proxy=http --proxy_host=${host} --proxy_port=${port}"; \
       fi \
    && yes | sdkmanager $proxy_args --licenses >/dev/null \
    && for pkg in $ANDROID_BASE_PACKAGES; do \
         echo "Installing $pkg..." >&2; \
         ok=0; \
         for attempt in 1 2 3 4 5; do \
           if sdkmanager $proxy_args --install "$pkg" >/dev/null; then ok=1; break; fi; \
           echo "sdkmanager failed on $pkg (attempt $attempt/5); retrying..." >&2; \
           sleep $((attempt * 5)); \
         done; \
         [ "$ok" -eq 1 ]; \
       done

RUN set -eu; umask 000 \
    && proxy="${HTTPS_PROXY:-${https_proxy:-}}" \
    && proxy_args="" \
    && if [ -n "$proxy" ]; then \
         hostport="${proxy#*://}"; hostport="${hostport%%/*}"; \
         host="${hostport%:*}"; port="${hostport##*:}"; \
         proxy_args="--proxy=http --proxy_host=${host} --proxy_port=${port}"; \
       fi \
    && echo "Installing $ANDROID_NDK..." >&2 \
    && ok=0 \
    && for attempt in 1 2 3 4 5; do \
         if sdkmanager $proxy_args --install "$ANDROID_NDK" >/dev/null; then ok=1; break; fi; \
         echo "sdkmanager failed on $ANDROID_NDK (attempt $attempt/5); retrying..." >&2; \
         sleep $((attempt * 5)); \
       done \
    && [ "$ok" -eq 1 ]

RUN set -eu; umask 000 \
    && proxy="${HTTPS_PROXY:-${https_proxy:-}}" \
    && proxy_args="" \
    && if [ -n "$proxy" ]; then \
         hostport="${proxy#*://}"; hostport="${hostport%%/*}"; \
         host="${hostport%:*}"; port="${hostport##*:}"; \
         proxy_args="--proxy=http --proxy_host=${host} --proxy_port=${port}"; \
       fi \
    && for pkg in $ANDROID_SDK_PACKAGES; do \
         echo "Installing $pkg..." >&2; \
         ok=0; \
         for attempt in 1 2 3 4 5; do \
           if sdkmanager $proxy_args --install "$pkg" >/dev/null; then ok=1; break; fi; \
           echo "sdkmanager failed on $pkg (attempt $attempt/5); retrying..." >&2; \
           sleep $((attempt * 5)); \
         done; \
         [ "$ok" -eq 1 ]; \
       done
