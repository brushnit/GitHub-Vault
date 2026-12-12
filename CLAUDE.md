# CLAUDE.md

# Vault Rules

Structure rules for agents that add or edit notes in this vault. Match the existing notes.

## Layout

| Path | Holds | `type` |
|---|---|---|
| `GitHub Projects Index.md` | Home page. Lists every group, project and concept by topic. Do not rename it or remove its frontmatter. | `index` |
| `Projects/<Group>/<Group> Hub.md` | One hub per group | `hub` |
| `Projects/<Group>/<repo-name>.md` | One note per repository. `Projects/Standalone/` has no hub. | `project` |
| `Concepts/<Concept>.md` | One general concept per note | `concept` |

A new project or concept gets a line in the index. A new project also gets a line in its group hub.

## Frontmatter and tags

```yaml
# Project note
type: project
group: <Group>
status: implemented # or prototype, stub, plan-only
stack:
  - <Language or tool>
aliases: []
tags:
  - project/<group>
  - tech/<tool>
```

```yaml
# Concept note
type: concept
aliases: []
tags:
  - concept
  - <topic>
```

Tags are lowercase and hyphenated. Reuse an existing tag before you make a new one.

## Links and callouts

- Link vault notes with wikilinks (`[[Note]]`). Use Markdown links only for external URLs.
- A concept note gives a general definition, then lists project facts under `## Used in`. Each bullet starts with the project link.
- Use the callouts that the vault already uses: `[!abstract] Summary`, `[!note] General background`, `[!bug] Known defect`, `[!warning]`, `[!success] Lessons learned`.

## Lessons learned

- Put the lessons from a repository in that repository's project note. Group them by topic, for example CSS, Testing, Deployment, Git.
- Write each lesson as a general rule that also works in other projects. Use the project only as the example.

# Vault Standards

Content standards for agents that add or edit notes in this vault.

Everything in this repository is public. The repository is public on GitHub, and the notes are published as web pages.

## Writing

- Keep notes short. Show, do not explain:
  - a code block for each pattern, command or configuration
  - a Mermaid `flowchart` for each flow, layout or history
  - text only for what the code or diagram does not show: the reason, the trap, the result
- Do not write long explanations or a story of how the work was done.

## Personal information

- Do not write personally identifiable information: real names, email addresses, phone numbers, postal addresses, account numbers or account IDs, and employer names.
- Do not mention a job, a workplace, or where the notes will be used.
- The only allowed identifier is the GitHub username `brushnit`. This includes URLs that contain it, such as `github.com/brushnit/...` and `brushnit.github.io`.
- Replace other personal values with placeholders in angle brackets, for example `<USER>`, `<NAME>` or `<PROFILE_ID>`.

## Machine and network specifics

Write notes so that they make sense on any computer and on any network. Do not write:

- Absolute local paths, user folder names or drive letters. Use paths relative to the repository root, or placeholders such as `<vault-path>`.
- Machine names, IP addresses, private host names or internal URLs.
- Facts about the machine that wrote the note, such as its operating system, shell, or installed tools and versions. Write requirements instead, for example "Needs Node 22.22 or later".
- Workarounds for the local setup, such as a missing tool, a proxy, a rate limit or a sign-in prompt. Write the general method.
- Tool output (logs, stack traces, HTTP headers) that contains any of the values above. Remove those values first.

## Before you commit

Check the added lines for names, email addresses, local paths, user folder names, machine names and IP addresses. Remove or replace each one.
