# OpenCode Commit Message Skill

A shareable OpenCode skill for writing accurate Conventional Commit messages and keeping changes organized into focused, reviewable commits.

The skill drafts commit messages only. It does not stage changes, create commits, or perform other Git operations.

## Install

Clone this repository into OpenCode's global skills directory:

```powershell
git clone https://github.com/Terriakidesu/opencode-commit-message-skill.git "$env:USERPROFILE\.config\opencode\skills\commit-message"
```

On macOS or Linux:

```sh
git clone https://github.com/Terriakidesu/opencode-commit-message-skill.git ~/.config/opencode/skills/commit-message
```

The resulting directory should contain `SKILL.md`. Restart or reload OpenCode if it is already running.

## What it covers

- Conventional Commit format, types, scopes, and breaking-change footers
- Evidence-based message drafting from staged changes
- Small, focused commits grouped by logical change, with implementation and required tests kept together
- Safety rules against staging, committing, or exposing sensitive information

## License

MIT. See [LICENSE](LICENSE).
