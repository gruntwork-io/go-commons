FROM golang:1.27.4-trixie@sha256:0265811751813d84b20ece57dc7af6c2f9832595c5e8dc3d138f05aca9f9bf28

WORKDIR /workspace/go-commons

COPY go.mod go.sum ./
RUN go mod download

# Build context is the repository root, so the tests run against the checked-out source.
COPY . .

CMD ["go", "test", "-v", "-tags", "gittest", "./git/test"]
