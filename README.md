# mcp-kit-go

Go runtime for **Helms AI MCP Kit** (`github.com/Helms-AI/mcp-kit-go`).

> **Canonical Umbrella & Documentation Portal**: [Helms-AI/mcp-kit](https://github.com/Helms-AI/mcp-kit)

`mcp-kit-go` combines a strongly typed, generic dual CLI + MCP command registry (`command.Spec[In, Out]`) built on the official Go MCP SDK (`github.com/modelcontextprotocol/go-sdk/mcp`) with Helms AI MCP Kit runtime invariants:

- **`command`**: Generic `Spec[In, Out]` dual CLI + MCP registry, `Invoker`, `Context` (`RequestID`, `ReadOnly`, `Audit`, `Caller`), `Register[In, Out]`, `DispatchCLI`, and `VerifyParity`.
- **`mcpserver`**: Official `mcp.Server` adapter (`New`, `ServeStdio`, `ServeTransport`) that enforces `ReadOnly` mode by stripping write tools and swapping `ReadOnlyDescription`.
- **`guards`**: `x-mcp-read-only` header parsing, `x-request-id` extraction/generation, `[WRITE]` tool description prefix & parity validation (`ValidateToolInvariants`), and Kubernetes file-store protection (`AssertNotInKubernetes`).
- **`audit`**: Structured `Writer` interface with `MemoryWriter`, `JSONLFileWriter`, and `NopWriter`.
- **`health`**: `/healthz` (liveness) and `/readyz` (readiness) HTTP handler with parallel pluggable `ReadinessCheck` map and timeouts.
- **`vendorclient`**: Origin-guarded, redirect-refusing HTTP client with bearer auth, `x-request-id` propagation, and configurable retry/backoff policy (`DoJSON[T]`).

## Requirements

- Go `1.24+`

## Installation

```bash
go get github.com/Helms-AI/mcp-kit-go@latest
```

## Quick Start

```go
package main

import (
	"context"
	"flag"
	"log"

	"github.com/Helms-AI/mcp-kit-go/audit"
	"github.com/Helms-AI/mcp-kit-go/command"
	"github.com/Helms-AI/mcp-kit-go/mcpserver"
)

type PingIn struct {
	Message string `json:"message,omitempty" jsonschema:"optional message to echo"`
}

type PingOut struct {
	Reply string `json:"reply"`
}

func main() {
	reg := command.NewRegistry()
	err := command.Register(reg, command.Spec[PingIn, PingOut]{
		Name:    "demo.ping",
		CLIPath: []string{"ping"},
		CLI: &command.CLI[PingIn]{
			Usage: "ping [--message TEXT]",
			Flags: func(fs *flag.FlagSet, in *PingIn) {
				fs.StringVar(&in.Message, "message", "pong", "message to echo")
			},
		},
		MCP: &command.MCP{
			Tool:        "demo_ping",
			Description: "Echo a ping message.",
		},
		Run: func(_ context.Context, _ command.Context, in PingIn) (PingOut, error) {
			if in.Message == "" {
				in.Message = "pong"
			}
			return PingOut{Reply: in.Message}, nil
		},
	})
	if err != nil {
		log.Fatal(err)
	}

	srv, err := mcpserver.New(mcpserver.Config{
		Name:       "demo",
		Version:    "0.1.0",
		ToolPrefix: "demo",
		Audit:      audit.NewMemoryWriter(),
	}, reg)
	if err != nil {
		log.Fatal(err)
	}

	if err := srv.ServeStdio(context.Background()); err != nil {
		log.Fatal(err)
	}
}
```

## Development

```bash
go vet ./...
go test -race -coverprofile=coverage.out ./...
go tool cover -func=coverage.out
```

## License

MIT — see [LICENSE](./LICENSE).
