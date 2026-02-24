# ccpsandyass-mcp-research

Infrastructure and development environment for CCPSANDYASS CyberMap distributed file processing system with semantic code search capabilities.

## Tech Stack

- **Python** (40%) - Core development language, MCP server implementation, automation scripts
- **Shell Script** (30%) - Container orchestration, service startup, initialization scripts
- **YAML** (20%) - Language grammar definitions, Docker Compose configurations, DevContainer settings
- **Dockerfile** (5%) - Container image definitions
- **JSON** (5%) - Configuration files, DevContainer specifications

## Architecture

### Development Container Environment
VS Code Dev Containers providing a reproducible development environment with Python 3.13, Node.js 20, Go, and Rust. Includes CodePro quality tools (Ruff, Mypy) and Docker-in-Docker support for containerized development workflows.

### MCP Server Infrastructure
Python-based Model Context Protocol server that enables semantic code search across 16+ ClaudeBox projects. Communicates with Pommel search daemons via Docker shared networking, providing project-specific and cross-project code discovery capabilities.

### Semantic Code Search Integration
Pommel v0.5.2 semantic search engine with Ollama embedding generation. Supports 14 programming languages (Python, TypeScript, JavaScript, Java, Kotlin, Swift, Go, Rust, C#, PHP, Dart, Elixir, Solidity) through tree-sitter grammar definitions.

### Database & Caching Layer
PostgreSQL for relational data storage and Redis for caching, orchestrated via Docker Compose. Services run on internal ports with selective external exposure.

### Process Management
Supervisor-based service orchestration managing multiple background processes including the MCP server, Pommel daemon, and database services within a single container.

### Secret Management
Git-crypt encryption system for protecting sensitive credentials and API keys. Configuration defines encrypted file patterns through git attributes.

### Persistent Authentication
SSH and Git credential persistence for seamless container operations across sessions.

## Key Features

- **Semantic Code Search**: Query code across 16+ ClaudeBox projects using natural language via Pommel integration
- **Cross-Project Discovery**: Search capabilities span entire ClaudeBox development ecosystem
- **Containerized Development**: Reproducible VS Code Dev Container with full toolchain
- **Quality Tooling**: Built-in Ruff linting and Mypy type checking for Python
- **Multi-Language Support**: Grammar definitions for 14 programming languages
- **Persistent Services**: Supervisor-managed background services for databases and search
- **Secret Protection**: Git-crypt encryption for sensitive configuration
- **OAuth Authentication**: GitHub CLI integration for container authentication

## Development Activity

**Recent Work (January-February 2026)**:
- Migrated to native Claude Code installer with auto-update capability
- Added CodePro quality tools (Ruff, Mypy) to development container
- Implemented persistent SSH/Git authentication for container workflows
- Configured git-crypt encryption for secret management
- Fixed OAuth configuration in Docker Compose orchestration

**Project Evolution**:
- Initial project setup (January 2026)
- Rapid iteration on container configuration and authentication patterns
- Focus on developer experience and automation tooling

---

*Auto-generated portfolio view by ClaudeBox*
