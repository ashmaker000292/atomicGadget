# atomicGadget

![CI](https://img.shields.io/github/actions/workflow/status/ashmaker000292/atomicGadget/ci.yml?branch=main&label=CI) ![Go](https://img.shields.io/badge/go-1.21+-00ADD8) ![GoDoc](https://img.shields.io/badge/godoc-reference-00ADD8) ![License](https://img.shields.io/github/license/ashmaker000292/atomicGadget?color=blue)

atomicGadget is a lightweight Go HTTP microservice built with the standard library and gorilla/mux. It exposes /api/health for health checks and /api/items for CRUD operations, with thread-safe in-memory storage, request logging middleware, panic recovery middleware, and graceful shutdown on SIGINT/SIGTERM. Ships with a multi-stage Dockerfile and CI pipeline.

## Features

- GitHub Actions CI with go test and go build
- Request logging middleware with method, path, and duration
- /api/items endpoint with thread-safe in-memory CRUD storage (sync.RWMutex)
- /api/health endpoint returning JSON status and timestamp
- Panic recovery middleware with stack trace printing
- Multi-stage Dockerfile: golang:1.21-alpine builder, alpine:3.19 final
- HTTP server with gorilla/mux routing and standard net/http handlers

## Prerequisites

- Go 1.21 or higher
- Docker (optional, for containerized deployment)

## Installation

```bash
go get https://github.com/ashmaker000292/atomicGadget
# or build from source
git clone https://github.com/ashmaker000292/atomicGadget.git
cd atomicGadget && go build -o bin/server cmd/server/main.go
# or run with Docker
docker build -t atomicGadget . && docker run -p 8080:8080 atomicGadget
```

## Usage

```bash
# Run the server (defaults to :8080)
go run cmd/server/main.go
# => Server starting on :8080

# Build a production binary
go build -o bin/server cmd/server/main.go

# Run with a custom port
PORT=3000 ./bin/server

# Health check
curl http://localhost:8080/api/health
# => {"status":"ok","timestamp":"2024-01-15T10:30:00Z"}

# Run tests
go test ./... -v

# Build with Docker
docker build -t atomicGadget .
docker run -p 8080:8080 atomicGadget
```

## Project Structure

```
atomicGadget/
├── cmd/server/main.go
├── internal/
│   ├── handler/handler.go
│   └── middleware/middleware.go
├── go.mod  go.sum  Dockerfile  Makefile  .env.example
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
go test ./... -v
# with coverage
go test ./... -cover -coverprofile=coverage.out
```

## FAQ

**Is this production-ready?**
Yes, atomicGadget includes tests, CI/CD, and documentation. However, you should review the code and adapt it to your specific needs before deploying.

**Can I use this in my project?**
Yes, atomicGadget is licensed under the MIT. See the [LICENSE](LICENSE) file for details.

**How do I report a bug?**
Please [open an issue](https://github.com/ashmaker000292/atomicGadget/issues/new?template=bug_report.md) using the bug report template.

**How do I request a feature?**
Please [open an issue](https://github.com/ashmaker000292/atomicGadget/issues/new?template=feature_request.md) using the feature request template.

**How can I contribute?**
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the MIT -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 omar smith.
