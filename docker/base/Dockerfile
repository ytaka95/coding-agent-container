FROM ubuntu:26.04

ARG NON_ROOT_USER=ccuser
ARG WORKING_DIR=/workspace
ARG TZ=Asia/Tokyo

# Set timezone
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# Set locale
RUN apt-get update && \
    apt-get install -y --no-install-recommends locales && \
    locale-gen ja_JP.UTF-8 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
ENV LANG=ja_JP.UTF-8
ENV LC_ALL=ja_JP.UTF-8

# Install basic development tools and iptables/ipset
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    ca-certificates \
    cmake \
    curl \
    g++ \
    git \
    less \
    procps \
    unzip \
    gnupg2 \
    gh \
    dnsutils \
    jq \
    meson \
    pkg-config \
    vim \
    wget \
    xz-utils \
    zip \
    unzip \
    zstd \
    pkg-config libgnutls28-dev libtinfo-dev texinfo \
    libglib2.0-0t64 libnss3 libnspr4 libatk1.0-0t64 libatk-bridge2.0-0t64 \
    libatspi2.0-0t64 libdbus-1-3 libcups2t64 libxcb1 libxkbcommon0 \
    libasound2t64 libgbm1 libx11-6 libxext6 libxcomposite1 libxdamage1 \
    libxfixes3 libxrandr2 libcairo2 libpango-1.0-0 fonts-noto-cjk \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

RUN update-ca-certificates

################################################
# Python                                       #
################################################
## uv
RUN curl -LsSf https://astral.sh/uv/install.sh | UV_INSTALL_DIR=/usr/local/bin sh

## pylsp
RUN apt-get update && \
    apt-get install -y --no-install-recommends python3-pylsp && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

## Python tools
ENV UV_TOOL_BIN_DIR=/usr/local/bin
RUN uv tool install ruff
RUN uv tool install pytest
RUN uv tool install pybind11

################################################
# Go                                           #
################################################
## go
ARG GO_VERSION=1.27.4
ARG TARGETARCH
RUN wget --tries=5 --connect-timeout=15 --read-timeout=30 --waitretry=5 https://go.dev/dl/go${GO_VERSION}.linux-${TARGETARCH}.tar.gz && \
    tar -C /usr/local -xzf go${GO_VERSION}.linux-${TARGETARCH}.tar.gz && \
    rm -rf go${GO_VERSION}.linux-${TARGETARCH}*
ENV PATH="/usr/local/go/bin:${PATH}"

## gopls
RUN GOBIN=/usr/local/bin go install golang.org/x/tools/gopls@latest

################################################
# Terraform                                    #
################################################
## terraform-ls
RUN apt-get install -y --no-install-recommends gpg && \
    wget --tries=5 --connect-timeout=15 --read-timeout=30 --waitretry=5 -O- https://apt.releases.hashicorp.com/gpg | gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg && \
    gpg --no-default-keyring --keyring /usr/share/keyrings/hashicorp-archive-keyring.gpg --fingerprint && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com noble main" | tee /etc/apt/sources.list.d/hashicorp.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends terraform-ls && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

################################################
# Node / pnpm                                  #
################################################
ARG NODE_VERSION=v26.13.1
RUN case ${TARGETARCH} in \
        "amd64") NODE_ARCH="x64" ;; \
        "arm64") NODE_ARCH="arm64" ;; \
    esac && \
    wget --tries=5 --connect-timeout=15 --read-timeout=30 --waitretry=5 https://nodejs.org/dist/${NODE_VERSION}/node-${NODE_VERSION}-linux-${NODE_ARCH}.tar.xz && \
    tar -xJf node-${NODE_VERSION}-linux-${NODE_ARCH}.tar.xz -C /usr/local --strip-components=1 --no-same-owner && \
    rm node-${NODE_VERSION}-linux-${NODE_ARCH}.tar.xz && \
    npm install -g corepack && \
    corepack enable pnpm

################################################
# Chromium (ブラウザテスト用 / puppeteer-core)    #
################################################
# arm64 では google-chrome が配布されていないため Playwright の Chromium を使う
ARG PLAYWRIGHT_VERSION=1.65.1
ENV PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers
RUN COREPACK_ENABLE_DOWNLOAD_PROMPT=0 \
    pnpm dlx playwright@${PLAYWRIGHT_VERSION} install --with-deps --no-shell chromium && \
    ln -sf "$(find ${PLAYWRIGHT_BROWSERS_PATH} -path '*/chrome-linux*/chrome' -type f | head -1)" /usr/bin/chromium && \
    chmod -R a+rX ${PLAYWRIGHT_BROWSERS_PATH} && \
    /usr/bin/chromium --version && \
    apt-get clean && rm -rf /var/lib/apt/lists/* /root/.cache /root/.local/share/pnpm
ENV CHROME_PATH=/usr/bin/chromium

################################################
# その他のツール類                                #
################################################
## AWS CLI
RUN case ${TARGETARCH} in \
        "amd64") AWS_ARCH="x86_64" ;; \
        "arm64") AWS_ARCH="aarch64" ;; \
    esac && \
    curl "https://awscli.amazonaws.com/awscli-exe-linux-${AWS_ARCH}.zip" -o "awscliv2.zip" && \
    unzip -q awscliv2.zip && \
    ./aws/install && \
    rm -rf aws awscliv2.zip

## Google Cloud CLI
RUN curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | tee -a /etc/apt/sources.list.d/google-cloud-sdk.list && \
    apt-get update -y && \
    apt-get install -y --no-install-recommends google-cloud-cli && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Install Emacs
RUN (wget --tries=5 --connect-timeout=15 --read-timeout=30 --waitretry=5 -O emacs-31.1.tar.xz https://mirrors.kernel.org/gnu/emacs/emacs-31.1.tar.xz || \
     wget --tries=5 --connect-timeout=15 --read-timeout=30 --waitretry=5 -O emacs-31.1.tar.xz https://ftp.gnu.org/gnu/emacs/emacs-31.1.tar.xz) && \
    tar xf emacs-31.1.tar.xz && \
    cd emacs-31.1 && \
    ./configure && make && \
    make install && \
    cd .. && rm -rf emacs-31.1*

################################################
# 非rootユーザ設定                               #
################################################
# Set up non-root user
RUN useradd -u 501 -m ${NON_ROOT_USER}

# Ensure default node user has access to /usr/local/share
RUN mkdir -p /usr/local/share/npm-global && \
    chown -R ${NON_ROOT_USER}:${NON_ROOT_USER} /usr/local/share

WORKDIR ${WORKING_DIR}

# Create workspace and config directories and set permissions
RUN mkdir -p ${WORKING_DIR} && \
    chown -R ${NON_ROOT_USER}:${NON_ROOT_USER} ${WORKING_DIR}

USER ${NON_ROOT_USER}

# Install global packages
ENV NPM_CONFIG_PREFIX=/usr/local/share/npm-global
ENV PATH="/usr/local/share/npm-global/bin:${PATH}"

## activate pnpm
RUN corepack prepare pnpm@latest --activate

## install Python
RUN uv python install 3.15 && echo "alias python=\"$(uv python find 3.15)\"" >> ~/.bashrc

# Configure AWS CLI
RUN mkdir ~/.aws && \
    printf "[default]\naws_access_key_id = \naws_secret_access_key = \n" >> ~/.aws/credentials && \
    printf "[local]\naws_access_key_id = local\naws_secret_access_key = local\nregion = us-east-1" >> ~/.aws/credentials && \
    printf "[default]\nregion = ap-northeast-1\n" >> ~/.aws/config

# Install aqua
RUN curl -sSfL https://raw.githubusercontent.com/aquaproj/aqua-installer/v4.1.2/aqua-installer | bash
ENV PATH="/home/${NON_ROOT_USER}/.local/share/aquaproj-aqua/bin:${PATH}"

# Install mise
RUN curl https://mise.run | sh && echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc
