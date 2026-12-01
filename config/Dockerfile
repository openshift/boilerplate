FROM quay.io/konflux-ci/yq:latest@sha256:9b73d39c362692d0bc5787c2b5e955cd54713e6bb97195a0fb2e87a6557040ee AS yq
FROM registry.access.redhat.com/ubi9:9.9-1795197514@sha256:6636b79fba9e5044360366f189333c30b5ce528efd92c40c68b074592b971fcd AS builder

ARG GH_VERSION="2.58.0"
ARG GH_SHA256SUM="84feae3d143bc360ea1004b474f124c8cfd75363a5e197d3ce63fe23d9f3a2ea"
ARG GH_SHA256SUM_ARM64="ca23d893a7705db423f4c9b1d660cf2ac5ebf69cb4d8094496ba16756bfa26ee"
ARG GH_LOCATION=https://github.com/cli/cli/releases/download/v${GH_VERSION}/gh_${GH_VERSION}_linux_amd64.tar.gz
ARG GH_LOCATION_ARM64=https://github.com/cli/cli/releases/download/v${GH_VERSION}/gh_${GH_VERSION}_linux_arm64.tar.gz

ARG KUBECTL_PACKAGE_VERSION="1.18.6"
ARG KUBECTL_PACKAGE_SHA256SUM="d0efbc20d5965a76768850f6d787353499a7a42484e2a3673587430499a04667"
ARG KUBECTL_PACKAGE_SHA256SUM_ARM64="0e4783710e27281f0db580bae56b5cf982dafe80028ec0c9c60cfc5418f13188"
ARG KUBECTL_PACKAGE_LOCATION=https://github.com/package-operator/package-operator/releases/download/v${KUBECTL_PACKAGE_VERSION}/kubectl-package_linux_amd64
ARG KUBECTL_PACKAGE_LOCATION_ARM64=https://github.com/package-operator/package-operator/releases/download/v${KUBECTL_PACKAGE_VERSION}/kubectl-package_linux_arm64

ARG GORELEASER_VERSION="2.18.3"
ARG GORELEASER_SHA256SUM="b8dee4728bca1aba0d71a832a17cd0a3799f75372878e7ffa36aef2343bce0bc"
ARG GORELEASER_SHA256SUM_ARM64="fa7011a7f8de3b504326b8552cf21c708ed3089519b01d372da32ef4e8d298d7"
ARG GORELEASER_LOCATION=https://github.com/goreleaser/goreleaser/releases/download/v${GORELEASER_VERSION}/goreleaser_Linux_x86_64.tar.gz
ARG GORELEASER_LOCATION_ARM64=https://github.com/goreleaser/goreleaser/releases/download/v${GORELEASER_VERSION}/goreleaser_Linux_arm64.tar.gz

ARG PREK_VERSION="0.5.10"
ARG PREK_SHA256SUM="c70a639cb98c90feafa213c23fb487644af73c906c5a6cee757403090f253c30"
ARG PREK_SHA256SUM_ARM64="352b97c18cc1659786232f3fde9e75b5ec96279893563f6b31b36f2d43dca00f"
ARG PREK_LOCATION=https://github.com/j178/prek/releases/download/v${PREK_VERSION}/prek-x86_64-unknown-linux-musl.tar.gz
ARG PREK_LOCATION_ARM64=https://github.com/j178/prek/releases/download/v${PREK_VERSION}/prek-aarch64-unknown-linux-musl.tar.gz

COPY config/install-release-artifact /usr/local/bin/install-release-artifact

RUN set -eu; \
    machine="$(uname -m)"; \
    case "${machine}" in \
      x86_64) \
        arch=amd64; \
        gh_sha256sum="${GH_SHA256SUM}"; \
        gh_location="${GH_LOCATION}"; \
        kubectl_package_sha256sum="${KUBECTL_PACKAGE_SHA256SUM}"; \
        kubectl_package_location="${KUBECTL_PACKAGE_LOCATION}"; \
        goreleaser_sha256sum="${GORELEASER_SHA256SUM}"; \
        goreleaser_location="${GORELEASER_LOCATION}"; \
        prek_triple=x86_64-unknown-linux-musl; \
        prek_sha256sum="${PREK_SHA256SUM}"; \
        prek_location="${PREK_LOCATION}" ;; \
      aarch64) \
        arch=arm64; \
        gh_sha256sum="${GH_SHA256SUM_ARM64}"; \
        gh_location="${GH_LOCATION_ARM64}"; \
        kubectl_package_sha256sum="${KUBECTL_PACKAGE_SHA256SUM_ARM64}"; \
        kubectl_package_location="${KUBECTL_PACKAGE_LOCATION_ARM64}"; \
        goreleaser_sha256sum="${GORELEASER_SHA256SUM_ARM64}"; \
        goreleaser_location="${GORELEASER_LOCATION_ARM64}"; \
        prek_triple=aarch64-unknown-linux-musl; \
        prek_sha256sum="${PREK_SHA256SUM_ARM64}"; \
        prek_location="${PREK_LOCATION_ARM64}" ;; \
      *) \
        echo "Unsupported build architecture: ${machine}" >&2; \
        exit 1 ;; \
    esac; \
    install-release-artifact "${gh_location}" "${gh_sha256sum}" /usr/local/bin/gh "gh_${GH_VERSION}_linux_${arch}/bin/gh"; \
    install-release-artifact "${kubectl_package_location}" "${kubectl_package_sha256sum}" /usr/local/bin/kubectl-package; \
    install-release-artifact "${goreleaser_location}" "${goreleaser_sha256sum}" /usr/local/bin/goreleaser goreleaser; \
    install-release-artifact "${prek_location}" "${prek_sha256sum}" /usr/local/bin/prek "prek-${prek_triple}/prek"

FROM registry.access.redhat.com/ubi9:9.9-1795197514@sha256:6636b79fba9e5044360366f189333c30b5ce528efd92c40c68b074592b971fcd

ARG VERSION=""
LABEL version="${VERSION}"

RUN dnf -y --refresh install openssh-clients jq skopeo python3-pyyaml git go-toolset rsync && \
    dnf clean all && \
    dnf -y autoremove && \
    rm -rf /var/cache/dnf

ARG GOCILINT_VERSION="v2.15.0" \
    KUSTOMIZE_VERSION="v5.6.0" \
    CONTROLLER_GEN_VERSION="v0.16.4" \
    OPENAPI_GEN_VERSION="v0.29.15" \
    ENVTEST_VERSION="release-0.23" \
    GOVULNCHECK_VERSION="v1.1.4" \
    MOCKGEN_VERSION="v0.4.0"

# Set GOPATH to a standard location and add it to PATH
ENV GOPATH=/go
ENV PATH=$PATH:/usr/local/go/bin:$GOPATH/bin
ENV GOFLAGS="-mod=mod"

RUN go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@${GOCILINT_VERSION} && \
    go install sigs.k8s.io/kustomize/kustomize/v5@${KUSTOMIZE_VERSION} && \
    go install sigs.k8s.io/controller-tools/cmd/controller-gen@${CONTROLLER_GEN_VERSION} && \
    go install k8s.io/code-generator/cmd/openapi-gen@${OPENAPI_GEN_VERSION} && \
    go install sigs.k8s.io/controller-runtime/tools/setup-envtest@${ENVTEST_VERSION} && \
    go install golang.org/x/vuln/cmd/govulncheck@${GOVULNCHECK_VERSION} && \
    go install go.uber.org/mock/mockgen@${MOCKGEN_VERSION}

# HACK: `go install` creates lots of things under GOPATH that are not group
# accessible, even if umask is set properly. This causes failures of
# subsequent go tool usage (e.g. resolving packages) by a non-root user,
# which is what consumes this image in CI.
# Here we make group permissions match user permissions, since the CI
# non-root user's gid is 0.
RUN for bit in r x w; do find $(go env GOPATH) -perm -u+${bit} -a ! -perm -g+${bit} -exec chmod g+${bit} '{}' +; done

COPY --from=builder /usr/local/bin/gh /usr/local/bin
COPY --from=builder /usr/local/bin/kubectl-package /usr/local/bin
COPY --from=builder /usr/local/bin/goreleaser /usr/local/bin
COPY --from=builder /usr/local/bin/prek /usr/local/bin
COPY --from=yq /usr/bin/yq /usr/bin/yq

COPY LICENSE .

# In CI, jobs run in this container with a really high UID generated by OCP. This user does
# not exist, and therefore $HOME defaults to `/` which leads to cache issues with things like `go`.
# By setting a XDG_CACHE_HOME value we ensure GOCACHE works without having to customize/set it at
# runtime. See https://pkg.go.dev/os#UserCacheDir
ENV XDG_CACHE_HOME=/tmp

# Allow consumers to set a 'toolchain' Go version in their go.mod
ENV GOTOOLCHAIN=auto
