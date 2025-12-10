# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

zig-ipmi is a Zig implementation of IPMI (Intelligent Platform Management Interface). The project is in early development.

## Build Commands

```bash
# Build the project
zig build

# Build and run
zig build run

# Run tests
zig build test

# Build in release mode
zig build -Doptimize=ReleaseSafe
```

## Project Structure

- `src/main.zig` - Application entry point
- `build.zig` - Build configuration (Zig 0.15+ API)
- `zig-out/` - Build output (gitignored)
- `.zig-cache/` - Build cache (gitignored)

## Zig Version

This project uses Zig 0.15.2. The build.zig uses the 0.15+ module API (`root_module` with `b.createModule()`).

## Git Commits

Do not add Claude as a co-author to commits.
