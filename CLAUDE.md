# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Go Fundamentals & Best Practices** - An interactive tutorial platform for learning Go (Golang). Features a Go backend API and Vue.js frontend that allows users to read tutorials, run code examples, and track progress.

## Quick Commands

```bash
# Development
task be:dev              # Start Go backend server (port 8080) with live reload
task fe:dev              # Start Vue frontend dev server (port 5173)
task dev                 # Start both (parallel)

# Build
task build               # Build both backend and frontend
task be:build            # Build Go backend only

# Linting & Quality
task lint                # Run all linters (Go + Vue)
task be:lint             # Run golangci-lint only
task fe:lint             # Run Vue eslint only

# Testing
task test                # Run all Go tests
task be:test-coverage    # Run tests with coverage report
go test -v ./internal/parser/...          # Run tests in a specific package
go test -v -run TestParseTutorial ./...   # Run a single test by name

# Verification (runs fmt, lint, test)
task verify              # Run all checks before commit

# Docker
task docker-up           # Start services with Docker Compose
task docker-down         # Stop services
```

## Architecture

### Backend (Go)

- **Entry point:** `cmd/server/main.go`
- **HTTP handlers:** `internal/api/handlers.go` and `routes.go`
- **Code execution:** `internal/executor/` - Runs user Go code in sandboxed environment
- **Tutorial parsing:** `internal/parser/` - Parses markdown tutorials (supports both directory-based and legacy single-file formats)
- **Progress storage:** `internal/storage/progress.go`
- **Models:** `pkg/models/` - Tutorial, Section, CodeExample, UserProgress

### Frontend (Vue 3 + TypeScript)

Located in `frontend/src/`:
- **Components:** TutorialViewer, SectionViewer, CodeRunner, CodeEditor
- **Composables:** useTutorial, useCodeExecution, useSyntaxHighlight
- **State:** Pinia store in `stores/progress.ts`
- **API client:** `services/api.ts`

### Tutorial Content

**Directory-based format (preferred):**
```
tutorials/tutorial-N/
├── tutorial.yaml       # Metadata (id, title, duration, difficulty, prerequisites)
├── sections/           # Numbered markdown files (01-intro.md, 02-topic.md)
└── instructor/         # Optional instructor notes matching section filenames
```

The parser auto-detects format and prefers directory-based when available.

## Code Examples in Markdown

```markdown
<!-- Full program - auto-detected as runnable -->
```go
package main
func main() { fmt.Println("Hello") }
```

<!-- Snippet - auto-wrapped with package main -->
```go snippet
fmt.Println("Hello, World!")
```
```

The `snippet` attribute triggers auto-wrapping with `package main`, `func main()`, and detected imports.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tutorials` | List all tutorials (metadata only) |
| GET | `/api/tutorials/:id` | Get full tutorial with sections |
| GET | `/api/tutorials/:id?instructor=true` | Include instructor notes |
| POST | `/api/execute` | Execute Go code |
| GET/POST | `/api/progress` | Get/update user progress |

## Code Execution Security

The executor (`internal/executor/runner.go`) validates code before running:
- **Blocked imports:** `net`, `os/exec`, `syscall`, `unsafe`, `plugin`
- **Timeout:** 10 seconds default
- **Isolated:** Runs in temporary directory, cleaned up after

## Go Code Style Guidelines

The project uses strict linting via `golangci-lint`. Key rules to follow:

### Magic Numbers
Always use named constants:
```go
// BAD: timeout := 10 * time.Second
// GOOD:
const defaultTimeout = 10 * time.Second
timeout := defaultTimeout
```

### Variable Shadowing
Avoid reusing `err` in nested scopes. Use descriptive names:
```go
// BAD: if err := cleanup(); err != nil { // shadows outer err
// GOOD: if cleanupErr := cleanup(); cleanupErr != nil {
```

### Import/Parameter Shadowing
Don't name parameters the same as imported packages:
```go
// BAD: func NewHandlers(parser *parser.Parser)
// GOOD: func NewHandlers(tutorialParser *parser.Parser)
```

### Cognitive Complexity
Keep functions simple (max complexity 20). Extract helper functions for nested loops and conditions.

### Line Length
Max 150 characters. Break long function signatures:
```go
func NewHandlers(
    parser *parser.TutorialParser,
    executor *executor.CodeExecutor,
) (*Handlers, error) {
```

### Named Return Values
When using named returns, use `=` not `:=`:
```go
func parse(s string) (result string, err error) {
    result = strings.TrimSpace(s) // assigns to return variable
    return result, nil
}
```

### Other Patterns
- Use `TrimPrefix`/`TrimSuffix` instead of `Trim` with repeated characters
- Use restrictive file permissions (0600 for sensitive files)
- Use instance loggers instead of global `slog`
- Use `switch` instead of `if-else` chains for multiple conditions
- Use `for i := range n` instead of `for i := 0; i < n; i++` (Go 1.22+)

## Environment

- Backend: port 8080
- Frontend dev server: port 5173
- CORS enabled for cross-origin requests

## Useful Files

- `Taskfile.yml` - Main task runner (includes backend and frontend tasks)
- `tasks/Taskfile.backend.yml` - Backend-specific tasks (be:*)
- `tasks/Taskfile.frontend.yml` - Frontend-specific tasks (fe:*)
- `.golangci.yml` - Go linter configuration
- `compose.yaml` - Docker Compose setup
