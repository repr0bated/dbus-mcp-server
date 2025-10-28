# D-Bus MCP Server

Standalone MCP (Model Context Protocol) server for Linux system automation via D-Bus.

## Features

- **100+ Auto-discovered Tools** - Automatically discovers and exposes D-Bus services as MCP tools
- **Zero Configuration** - Works out of the box with sensible defaults
- **Secure by Default** - Sandboxed operations with strict validation
- **Multi-Agent System** - Orchestrated agents for different operations
- **Real-time Chat Interface** - Web-based chat UI for AI assistants

## Installation

```bash
cargo build --release
sudo install target/release/dbus-mcp /usr/local/bin/
sudo install target/release/dbus-orchestrator /usr/local/bin/
```

## Quick Start

```bash
# Start MCP server
dbus-mcp

# Start orchestrator
dbus-orchestrator
```

## Architecture

```
AI Assistant → MCP Server → D-Bus System Services
                ↓
         Orchestrator (Agent Manager)
                ↓
        Agent Agents (Executor, Systemd, etc.)
```

## License

MIT
