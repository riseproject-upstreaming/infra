ARG NODE24_ARCH_RELEASE
ARG PYCA_RELEASE
ARG NODE24_SOURCE=static
ARG NODE24_RISCV64_VERSION=v24.14.1
ARG NODE24_RISCV64_SHA256=b2527028055179c1e53db03803686f759b040409684273b72201fee0e6edd130

FROM ghcr.io/pyca/static-nodejs-${NODE24_ARCH_RELEASE} AS staticnodejs24-static

FROM quay.io/pypa/${PYCA_RELEASE} AS staticnodejs24-riscv64
ARG NODE24_RISCV64_VERSION
ARG NODE24_RISCV64_SHA256
RUN mkdir -p /out/bin && \
    curl -sSfL -o /tmp/node.tar.xz \
      "https://unofficial-builds.nodejs.org/download/release/${NODE24_RISCV64_VERSION}/node-${NODE24_RISCV64_VERSION}-linux-riscv64.tar.xz" && \
    echo "${NODE24_RISCV64_SHA256}  /tmp/node.tar.xz" | sha256sum -c - && \
    tar -xJf /tmp/node.tar.xz -C /tmp \
      "node-${NODE24_RISCV64_VERSION}-linux-riscv64/bin/node" \
      "node-${NODE24_RISCV64_VERSION}-linux-riscv64/LICENSE" && \
    cp "/tmp/node-${NODE24_RISCV64_VERSION}-linux-riscv64/bin/node" /out/bin/node && \
    cp "/tmp/node-${NODE24_RISCV64_VERSION}-linux-riscv64/LICENSE" /out/LICENSE && \
    /out/bin/node --version && \
    rm -rf /tmp/node.tar.xz "/tmp/node-${NODE24_RISCV64_VERSION}-linux-riscv64"

FROM staticnodejs24-${NODE24_SOURCE} AS staticnodejs24

FROM quay.io/pypa/${PYCA_RELEASE}
LABEL org.opencontainers.image.authors="Python Cryptographic Authority"
WORKDIR /root
RUN \
  if [ $(uname -m) = "x86_64" ] || [ $(uname -m) = "ppc64le" ] || [ $(uname -m) = "riscv64" ]; \
  then \
    if stat /etc/redhat-release 1>&2 2>/dev/null; then \
      yum -y install binutils perl perl-IPC-Cmd perl-Time-Piece && \
      yum -y clean all && \
      rm -rf /var/cache/yum; \
    fi; \
  fi

# This is done as two separate steps because readelf (binutils) is not available on
# aarch64.
RUN \
  if [ $(uname -m) = "aarch64" ]; \
  then \
    if stat /etc/redhat-release 1>&2 2>/dev/null; then \
      yum -y install perl perl-IPC-Cmd perl-Time-Piece && \
      yum -y clean all && \
      rm -rf /var/cache/yum; \
    fi; \
  fi

COPY --from=staticnodejs24 /out/ /staticnode/24/
ADD install_openssl.sh /root/install_openssl.sh
ADD openssl-version.sh /root/openssl-version.sh
ADD generate_sbom.py /root/generate_sbom.py
RUN ./install_openssl.sh

RUN curl -sSf https://sh.rustup.rs -o /tmp/rustup-init.sh && \
    sh /tmp/rustup-init.sh -y --default-toolchain stable --profile minimal && \
    rm /tmp/rustup-init.sh
ENV PATH="/root/.cargo/bin:$PATH"
