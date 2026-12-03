# Security Policy

## Supported Versions

Security fixes target `main` and the [latest tagged release](https://github.com/amer8/gomod-lens/releases/latest).

## Reporting a Vulnerability

Report vulnerabilities through the [private vulnerability reporting form](https://github.com/amer8/gomod-lens/security/advisories/new).

Helpful reports include:

- affected version or commit
- reproduction steps
- impact and affected environment
- any relevant logs or screenshots

## Deployment Note

The application runs as static HTML, JavaScript and Go/WASM. It has no
application backend and does not run the Go toolchain on a server. It sends
public module paths and versions from the visitor's browser to the Go module
mirror, deps.dev, OSV and GitHub Search. Do not enter private module paths or
other sensitive identifiers. See [PRIVACY.md](PRIVACY.md) for external requests
and browser caching.
