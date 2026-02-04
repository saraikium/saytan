# @saytan/cli

CLI tool for adding saytan packages to your project. The only published package.

## Purpose

Fetches source code (types, interfaces, tests, DESIGN.md) from the saytan repo and copies it into the user's project. Like shadcn — the code becomes yours. No runtime dependency on saytan.

## Commands

```bash
# Add a package to your project
bunx @saytan/cli add db
bunx @saytan/cli add auth telemetry

# List available packages
bunx @saytan/cli list

# Initialize saytan in a project (sets up directory structure, base config)
bunx @saytan/cli init
```

## How it works

1. Reads a registry file from the saytan repo (or bundled) that maps package names to file lists
2. Fetches the source files for the requested package
3. Copies them into the user's project (default: `src/saytan/` or configurable)
4. Installs any required peer dependencies (effect, drizzle-orm, etc.)
5. Done — the code is theirs

## What gets copied

For each package, the user gets:
- Source files (types, interfaces, implementation where it exists)
- Tests
- DESIGN.md (serves as documentation and AI context)

## Dependencies

- **@saytan/*:** None (this is the distribution tool, not part of the framework)
- **External:** commander (CLI parsing), picocolors (terminal output)

## Status

Not yet implemented. Design phase.
