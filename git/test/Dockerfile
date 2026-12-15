FROM golang:1.27.5-trixie@sha256:0927a69e8e51ee2a7c8a9eebd81faf0dc9b363f3192a7e84f8c9b41635565f3c

WORKDIR /workspace/go-commons

COPY go.mod go.sum ./
RUN go mod download

# Build context is the repository root, so the tests run against the checked-out source.
COPY . .

CMD ["go", "test", "-v", "-tags", "gittest", "./git/test"]
