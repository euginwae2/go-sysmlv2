# Go-SysMLv2

[![Go Report Card](https://goreportcard.com/badge/github.com/euginwae2/go-sysmlv2)](https://goreportcard.com/report/github.com/euginwae2/go-sysmlv2)
[![Go Reference](https://pkg.go.dev/badge/github.com/euginwae2/go-sysmlv2.svg)](https://pkg.go.dev/github.com/euginwae2/go-sysmlv2)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/euginwae2/go-sysmlv2/go.yml?branch=main)
[![License](https://img.shields.io/github/license/euginwae2/go-sysmlv2)](https://github.com/euginwae2/go-sysmlv2/blob/main/LICENSE)

A native Go (Golang) implementation of the [SysMLv2 standard](https://sysml.org/). This project provides a set of packages and tools to parse, validate, and manipulate SysMLv2 models.

## 🚀 Project Status: Alpha

This project is in its early stages and under active development. The API is not yet stable and may change. We welcome contributors!

## ✨ Features

- [ ] Parse SysMLv2 textual syntax.
- [ ] Provide a native Go struct-based representation of the SysMLv2 model.
- [ ] Validate models against SysMLv2 specification rules.
- [ ] A CLI tool for common operations (e.g., `validate`, `parse`).
- [ ] (Future) Implementation of the standard SysMLv2 API.

## 📦 Installation

### As a Library

To use this package in your own Go project:

```bash
go get [github.com/euginwae2/go-sysmlv2](https://github.com/euginwae2/go-sysmlv2)
```

### As a CLI Tool

You can install the command-line tool directly:

```bash
go install [github.com/euginwae2/go-sysmlv2/cmd/sysmlv2-cli@latest](https://github.com/euginwae2/go-sysmlv2/cmd/sysmlv2-cli@latest)
```

## Usage

### Library Example

Here's a simple example of how to use the library to parse a file:

```go
package main

import (
	"fmt"
	"log"

	"[github.com/euginwae2/go-sysmlv2/pkg/parser](https://github.com/euginwae2/go-sysmlv2/pkg/parser)"
)

func main() {
	// (Note: This API is hypothetical and will be defined by the project)
	model, err := parser.ParseFile("path/to/my_model.sysml")
	if err != nil {
		log.Fatalf("Failed to parse model: %v", err)
	}

	fmt.Printf("Successfully parsed model: %s\n", model.Name)
}
```

### CLI Example

Once installed, you can use the CLI to validate a model file:

```bash
# Validate a SysMLv2 file
sysmlv2-cli validate path/to/my_model.sysml
```

## 🤝 Contributing

We welcome contributions of all kinds! Whether it's bug reports, feature requests, or pull requests, your help is appreciated.

Please feel free to **open an issue** to discuss a new feature or bug, or **submit a pull request** with your changes.

## ⚖️ License

This project is licensed under the **Apache 2.0** license. See the `LICENSE` file for details.
