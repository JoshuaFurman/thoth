# Agent Instructions for Thoth EPUB Library

## Build/Test Commands
- **Build**: `go build .`
- **Run all tests**: `go test ./...`
- **Run single test**: `go test -run TestName ./package`
- **Format check**: `gofmt -l .`
- **Static analysis**: `go vet ./...`

## Code Style Guidelines

### Imports
- Group standard library imports first, then third-party packages
- Use blank lines between import groups

### Formatting
- Use `gofmt` for automatic formatting
- Follow standard Go formatting conventions

### Types & Naming
- Exported types/functions: PascalCase
- Unexported types/functions: camelCase
- Use meaningful names, avoid abbreviations

### Error Handling
- Return errors from functions, don't panic except in main()
- Define custom errors as package-level variables (e.g., `ErrNoRootfile`)
- Check and return errors immediately

### Structs & XML
- Use struct tags for XML unmarshaling: `xml:"tag>subtag"`
- Group related fields together
- Use embedded structs for composition

### Comments
- Package comments: `// Package name provides...`
- Exported functions/types: Comment with description
- No unnecessary comments on obvious code