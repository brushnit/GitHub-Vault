[brushnit.github.io/GitHub-Vault](https://brushnit.github.io/GitHub-Vault/)

### Mono-vault for documentation. Integrate Claude Code by....

1. Custom skill for using vault with `<absolute-path>/<relative-path-from-skill-call-location>/`
2. `permissions.additionalDirectories` the absolute vault path in `~/.claude/settings.json`
3. `~/.claude/CLAUDE.md` snippet instructing use of skill

### Other Ideas

1. `permissions.additionalDirectories` the vault path in `~/.claude/settings.json`, with `CLAUDE.md` snippet instructing use. Using vault layout convention e.g. `Projects/<repo-name>.md`
2. `_agent/` hidden layer using much of 1. but to separate AI agent space via write-scope permissions. For context, handoff notes, etc.
3. MCP?
4. Custom skill for obsidian, define how to access (absolute path + relative from where skill is called)
