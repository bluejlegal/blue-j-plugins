# blue-j-plugins

Plugins that connect AI assistants to the Blue J MCP server.

What the plugin does and how to install it is in [plugins/blue-j/README.md](plugins/blue-j/README.md). This file is for people working on the repo.


## Adding an assistant

How an assistant is added depends on what it reads:

- **It reads plugin folders** (Claude, OpenAI Codex, GitHub Copilot, etc.): add its manifest inside `plugins/blue-j/`, and its listing file at the top of the repo. It uses the same skill and MCP config, with no copies.
- **It needs its own bundle** (Microsoft 365 Copilot): We will need to create a new folder and follow Microsoft's [guide](https://learn.microsoft.com/en-us/plugins/isv-publisher-guide) on building a plugin. Add a CI check that fails when the copy differs from `plugins/blue-j/skills/`.

Either way, add an install section for it to `plugins/blue-j/README.md`.

## Editing the skill

Edit the skill only in `plugins/blue-j/skills/`.

## Editing the READMEs

`plugins/blue-j/README.md` is the only user-facing README, shared by every assistant.

- Keep it assistant-neutral. Only installing differs between assistants, so each one gets its own section under **Install**.
- Claude's plugin directory shows the README in the plugin folder, and falls back to this one. It needs at least 40 words.
- Each assistant's listing text comes from its own manifest (such as `description` in `plugin.json`), not from the README.
- Everyone who installs the plugin gets its README. 

## Trying changes

- **Claude Code:** start it with `claude --plugin-dir plugins/blue-j`, then run `/mcp` to sign in to Blue J.
- **Claude (claude.ai, Desktop, Cowork):** zip the `plugins/blue-j` folder and upload it under **Customize › Plugins › Add › Upload plugin**. To try a new version, remove the old upload first.

Don't commit `headers` in `.mcp.json` or share a zip built while it has them. Everyone who installs the plugin gets that file.

## Validating changes

### Claude
```
claude plugin validate --strict plugins/blue-j
claude plugin validate --strict .
```

Before submitting to the Claude directory, also run `claude plugin validate --profile directory plugins/blue-j`, which fails on anything the directory would refuse.
