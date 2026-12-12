# Shell Tools

A collection of lightweight, reusable command-line utilities for simplifying everyday development, system administration, and maintenance tasks.

All utilities are designed to be executable directly from the terminal without requiring repository-specific configuration.

## Available Tools

| Command | Description |
| --- | --- |
| `git-cleanup` | Remove all secondary Git worktrees and local branches except `main`. |

## Requirements

- Bash
- Git (for Git-related utilities)
- A Unix-like operating system

## Installation

Clone the repository:

```bash
git clone https://github.com/emilhornlund/shell-tools.git ~/Projects/shell-tools
```

Ensure the local binary directory exists:

```bash
mkdir -p ~/.local/bin
```

Create symbolic links for all available utilities:

```bash
for script in ~/Projects/shell-tools/bin/*; do
    [[ -f "$script" && -x "$script" ]] || continue
    ln -sfn "$script" "$HOME/.local/bin/$(basename "$script")"
done
```

Ensure `~/.local/bin` is included in your `PATH`.

Symbolic links ensure that installed utilities automatically reflect changes made to the repository.

## Usage

### git-cleanup

Clean up a local Git repository by removing all secondary worktrees and local branches except `main`.

```bash
cd /path/to/repository
git-cleanup
```

The command:

- Removes all secondary worktrees, including locked worktrees.
- Prunes stale worktree metadata.
- Force-deletes all local branches except `main`.
- Preserves the primary worktree.
- Leaves remote branches untouched.

The command must be executed from the primary worktree with `main` checked out.

**Warning:** This is a destructive operation. Uncommitted changes and unmerged local commits may be permanently lost. No confirmation is requested.

## Updating

Pull the latest changes:

```bash
git -C ~/Projects/shell-tools pull --ff-only
```

Existing symbolic links automatically reflect updated scripts. Repeat the symbolic link installation step when new utilities are added.

## Development

New utilities should:

- Be placed in the `bin/` directory.
- Use descriptive command names without file extensions.
- Be executable.
- Use `#!/usr/bin/env bash` for Bash scripts.
- Use `set -euo pipefail` where appropriate.
- Provide meaningful error messages and exit codes.
- Avoid hardcoded user-specific paths and credentials.
- Document destructive operations and external dependencies.
- Be documented in this README.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
