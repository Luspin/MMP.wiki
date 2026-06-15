# Agent Guidelines

## Project Scope
- This repository is a Markdown wiki for WSL and Ubuntu development setup notes, not an application codebase.
- Do not run package installation, WSL management, or destructive cleanup commands from the docs unless the user explicitly asks you to execute them.
- There is no build or test pipeline. Validate changes by reviewing Markdown rendering, command syntax, links, and navigation footers.

## Documentation Style
- Treat [Home.md](Home.md) as the entry point and [Development/](Development/) as the current topic area.
- Preserve Obsidian-style wiki links for internal pages, such as `[[Essential Packages]]`, instead of converting them to Markdown links.
- Use GitHub-style admonitions exactly as written: `> [!NOTE]`, `> [!IMPORTANT]`, and `> [!CAUTION]`.
- Keep sequential footer navigation when adding or moving pages: `Previous Article`, `Next Article`, and `Reference Documentation` blocks should stay consistent with neighboring pages.

## Command Examples
- Commands are intentionally verbose for readers who are new to Linux or CLIs; prefer long-form flags such as `--assume-yes`, `--distribution`, and `--output-document=`.
- Use fenced code blocks with explicit languages, especially `bash` for WSL Ubuntu commands and `powershell` for Windows commands.
- Preserve multi-line shell continuations and avoid collapsing instructional command blocks into dense one-liners.
- Keep explanatory comments close to the command or package they describe.

## Package Lists
- For package installation examples, follow the pattern in [Development/Essential Packages.md](Development/Essential%20Packages.md): Bash arrays grouped by role, with short per-package comments.
- Include optional validation steps when a page installs tools or environment features.
- When documenting version-specific tools, include a note that readers should verify current upstream instructions if they are reading later.