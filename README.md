# zsh-claude-code

Claude-powered helpers for your zsh prompt. Ask questions, explain commands, and turn natural language into shell commands - without leaving the terminal.

All four features wrap the [`claude` CLI](https://code.claude.com/docs/en/overview) (Claude Code) in `--print` mode, so if you're already logged in with `claude auth login` there's nothing else to set up.

- **<kbd>Ctrl</kbd>+<kbd>X</kbd>** - describe a command in plain English, press to rewrite the line into shell.
- **<kbd>Alt</kbd>+<kbd>E</kbd>** - type or paste a command, press to print an explanation above it.

<img width="800" height="419" alt="WindowsTerminal_A85xYb6BzN" src="https://github.com/user-attachments/assets/fe3bd238-2171-46e3-b4d5-114dce65345c" />

## Features

| | What | Trigger | Default model |
|---|---|---|---|
| **Ask** | Terse answer to any dev/terminal question | `ask <question>` | `sonnet` |
| **Explain** | Summarize a command in natural, concise English | `explain <command>` | `sonnet` |
| **Suggest widget** | Rewrite the current line (natural language) → one shell command, in place | <kbd>Ctrl</kbd>+<kbd>X</kbd> | `haiku` |
| **Explain widget** | Explain the command currently at the prompt, above it (command stays intact) | <kbd>Alt</kbd>+<kbd>E</kbd> | `sonnet` |

## Requirements

- `zsh` 5.0+
- [`claude` CLI](https://code.claude.com/docs/en/overview) installed and authenticated (either `claude auth login` or `ANTHROPIC_API_KEY` in the environment)
- No other runtime dependencies

## Installation

### zinit (recommended)

Requires [zinit](https://github.com/zdharma-continuum/zinit). Add to your `~/.zshrc` after zinit is initialized:

```bash
zinit light matheus-poli/zsh-claude-code
```

Restart your shell or `source ~/.zshrc`.

### antidote

Requires [antidote](https://github.com/mattmc3/antidote). Add to your `~/.zsh_plugins.txt`:

```text
matheus-poli/zsh-claude-code
```

Restart your shell or `source ~/.zshrc`.

### oh-my-zsh

If you use [oh-my-zsh](https://ohmyz.sh/), clone into the custom plugins dir:

```bash
git clone https://github.com/matheus-poli/zsh-claude-code \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-claude-code"
```

Add `zsh-claude-code` to your `plugins=(...)` in `~/.zshrc`, then restart your shell or `source ~/.zshrc`.

### Manual

```bash
git clone https://github.com/matheus-poli/zsh-claude-code ~/.zsh-claude-code
echo 'source ~/.zsh-claude-code/zsh-claude-code.plugin.zsh' >> ~/.zshrc
```

## Usage

### `ask`

```bash
ask how do I list files modified in the last 24 hours
ask "what's the difference between \$* and \$@ in zsh?"
```

Prints a terse answer. If the answer is a command, it shows the command first in a fenced block, then at most one short line of context.

### `explain`

```bash
explain 'find . -type f -exec md5sum {} + | sort | uniq -w32 -dD'
```

Prints one overview line + a short bullet per flag/argument.

Wrap the command in single quotes whenever it contains shell metacharacters (`|`, `>`, `<`, `&`, `;`, `$`, backticks). `noglob` only suppresses glob expansion (`*`, `?`, `[...]`); it doesn't stop zsh from parsing pipes or redirects, so an unquoted pipeline would actually run.

### Suggest widget (<kbd>Ctrl</kbd>+<kbd>X</kbd>)

Type a natural-language request, then press <kbd>Ctrl</kbd>+<kbd>X</kbd>:

```text
find all js files larger than 100kb modified in the last week
```

becomes:

```bash
find . -name "*.js" -size +100k -mtime -7
```

Review the command, press <kbd>Enter</kbd> to run (or edit first).

### Explain widget (<kbd>Alt</kbd>+<kbd>E</kbd>)

Type or paste a command at the prompt, then press <kbd>Alt</kbd>+<kbd>E</kbd>. The explanation prints above the prompt; your command stays intact so you can still edit or run it.

## Configuration

Set any of these in `~/.zshrc` **before** the plugin loads (especially keybinds - they're resolved at source time).

| Variable | Default | Description |
|---|---|---|
| `ZSH_CLAUDE_ASK_MODEL` | `sonnet` | Model for `ask` |
| `ZSH_CLAUDE_EXPLAIN_MODEL` | `sonnet` | Model for `explain` + explain widget |
| `ZSH_CLAUDE_SUGGEST_MODEL` | `haiku` | Model for the suggest widget |
| `ZSH_CLAUDE_SUGGEST_KEY` | `^X` | Keybind for the suggest widget |
| `ZSH_CLAUDE_EXPLAIN_KEY` | `^[e` | Keybind for the explain widget (`^[e` = Alt+E) |
| `ZSH_CLAUDE_ASK_SYSTEM_PROMPT` | *(built-in)* | Full override of the `ask` system prompt |
| `ZSH_CLAUDE_EXPLAIN_SYSTEM_PROMPT` | *(built-in)* | Full override of the `explain` system prompt |
| `ZSH_CLAUDE_SUGGEST_SYSTEM_PROMPT` | *(built-in)* | Full override of the suggest system prompt |
| `ZSH_CLAUDE_EXTRA_FLAGS` | *(empty)* | Extra flags appended to every `claude -p` call (advanced) |

### Example: change keybind and use a stronger `ask` model

```bash
# ~/.zshrc - BEFORE the plugins=(...) line
export ZSH_CLAUDE_SUGGEST_KEY='^G'     # Ctrl+G instead of Ctrl+X
export ZSH_CLAUDE_ASK_MODEL='opus'     # stronger model for ask, slower
```

Any alias the `claude` CLI accepts works (`haiku`, `sonnet`, `opus`, `fable`), as does a full model name. Aliases always point at the latest model of that family, so new releases are picked up without a plugin update.

### MCP servers are not loaded

Calls skip the MCP servers configured in your Claude Code (`--strict-mcp-config`). The helpers run with tools disabled, so those servers can't be used anyway, and their tool definitions can add 200k+ input tokens to every call. To load specific servers on purpose, pass them explicitly:

```bash
export ZSH_CLAUDE_EXTRA_FLAGS="--mcp-config $HOME/.config/zsh-claude-code/mcp.json"
```

## Troubleshooting

- **"command not found: claude"** - the plugin no-ops gracefully when `claude` isn't on `$PATH`. Install Claude Code and run `claude auth login`.
- **Not logged in** - every feature notices it and asks `Run claude auth login now? [y/N]`. Answer `y` to log in (Ctrl+C cancels it); your question, or the line you pressed the key on, is then retried automatically. Answer `n`, or use `ask`/`explain` in a pipe or script, and you get the command to run instead, with your line left as it was.
- **Widget doesn't fire** - another plugin may have rebound `^X`. Try setting `ZSH_CLAUDE_SUGGEST_KEY` to something else, or use `bindkey | grep claude` to confirm the binding.
- **Output has stray backticks / code fences** - please open an issue with the input that produced it. The suggest widget already scrubs fences defensively, but prompts evolve.

## Contributing

Contributions welcome - PRs, bug reports, feature ideas. Quick start:

```bash
git clone https://github.com/matheus-poli/zsh-claude-code
cd zsh-claude-code
mise run setup     # pinned tools, commitlint deps, git hooks — one command
mise run check     # lint + unit tests + smoke
```

If anything feels off, `mise run doctor` walks through the environment and tells you exactly what's missing.

**First time using [mise](https://mise.jdx.dev)?** Install it once globally (it pins per-project versions of `node`, `bats`, `lefthook`), then the commands above work from any fresh clone.

Available tasks:

| Task | What it does |
|---|---|
| `mise run setup` | Pinned tools → commitlint deps → git hooks |
| `mise run doctor` | Diagnose tools, hooks, and the `claude` CLI |
| `mise run lint` | `zsh -n` syntax check on plugin + script files |
| `mise run test` | `bats test/` |
| `mise run smoke` | End-to-end `ask` call (needs an authenticated `claude` CLI) |
| `mise run check` | Lint + tests + smoke — run this before sending a PR |

**Commits follow [Conventional Commits](https://www.conventionalcommits.org/)** (`feat:`, `fix:`, `docs:`, `chore:`, …) - enforced by commitlint via a lefthook `commit-msg` hook. This drives automated semver releases.

**Manual test checklist** before sending a PR that touches the plugin code:

- `ask` and `explain` with `?`, `!`, `*`, and quoted strings
- <kbd>Ctrl</kbd>+<kbd>X</kbd> with a clear request and an ambiguous one
- <kbd>Alt</kbd>+<kbd>E</kbd> on a typed command - original command must stay intact
- All four features with `claude` logged out → `[y/N]` offer to run `claude auth login`, retry after `y`, line kept after `n` or Ctrl+C in the login (try it safely with `CLAUDE_CONFIG_DIR=$(mktemp -d)`)
- Custom keybinds set before plugin load

See [CLAUDE.md](./CLAUDE.md) for design notes and the full rationale behind each decision.

## Contributors

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/matheus-poli"><img src="https://avatars.githubusercontent.com/u/25781749?v=4?s=100" width="100px;" alt="Matheus Poli"/><br /><sub><b>Matheus Poli</b></sub></a><br /><a href="https://github.com/matheus-poli/zsh-claude-code/commits?author=matheus-poli" title="Code">💻</a> <a href="https://github.com/matheus-poli/zsh-claude-code/commits?author=matheus-poli" title="Documentation">📖</a> <a href="#maintenance-matheus-poli" title="Maintenance">🚧</a> <a href="#ideas-matheus-poli" title="Ideas, Planning, & Feedback">🤔</a> <a href="#infra-matheus-poli" title="Infrastructure (Hosting, Build-Tools, etc)">🚇</a> <a href="https://github.com/matheus-poli/zsh-claude-code/commits?author=matheus-poli" title="Tests">⚠️</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/YukiNishigaya"><img src="https://avatars.githubusercontent.com/u/235177430?v=4?s=100" width="100px;" alt="Yuki Nishigaya"/><br /><sub><b>Yuki Nishigaya</b></sub></a><br /><a href="https://github.com/matheus-poli/zsh-claude-code/commits?author=YukiNishigaya" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/the-jay-schwartz"><img src="https://avatars.githubusercontent.com/u/26683765?v=4?s=100" width="100px;" alt="Jay Schwartz"/><br /><sub><b>Jay Schwartz</b></sub></a><br /><a href="https://github.com/matheus-poli/zsh-claude-code/commits?author=the-jay-schwartz" title="Documentation">📖</a></td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td align="center" size="13px" colspan="7">
        <img src="https://raw.githubusercontent.com/all-contributors/all-contributors-cli/1b8533af435da9854653492b1327a23a4dbd0a10/assets/logo-small.svg">
          <a href="https://all-contributors.js.org/docs/en/bot/usage">Add your contributions</a>
        </img>
      </td>
    </tr>
  </tfoot>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://allcontributors.org) specification. Contributions of any kind welcome!

To add yourself after a merged PR, comment on the PR:

```
@all-contributors please add @your-username for code, doc
```

## Other shells

| Shell | Project |
|---|---|
| zsh | [matheus-poli/zsh-claude-code](https://github.com/matheus-poli/zsh-claude-code) (this project) |
| fish | [the-jay-schwartz/claude-code.fish](https://github.com/the-jay-schwartz/claude-code.fish) |

## License

[MIT](./LICENSE) © Matheus Poli
