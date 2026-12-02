# claude-plugins

The plugins of hpcsc for Claude Code. This repository holds only the marketplace file, [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json). Each plugin is in its own repository, and Claude Code clones that repository when you install the plugin.

| Plugin | What it does |
|---|---|
| [`step-diagrams`](https://github.com/hpcsc/step-diagrams) | Draws diagrams that play step by step: boxes, arrows and moving dots, in one HTML file |
| [`layer-diagrams`](https://github.com/hpcsc/layer-diagrams) | Draws the layers of some code as an interactive map, and checks that every import points down a layer |

## Install

In Claude Code:

```
/plugin marketplace add git@personal.github.com:hpcsc/claude-plugins.git
/plugin install step-diagrams@hpcsc
/plugin install layer-diagrams@hpcsc
```

The repositories are private, so each address uses the SSH host `personal.github.com`. `~/.ssh/config` connects this host to github.com with the SSH key of hpcsc. Without it, git chooses the key by folder, with `includeIf` in `~/.gitconfig`. Claude Code clones each plugin into `~/.claude/plugins`, which is not one of those folders, so git uses the default key, and GitHub answers "Repository not found". A machine that does not have the `personal.github.com` host in `~/.ssh/config` cannot install these plugins.

## Update

```sh
claude plugin marketplace update hpcsc
claude plugin update step-diagrams@hpcsc
```

Restart Claude Code after an update. Claude Code keeps each installed plugin in a folder named by its version, for example `~/.claude/plugins/cache/hpcsc/step-diagrams/0.1.0`. Change the version of a plugin for each change that you want to install: in its `.claude-plugin/plugin.json`, and in its `package.json`. A test in each plugin repository keeps the two versions the same.

## Try a change before you push it

Start Claude Code with your clone as the plugin. This loads the plugin for one session only:

```sh
claude --plugin-dir ~/Personal/Code/step-diagrams
```

## Add a plugin

1. In the repository of the plugin, add `.claude-plugin/plugin.json` and `skills/<name>/SKILL.md`. A skill finds the files of its repository at `${CLAUDE_PLUGIN_ROOT}`.
2. Add an entry to `plugins` in `.claude-plugin/marketplace.json`. Give it `"source": { "source": "url", "url": "git@personal.github.com:hpcsc/<repository>.git" }`.
3. Run `claude plugin validate .claude-plugin/marketplace.json`.
