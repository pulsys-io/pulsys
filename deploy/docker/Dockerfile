# Combined OSS image for pulsys: ships both the proxy (pulsys) and the
# admin/DB CLI (pulsys-db) on PATH, with no entrypoint wrapper. This is the
# image the Helm chart and the release pipeline target
# (ghcr.io/pulsys-io/pulsys). For the zero-config local dev stack, see the
# multi-stage build in ../../docker/Dockerfile used by compose.yaml.
FROM golang:1.27-bookworm@sha256:d545147393d9f53226bb60624f0f53a6173493c9d3eb456ec800e15b9152036e AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
ARG VERSION=dev
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X main.version=${VERSION}" -o /out/pulsys ./cmd/pulsys && \
    CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/pulsys-db ./cmd/pulsys-db

FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
RUN apk add --no-cache ca-certificates && \
    adduser -D -H -u 65532 -h /var/lib/pulsys nonroot && \
    mkdir -p /var/lib/pulsys/cache && chown 65532:65532 /var/lib/pulsys/cache
COPY --from=build /out/pulsys /usr/local/bin/pulsys
COPY --from=build /out/pulsys-db /usr/local/bin/pulsys-db
USER 65532:65532
EXPOSE 8080 6060
ENTRYPOINT ["pulsys"]
