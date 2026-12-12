[brushnit.github.io/GitHub-Vault](https://brushnit.github.io/GitHub-Vault/)

## Mono-vault for documentation. Integrate Claude Code by....

1. Custom skill for using vault with `<absolute-path>/<relative-path-from-skill-call-location>/`
2. `permissions.additionalDirectories` the absolute vault path in `~/.claude/settings.json`
3. `~/.claude/CLAUDE.md` snippet instructing use of skill

## Other Ideas

1. `permissions.additionalDirectories` the vault path in `~/.claude/settings.json`, with `CLAUDE.md` snippet instructing use. Using vault layout convention e.g. `Projects/<repo-name>.md`
2. `_agent/` hidden layer using much of 1. but to separate AI agent space via write-scope permissions. For context, handoff notes, etc.
3. MCP?
4. Custom skill for obsidian, define how to access (absolute path + relative from where skill is called)

## Workflow

Edit in Obsidian, commit, push to `main`. GitHub builds and publishes. There is no other step.

1. Edit notes in Obsidian as in a normal vault.
2. Commit the changes with git.
3. Push to `main`.
4. The push starts workflow in `.github/workflows/deploy.yml`. It builds the site with [Quartz](https://quartz.jzhao.xyz/) and publishes it to GitHub Pages.

To see progress or errors, open the **Actions** tab of the repository. To build again without a new commit, open **Actions** > **Deploy Quartz site to GitHub Pages** > **Run workflow**.

### What gets published

All notes and all other files in the repository (images, PDFs) are published, except:

- `README.md`. It is for GitHub readers only.
- `.obsidian/`, `.github/` and other dot files and dot folders.
- `private/` and `templates/` folders at the vault root.
- Notes with `draft: true` in their frontmatter.

### Rules

- `GitHub Projects Index.md` is the home page. **Do not rename it and do not remove its frontmatter.** To use a different note as the home page, change the step "Make the index note the home page" in the workflow.
- The site settings (footer link, base URL, analytics, Quartz version) are in `.github/workflows/deploy.yml`. The repository has no Quartz config file.
- Quartz is pinned to version 5.5.0. Its plugins install at their latest version on each build, so a plugin release can change the site without a commit.
