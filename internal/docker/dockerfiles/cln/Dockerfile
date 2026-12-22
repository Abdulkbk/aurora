# Core Lightning (CLN) Dockerfile for Aurora
# Builds lightningd from a specified git repository and branch/commit

# CLN needs Rust 1.85 or newer, which is more recent than what older Debian
# releases package. Use the latest stable Rust so that future bumps keep working.
FROM rust:1-trixie AS builder

# Build arguments for customizing the source
ARG checkout="master"
ARG git_url="https://github.com/ElementsProject/lightning"

# Install build dependencies
RUN apt-get update && apt-get install -y \
    autoconf \
    automake \
    build-essential \
    git \
    gettext \
    jq \
    libgmp-dev \
    libsqlite3-dev \
    lowdown \
    python3 \
    python3-pip \
    python3-venv \
    net-tools \
    zlib1g-dev \
    libsodium-dev \
    libtool \
    pkg-config \
    libpq-dev \
    protobuf-compiler \
    && rm -rf /var/lib/apt/lists/*

# Create virtual environment and install Python dependencies
RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
RUN pip3 install --upgrade pip setuptools wheel \
    && pip3 install mako grpcio-tools uv

# Have uv install into the virtual environment above, which the final image
# copies, using the system Python that both stages share. UV_NO_SYNC stops the
# "uv run" calls in CLN's configure script from replacing the installed packages
# with editable ones, which would point at the discarded build directory.
ENV UV_PROJECT_ENVIRONMENT=/opt/venv
ENV UV_PYTHON_DOWNLOADS=never
ENV UV_NO_SYNC=1

# Clone and build Core Lightning. Its Python dependencies are managed with uv.
# Branches that predate uv build with the packages installed above.
WORKDIR /build
RUN git clone $git_url lightning \
    && cd lightning \
    && git checkout $checkout \
    && if [ -f uv.lock ]; then \
        uv sync --frozen --no-default-groups --no-editable --inexact; \
    fi \
    && ./configure --prefix=/opt/cln \
    && make -j$(nproc) \
    && make install

# Fetch bitcoin-cli, which lightningd runs to talk to its Bitcoin backend
FROM debian:trixie-slim AS bitcoin

ARG BITCOIN_VERSION=30.2

RUN apt-get update && apt-get install -y ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*

# When changing the version, update the checksums from the release's SHA256SUMS.
RUN set -e; \
    arch="$(uname -m)"; \
    case "$arch" in \
        x86_64) sha256=6aa7bb4feb699c4c6262dd23e4004191f6df7f373b5d5978b5bcdd4bb72f75d8 ;; \
        aarch64) sha256=73e76c14edc79808a0511c744d102ffbb494807ee90cbcba176568243254b532 ;; \
        *) echo "unsupported architecture: $arch" >&2; exit 1 ;; \
    esac; \
    curl -fsSL -o /tmp/bitcoin.tar.gz \
        "https://bitcoincore.org/bin/bitcoin-core-${BITCOIN_VERSION}/bitcoin-${BITCOIN_VERSION}-${arch}-linux-gnu.tar.gz"; \
    echo "$sha256  /tmp/bitcoin.tar.gz" | sha256sum -c -; \
    tar -xzf /tmp/bitcoin.tar.gz -C /usr/local --strip-components=1 \
        "bitcoin-${BITCOIN_VERSION}/bin/bitcoin-cli"

# Final image
FROM debian:trixie-slim AS final

# Install runtime dependencies
RUN apt-get update && apt-get install -y \
    gosu \
    libgmp10 \
    libsqlite3-0 \
    libsodium23 \
    libpq5 \
    python3 \
    python3-pip \
    python3-venv \
    && rm -rf /var/lib/apt/lists/*

# Copy virtual environment
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Copy binaries from builder
COPY --from=builder /opt/cln/bin/lightningd /usr/local/bin/
COPY --from=builder /opt/cln/bin/lightning-cli /usr/local/bin/
COPY --from=builder /opt/cln/libexec /usr/local/libexec
COPY --from=bitcoin /usr/local/bin/bitcoin-cli /usr/local/bin/

# Polar mounts the node's data at /home/clightning/.lightning and runs commands
# in the container as the clightning user, so run lightningd as that user. Its
# uid and gid come from Polar so that the host can access the files.
COPY <<'EOF' /entrypoint.sh
#!/bin/sh
set -e

if ! id clightning > /dev/null 2>&1; then
  USERID=${USERID:-1000}
  GROUPID=${GROUPID:-1000}

  groupadd -o -g "$GROUPID" clightning
  useradd -o -M -d /home/clightning -s /bin/bash -u "$USERID" -g "$GROUPID" clightning
  mkdir -p /home/clightning/.lightning
  chown -R "$USERID:$GROUPID" /home/clightning
fi

# Allow passing only lightningd arguments
if [ "${1#-}" != "$1" ]; then
  set -- lightningd "$@"
fi

if [ "$1" = "lightningd" ] || [ "$1" = "lightning-cli" ]; then
  exec gosu clightning "$@"
fi

exec "$@"
EOF
RUN chmod +x /entrypoint.sh

VOLUME /home/clightning

# Expose ports (p2p, rpc)
EXPOSE 9735 9835

ENTRYPOINT ["/entrypoint.sh"]

# Default command
CMD ["lightningd"]
