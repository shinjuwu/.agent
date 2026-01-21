---
name: go-refactor
description: Apply specific rigorous Golang standards to a given file or directory.
---

# Skill: Golang Idiomatic Refactor

## Description
Apply specific rigorous Golang standards to a given file or directory.

## Instructions
When I ask you to "Refactor [File]", execute the following steps strictly:
1. **Error Handling:** Ensure no ignored errors (`_`). Wrap errors with `fmt.Errorf("context: %w", err)`.
2. **Context:** Ensure all I/O functions accept `context.Context` as the first argument.
3. **Concurrency:** Check for potential goroutine leaks. Ensure `WaitGroup` is used correctly.
4. **Verification:** After refactoring, run `go test ./...` immediately. If it fails, rollback and fix.

## Tools
- Terminal: `go fmt`, `go vet`, `golangci-lint`
