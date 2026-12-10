# Build binaries
FROM golang:1.27.4-alpine3.24 AS builder

ENV MINIO_VERSION=RELEASE.2025-10-15T17-29-55Z
ENV MC_VERSION=RELEASE.2025-08-13T08-35-41Z

# Install minimal build deps
RUN apk add --no-cache git

WORKDIR /workspace

# Clone & build MinIO
RUN git clone --depth=1 --branch ${MINIO_VERSION} https://github.com/minio/minio.git && \
    cd minio && \
    go mod edit -go=1.27 -toolchain=go1.27.4 \
      -require=golang.org/x/crypto@v0.59.0 \
      -require=github.com/go-jose/go-jose/v4@v4.1.9 \
      -require=go.opentelemetry.io/otel/sdk@v1.48.0 \
      -require=google.golang.org/grpc@v1.85.1 \
      -require=github.com/buger/jsonparser@v1.1.2 \
      -require=github.com/rabbitmq/amqp091-go@v1.17.0 \
      -require=github.com/go-openapi/spec@v0.22.9 \
      -require=github.com/go-openapi/validate@v1.0.0 \
      -require=github.com/go-openapi/swag@v0.29.2 \
      -require=github.com/prometheus/prometheus@v3.16.0 \
      -require=github.com/apache/thrift@v0.25.0 \
      -require=golang.org/x/text@v0.44.0 \
      -require=golang.org/x/net@v0.64.0 \
      -require=github.com/eclipse/paho.mqtt.golang@v1.5.1 \
      -require=filippo.io/edwards25519@v1.2.0 \
      -require=github.com/Azure/go-ntlmssp@v0.1.1 \
      -require=github.com/go-asn1-ber/asn1-ber@v1.5.8 \
      -require=github.com/klauspost/compress@v1.20.5 \
      -require=github.com/charmbracelet/x/ansi@v0.11.10 && \
    go mod tidy && \
    go mod download && \
    CGO_ENABLED=0 GOOS=linux GO111MODULE=on go build -ldflags "-X github.com/minio/minio/cmd.Version=${MINIO_VERSION} -X github.com/minio/minio/cmd.ReleaseTag=${MINIO_VERSION}" -a -o /tmp/minio .

# Clone & build mc
RUN git clone --depth=1 --branch ${MC_VERSION} https://github.com/minio/mc.git && \
    cd mc && \
    go mod edit -go=1.27 -toolchain=go1.27.4 \
      -require=golang.org/x/crypto@v0.59.0 \
      -require=google.golang.org/grpc@v1.85.1 \
      -require=github.com/prometheus/prometheus@v0.313.0-rc.1 \
      -require=golang.org/x/text@v0.44.0 \
      -require=golang.org/x/net@v0.65.0 \
      -require=github.com/klauspost/compress@v1.20.5 \
      -require=github.com/charmbracelet/x/ansi@v0.11.10 && \
    go mod tidy && \
    go mod download && \
    CGO_ENABLED=0 GOOS=linux GO111MODULE=on go build -a -o /tmp/mc .

# Runtime image
FROM alpine:3.25

# Pull fixed Alpine packages for the reported OS CVEs
RUN apk upgrade --no-cache

# Copy artifacts
COPY --from=builder \
    /tmp/minio \
    /tmp/mc \
    /workspace/minio/dockerscripts/docker-entrypoint.sh \
    /usr/bin/

RUN chmod +x /usr/bin/docker-entrypoint.sh

ENV MC_CONFIG_DIR=/tmp

EXPOSE 9000

ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]

VOLUME ["/data"]

CMD ["minio"]
