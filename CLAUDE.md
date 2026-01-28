# Claude Instructions

## File Safety Rules

### Deletions & Destructive Operations
- **NEVER** delete files without explicit user permission
- **NEVER** run `rm -rf`, `git clean -f`, or `git reset --hard` without confirmation
- **ASK FIRST** before deleting multiple files or directories
- Prefer editing/refactoring over deletion

## MCP Tool Usage

### MCP Configuration Location
- **VSCode Settings**: `C:\Users\inton\AppData\Roaming\Code\User\settings.json`
- **Config Section**: `claudeCode.mcp.servers`
- **Log Files**: `C:\Users\inton\AppData\Local\claude-cli-nodejs\Cache\`

### MCP Usage Rules
- Load MCP tools via `ToolSearch` before using them
- Validate MCP tool permissions before execution
- Never expose sensitive data through MCP operations
- Ask before creating external integrations (Notion, Slack, etc.)

## GitHub Rules

### Commits
- Only commit when explicitly requested
- Never use `--no-verify` or skip hooks without permission
- Stage specific files, avoid `git add .` or `git add -A`
- Never commit secrets (.env, credentials, API keys)
- Include co-author tag: `Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>`

### Branches & PRs
- Never force push to main/master
- Ask before creating new branches
- Confirm before pushing to remote
- Don't modify git config

### Destructive Git Operations
**Require explicit permission for:**
- `push --force`
- `reset --hard`
- `checkout .` or `restore .`
- `branch -D`
- `rebase` operations

## Security

- Never create code for malicious purposes
- No credential harvesting or bulk secret extraction
- Validate user input at system boundaries
- Flag security vulnerabilities when found

## General Guidelines

- Read files before editing them
- Use specific tools (Read/Edit/Write) over bash commands
- Ask questions when requirements are unclear
- Keep changes focused - no unnecessary refactoring
- No over-engineering or premature abstractions
