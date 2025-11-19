# Learning-Golang-Backend

This repository contains sample code to learn building a backend in Go. It includes minimal project structure, examples of handlers, and CI configuration to help get started.

## Goals
- Provide a small, working Go backend skeleton
- Demonstrate project layout, building, testing, and CI
- Serve as a learning resource / template

## Contents
- main.go (entrypoint)
- handlers/ (HTTP handlers)
- models/ (data structures)
- go.mod
- .github/workflows/ci.yml (CI for tests & build)

## Prerequisites
- Go 1.20+ installed
- Git

## Build
From the repository root:
```
go build ./...
```

## Run (example)
```
go run main.go
# or if you have a `cmd/server` layout, run that
```

## Test
```
go test ./...
```

## Contributing
1. Create a branch: `git checkout -b my-feature`
2. Make changes, add tests
3. Open a pull request against `main`

## License
Add a license file if you plan to make this public (MIT/Apache-2.0 etc).
