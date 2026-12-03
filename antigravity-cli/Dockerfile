FROM debian:bookworm-slim AS builder

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/* \
    && curl -fsSL --retry 3 https://antigravity.google/cli/install.sh -o /tmp/agy-install.sh \
    && bash /tmp/agy-install.sh --dir /opt/antigravity-cli \
    && rm -f /tmp/agy-install.sh

FROM debian:bookworm-slim AS mcp-builder

ARG GREPTIMEDB_MCP_VERSION=0.6.2

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates python3-venv \
    && rm -rf /var/lib/apt/lists/* \
    && python3 -m venv /opt/greptimedb-mcp \
    && /opt/greptimedb-mcp/bin/pip install --no-cache-dir "greptimedb-mcp-server==${GREPTIMEDB_MCP_VERSION}"

FROM debian:bookworm-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl git python3 \
    && rm -rf /var/lib/apt/lists/* \
    && useradd --create-home --uid 1000 --user-group --shell /bin/bash agy \
    && install -d -o agy -g agy /workspace /home/agy/.gemini /home/agy/.gemini/config

COPY --from=builder /opt/antigravity-cli/agy /usr/local/bin/agy
COPY --from=mcp-builder /opt/greptimedb-mcp /opt/greptimedb-mcp

ENV HOME=/home/agy \
    AGY_CLI_DISABLE_AUTO_UPDATE=true
USER agy
WORKDIR /workspace

RUN /usr/local/bin/agy --version

ENTRYPOINT ["/usr/local/bin/agy"]
