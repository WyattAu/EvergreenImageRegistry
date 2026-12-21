# =============================================================================
# kit-docs: estate CI image for the kit-fj-v1 docs gates (doc-lint + spec-audit).
# Node + pinned markdownlint + python3 + pyyaml — everything doc-lint.sh needs.
# No rust toolchain (the docs gate doesn't compile Rust).
# =============================================================================
FROM catthehacker/ubuntu:act-latest@sha256:a885eaefeb10d9db35910b6932bdb3d9d03137956d24460974df78d753a9c5f8
USER root
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Node 24 + npm (for the pinned markdownlint-cli)
RUN apt-get update && apt-get install -y --no-install-recommends \
      curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Node 24 via nvm (the act image may lack node or have an old version)
RUN curl --retry 5 --retry-all-errors -sSf https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | \
      env NVM_VERSION=v0.40.1 bash \
 && . /root/.nvm/nvm.sh \
 && nvm install 24 \
 && nvm alias default 24 \
 && ln -sf "$NVM_BIN/node" /usr/local/bin/node \
 && ln -sf "$NVM_BIN/npm" /usr/local/bin/npm \
 && ln -sf "$NVM_BIN/npx" /usr/local/bin/npx

# Pinned markdownlint-cli (the same version the estate's doc-lint.sh expects)
RUN npx -y markdownlint-cli@0.50.1 --version

# Python3 + pyyaml (for spec-audit.py)
RUN apt-get update && apt-get install -y --no-install-recommends \
      python3 python3-pip \
    && pip3 install --no-cache-dir --break-system-packages pyyaml==6.0.2 \
    && rm -rf /var/lib/apt/lists/*

# The gate scripts are cloned at run time from the forgejo instance
# (wyatt_admin/engineering-standards @ kit-fj-v1) — no baked scripts needed.
