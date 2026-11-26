# Plugins

The two [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugins that change day-to-day behaviour the most are **caveman** and **ponytail**. They complement each other:

- **Caveman** shrinks what the agent *says*.
- **Ponytail** shrinks what the agent *builds*.

Caveman doesn't touch code, and ponytail doesn't touch prose, so they don't overlap. Together you get terse explanations of minimal code.

## Caveman

Repo: [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)

Makes Claude drop filler, pleasantries and hedging and reply in short fragments ("Bug in auth middleware. Token expiry check use `<` not `<=`. Fix:"). Code blocks, commands, error messages and commit messages stay exact and are written normally. The README reports about 65% fewer output tokens on average across its benchmarks. Thinking tokens aren't affected, so the main win is replies that are faster to read.

### Install

Run each command as a separate prompt inside Claude Code:

```text
/plugin marketplace add JuliusBrussee/caveman
```

```text
/plugin install caveman@caveman
```

Or from a shell:

```bash
claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman
```

On Claude Code it turns itself on at the start of every session through a hook, so you don't need to type `/caveman`.

### Usage

| Command | What it does |
|---|---|
| `/caveman [lite\|full\|ultra\|wenyan]` | Set the compression level (default `full`). The level lasts until the session ends. |
| `normal mode` / `stop caveman` | Turn it off for the session. |
| `/caveman-commit` | Conventional Commit message with a subject of 50 characters or fewer. |
| `/caveman-review` | Code review as one line per issue: `L42: 🔴 bug: user null. Add guard.` |
| `/caveman-compress <file>` | Rewrite a memory file (e.g. `CLAUDE.md`) in caveman style to save input tokens every session. Keeps a `.original.md` backup. |
| `/caveman-stats` | Real token usage and savings for the session. |
| `/caveman-help` | Quick reference. |

It also ships `cavecrew-*` subagents (investigator / builder / reviewer) whose output comes back compressed, so the main context lasts longer.

!!! tip
    Caveman switches itself back to normal prose for security warnings, confirmations of irreversible actions, and step-by-step instructions where fragments could be misread. If something needs a careful explanation, ask it to clarify and it will.

## Ponytail

Repo: [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

Puts a "lazy senior developer" inside the agent: someone who replaces fifty lines with one. Ask for a date picker and instead of installing a library and writing a wrapper component, you get:

```html
<!-- ponytail: browser has one -->
<input type="date">
```

### The ladder

Once the agent has read and understood the code involved, it stops at the first rung that works:

```text
1. Does this need to exist?   → no: skip it (YAGNI)
2. Already in this codebase?  → reuse it, don't rewrite
3. Stdlib does it?            → use it
4. Native platform feature?   → use it
5. Installed dependency?      → use it
6. One line?                  → one line
7. Only then: the minimum that works
```

It never cuts input validation, error handling that prevents data loss, security, or accessibility. Deliberate shortcuts get a `ponytail:` comment that names their limit and how to upgrade later. That way they can be tracked instead of forgotten.

### Install

Two separate prompts inside Claude Code:

```text
/plugin marketplace add DietrichGebert/ponytail
```

```text
/plugin install ponytail@ponytail
```

It needs `node` on the PATH of non-interactive shells for its hooks. Without it, the skills still work, but the always-on activation stays off.

### Usage

| Command | What it does |
|---|---|
| `/ponytail [lite\|full\|ultra\|off]` | Set the intensity, or turn it off. With no argument it reports the current level. |
| `/ponytail-review` | Review the current diff for over-engineering and return a list of things to delete. |
| `/ponytail-audit` | The same check across the whole repo. |
| `/ponytail-debt` | Collect every `ponytail:` shortcut into a ledger. |
| `/ponytail-gain` | Benchmark scoreboard. |
| `/ponytail-help` | Quick reference. |

??? note "Changing the default level"
    Set `PONYTAIL_DEFAULT_MODE` (`lite`/`full`/`ultra`/`off`), or add a `defaultMode` field to `~/.config/ponytail/config.json`. The default is `full`. By default the rules are also injected into subagents. To limit which agent types get them, set `PONYTAIL_SUBAGENT_MATCHER` to a regex.

## Other plugins

From the official `claude-plugins-official` marketplace, which is available by default. These are on everywhere:

| Plugin | Why |
|---|---|
| `claude-md-management` | Audit and update `CLAUDE.md` files. |
| `pyright-lsp` | Gives Claude Pyright's language server for Python: go-to-definition, references and type errors, instead of grepping. |
| `session-report` | An HTML report of a session's token use, cache hits, subagents and skills, built from the transcripts in `~/.claude/projects`. |
| `swift-lsp` | The same for Swift, through SourceKit-LSP. Only switched on on macOS, where Xcode's toolchain provides it. |

Install them from inside Claude Code with `/plugin`, or from a shell:

```bash
claude plugin install claude-md-management@claude-plugins-official
claude plugin install pyright-lsp@claude-plugins-official      # also needs pyright: uv tool install pyright
claude plugin install session-report@claude-plugins-official
claude plugin install swift-lsp@claude-plugins-official        # macOS, uses Xcode's sourcekit-lsp
```

And these are installed but **off by default**, switched on per project when a project needs them:

| Plugin | Why it's off |
|---|---|
| `superpowers` | Process skills (brainstorming, plans, TDD, systematic debugging). Useful for big feature work, but it steers every session through its workflow, so it's too much as a default. |
| `code-review`, `frontend-design`, `skill-creator`, `github` | Only needed now and then. |

To turn one on for a single project, add it to that project's `.claude/settings.local.json`, which overrides the global setting:

```json title="<project>/.claude/settings.local.json"
{
  "enabledPlugins": {
    "superpowers@claude-plugins-official": true
  }
}
```

The global on/off list lives in `settings.json`, which chezmoi manages. A small script installs the enabled plugins on each machine; see [One config, three machines](claude-code-setup.md#one-config-three-machines).

## My own mod: agents-pane

A mod is a plugin that changes Claude Code's own interface. `agents-pane` adds a side pane listing what subagents and background shells are doing right now: each one's state (running, background, done, failed), how long it's been going, and its latest tool call on one line. Each section shows the 6 newest entries and scrolls with buttons.

It lives in my dotfiles at `~/.claude/mods/agents-pane` and isn't in a marketplace. Claude Code loads it from that folder through an environment variable in `settings.json`:

```json title="~/.claude/settings.json (excerpt)"
{
  "env": {
    "CLAUDE_CODE_PLUGIN_DIRS": "~/.claude/mods/agents-pane"
  }
}
```

The pane doesn't open at session start. `/agents-pane` toggles it, so it's only there when lots of agents are running.

