FROM ghcr.io/ozlevka-work/k9s:v0.60.0

ARG KREW_VERSION="v0.5.0"

# Deploy krew
RUN cd /tmp \
    && KREW_BINARY="krew-linux_$(dpkg --print-architecture)" \
    && curl -fsSLO "https://github.com/kubernetes-sigs/krew/releases/download/${KREW_VERSION}/${KREW_BINARY}.tar.gz" \
    && tar -xzf "${KREW_BINARY}.tar.gz" \
    && "./${KREW_BINARY}" install krew

ENV PATH=$PATH:/home/k9s/.krew/bin
