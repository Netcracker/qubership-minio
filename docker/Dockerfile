# Build binaries 
FROM golang:1.21.13-alpine3.20 AS builder

ENV MINIO_VERSION=RELEASE.2022-12-12T19-27-27Z
ENV MC_VERSION=RELEASE.2022-12-13T00-23-28Z

# Install minimal build deps
RUN apk add --no-cache git

WORKDIR /workspace

# Clone & build MinIO
RUN git clone --depth=1 --branch ${MINIO_VERSION} https://github.com/Netcracker/minio && \
    cd minio && \
    CGO_ENABLED=0 GOOS=linux GO111MODULE=on go build -ldflags "-X github.com/minio/minio/cmd.Version=${MINIO_VERSION} -X github.com/minio/minio/cmd.ReleaseTag=${MINIO_VERSION}" -a -o /tmp/minio .

# Clone & build mc
RUN git clone --depth=1 --branch ${MC_VERSION} https://github.com/minio/mc.git && \
    cd mc && \
    CGO_ENABLED=0 GOOS=linux GO111MODULE=on go build -a -o /tmp/mc .

# Runtime image
FROM alpine:3.20.3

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
