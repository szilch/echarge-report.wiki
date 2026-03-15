# Developer Documentation

Welcome to the Developer Documentation for `echarge-report`. This section is for those who want to contribute to the project or build it from source.

## Prerequisites

- [Go](https://go.dev/dl/) v1.18+

## Build & Run

| Command      | Description            |
| ------------ | ---------------------- |
| `make build` | Compile the binary     |
| `make run`   | Compile and run        |
| `make clean` | Remove build artifacts |

```bash
git clone https://github.com/szilch/echarge-report.git
cd echarge-report
make build   # binary is placed in bin/
```

## Extending the Tool

- [[How to add a new wallbox adapter]]
- [[How to add a new output format]]
- [[How to add a new smarthome provider]]

## Docker Build

If you want to build the Docker image locally instead of pulling it from the registry, you can use the Makefile:

```bash
make docker-build
```

## Libraries Used

- [spf13/cobra](https://github.com/spf13/cobra) — CLI framework
- [spf13/viper](https://github.com/spf13/viper) — Configuration management
- [fatih/color](https://github.com/fatih/color) — Colored terminal output
- [jung-kurt/gofpdf](https://github.com/jung-kurt/gofpdf) — PDF generation
- [pdfcpu/pdfcpu](https://github.com/pdfcpu/pdfcpu) — PDF merging and manipulation
