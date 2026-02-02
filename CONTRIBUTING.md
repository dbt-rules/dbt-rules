# Contributing

## Development Setup

```bash
brew bundle
task setup
```

## Commits

Use conventional commits format:
- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation changes
- `chore:` for maintenance tasks

Pre-commit hooks will validate your commit messages and run linting/formatting checks.

## Releases

Releases are automated via release-please. When you merge commits to `main`:
- Release-please creates/updates a release PR with version bumps and changelog
- Merging the release PR publishes a new version and creates a GitHub release


## Tool Split

**Brew** - System-level CLI tools:
- `pre-commit` - Git hook manager
- `go-task` - Task runner
- `pnpm` - Fast Node.js package manager

**pnpm** - Project-level Node.js dependencies:
- `@commitlint/cli` - Commit message linter
- `@commitlint/config-conventional` - Conventional commit rules

This ensures reproducible builds via lockfile while keeping CLI tools system-managed.
