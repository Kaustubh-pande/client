# Not generated yet!
ARG GO_BUILDER=registry.ci.openshift.org/openshift/release:rhel-9-release-golang-1.26-openshift-4.23
ARG GO_RUNTIME=registry.access.redhat.com/ubi9/ubi-minimal

# ---------- BUILD STAGE ----------
FROM $GO_BUILDER AS builder
WORKDIR /workspace
# Allow copying from higher directory when context is limited
COPY . .
ENV TAG="v1.17.0"
ENV KN_PLUGIN_FUNC_UTIL_IMAGE=registry.redhat.io/openshift-serverless-1/kn-plugin-func-func-util-rhel9@sha256:76dbcac553b087a6e0065bf4dabe2a40cc316b7739a7be05f7202c10b111805d
ENV KN_PLUGIN_EVENT_SENDER_IMAGE=registry.redhat.io/openshift-serverless-1/kn-plugin-event-sender-rhel9@sha256:108f49209674ae205466a893aba31f00c504e5eaef1d9c532d1cdf2c50392bf4
# Build binaries
# RUN make build-cross-package
RUN ./hack/build.sh -p linux amd64
RUN ./hack/build.sh -p linux ppc64le
RUN ./hack/build.sh -p linux s390x
RUN ./hack/build.sh -p linux arm64
RUN ./hack/build.sh -p darwin amd64
RUN ./hack/build.sh -p darwin arm64
RUN ./hack/build.sh -p windows amd64

RUN chmod +x kn-linux-amd64 kn-linux-ppc64le kn-linux-s390x kn-windows-amd64.exe kn-darwin-amd64 kn-linux-arm64 kn-darwin-arm64

## ---------- PACKAGING STAGE ----------
RUN dnf install -y tar zip

RUN tar --transform='flags=r;s|kn-linux-amd64|kn|' -zcf kn-linux-amd64.tar.gz kn-linux-amd64 LICENSE \
  && tar --transform='flags=r;s|kn-linux-ppc64le|kn|' -zcf kn-linux-ppc64le.tar.gz kn-linux-ppc64le LICENSE \
  && tar --transform='flags=r;s|kn-linux-s390x|kn|' -zcf kn-linux-s390x.tar.gz kn-linux-s390x LICENSE \
  && tar --transform='flags=r;s|kn-darwin-amd64|kn|' -zcf kn-macos-amd64.tar.gz kn-darwin-amd64 LICENSE \
  && tar --transform='flags=r;s|kn-linux-arm64|kn|' -zcf kn-linux-arm64.tar.gz kn-linux-arm64 LICENSE \
  && tar --transform='flags=r;s|kn-darwin-arm64|kn|' -zcf kn-macos-arm64.tar.gz kn-darwin-arm64 LICENSE \
  && tar --transform='flags=r;s|kn-windows-amd64.exe|kn.exe|' -zcf kn-windows-amd64.tar.gz kn-windows-amd64.exe LICENSE

RUN mkdir "windows" && cp kn-windows-amd64.exe ./windows/kn.exe && cp LICENSE ./windows/ && zip --quiet --junk-path - windows/* > kn-windows-amd64.zip
# ---------- FINAL RUNTIME IMAGE ----------
FROM $GO_RUNTIME

RUN mkdir -p \
    /releases/kn/{linux_amd64,linux_arm64,linux_ppc64le,linux_s390x,macos_amd64,macos_arm64,windows} \
    /usr/share/kn/{linux_amd64,linux_arm64,linux_ppc64le,linux_s390x,macos_amd64,macos_arm64,windows}

COPY --from=builder /workspace/kn-linux-amd64.tar.gz /releases/kn/linux_amd64/
COPY --from=builder /workspace/kn-linux-ppc64le.tar.gz /releases/kn/linux_ppc64le/
COPY --from=builder /workspace/kn-linux-s390x.tar.gz /releases/kn/linux_s390x/
COPY --from=builder /workspace/kn-macos-amd64.tar.gz /releases/kn/macos_amd64/
COPY --from=builder /workspace/kn-windows-amd64.tar.gz  /releases/kn/windows/
COPY --from=builder /workspace/kn-linux-arm64.tar.gz /releases/kn/linux_arm64/
COPY --from=builder /workspace/kn-macos-arm64.tar.gz /releases/kn/macos_arm64/
COPY --from=builder /workspace/LICENSE /releases/kn/LICENSE
COPY --from=builder /workspace/kn-windows-amd64.zip  /usr/share/kn/windows/

# Backward compatibility for existing workflow that expect /usr/share/kn.
RUN ln -s /releases/kn/linux_amd64/kn-linux-amd64.tar.gz     /usr/share/kn/linux_amd64/kn-linux-amd64.tar.gz && \
    ln -s /releases/kn/linux_arm64/kn-linux-arm64.tar.gz     /usr/share/kn/linux_arm64/kn-linux-arm64.tar.gz && \
    ln -s /releases/kn/linux_ppc64le/kn-linux-ppc64le.tar.gz /usr/share/kn/linux_ppc64le/kn-linux-ppc64le.tar.gz && \
    ln -s /releases/kn/linux_s390x/kn-linux-s390x.tar.gz     /usr/share/kn/linux_s390x/kn-linux-s390x.tar.gz && \
    ln -s /releases/kn/macos_amd64/kn-macos-amd64.tar.gz     /usr/share/kn/macos_amd64/kn-macos-amd64.tar.gz && \
    ln -s /releases/kn/macos_arm64/kn-macos-arm64.tar.gz     /usr/share/kn/macos_arm64/kn-macos-arm64.tar.gz && \
    ln -s /releases/kn/windows/kn-windows-amd64.tar.gz       /usr/share/kn/windows/kn-windows-amd64.tar.gz && \
    ln -s /releases/kn/LICENSE                               /usr/share/kn/LICENSE

USER 65532

LABEL \
      com.redhat.component="openshift-serverless-1-client-cli-artifacts-rhel9-container" \
      name="openshift-serverless-1/kn-client-cli-artifacts-rhel9" \
      version=$VERSION \
      summary="Red Hat OpenShift Serverless 1 Client Cli Artifacts" \
      maintainer="serverless-support@redhat.com" \
      description="Red Hat OpenShift Serverless 1 Client Cli Artifacts" \
      io.k8s.display-name="Red Hat OpenShift Serverless 1 Client Cli Artifacts" \
      io.k8s.description="Red Hat OpenShift Serverless Client Cli Artifacts" \
      io.openshift.tags="cli-artifacts" \
      release=$VERSION \
      vendor="Red Hat, Inc." \
      cpe="cpe:/a:redhat:openshift_serverless:1.37::el9"
