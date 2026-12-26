# tmux & Herdr

Terminal multiplexers keep sessions alive after you disconnect and split one terminal into windows and panes.

!!! info "No longer used"
    I went from **tmux** to **Herdr**, and in December 2026 from Herdr to [Rex](rex.md). Herdr is still installed as a fallback, and tmux is gone from all my machines. This page is kept for posterity and describes both as I last used them.

## Herdr

Link: [herdr.dev](https://herdr.dev)

Herdr describes itself as an "agent multiplexer that lives in your terminal": a workspace manager for running coding agents like Claude Code in parallel panes. It has named sessions (`herdr --session <name>`, `herdr session attach <name>`) and can attach to a session on another machine over SSH with `herdr --remote <ssh-target>`.

```bash
brew install herdr
```

Herdr passes the kitty graphics protocol through, so inline images (`kitten icat`, image previews in Neovim) work inside its panes. It sets `TERM_PROGRAM=herdr`, though, so tools that decide from the environment whether the terminal can show images may need forcing. In snacks.nvim that's `image.force = true`.

My config tones the UI down, uses the terminal's colours (so it inherits the terminal's Catppuccin palette), and binds keys for three plugins:

```toml title="~/.config/herdr/config.toml"
onboarding = false

[ui]
status_indicators = "symbols"
show_agent_labels_on_pane_borders = false

[theme]
name = "terminal"
auto_switch = false

[keys]
close_pane = ""          # unbind the default, closing goes through the confirm plugin

[[keys.command]]
key = "prefix+x"
type = "plugin_action"
command = "kiyam.close-pane.confirm"
description = "close pane (confirm)"

# vim-herdr-navigation: Ctrl+h/j/k/l across herdr panes and nvim splits
[[keys.command]]
key = "ctrl+h"
type = "plugin_action"
command = "vim-herdr-navigation.left"
# ... and the same for ctrl+j / ctrl+k / ctrl+l

# herdr-hunk-diff: review agent diffs and send inline comments back
[[keys.command]]
key = "prefix+shift+h"
type = "plugin_action"
command = "jhochenbaum.hunkdiff.review"
# prefix+shift+s send-review, prefix+shift+c review:commit, prefix+shift+a review:staged
```

The whole file, plugins included, is still in my [chezmoi](terminal-setup.md#chezmoi) dotfiles, apart from the script that installed the third-party plugins.

### Plugins

| Plugin | What it does | Keys |
|---|---|---|
| [herdr-hunk-diff](https://github.com/jhochenbaum/herdr-hunk-diff) | Opens a [Hunk](hunk.md) review of the focused agent's worktree in a pane next to it. Notes you leave in Hunk are sent straight back to that agent as a prompt. | `prefix` `H` review, `S` send notes, `C` last commit, `A` staged |
| [vim-herdr-navigation](https://github.com/paulbkim-dev/vim-herdr-navigation) | `Ctrl+h/j/k/l` moves between Neovim splits and Herdr panes as if they were one grid. | `Ctrl+h/j/k/l` |
| `kiyam.close-pane` (my own) | `prefix x` opens a small popup showing the pane's title, agent, folder and workspace, and only closes it on `y`. No more killing a running agent by accident. | `prefix x` |

#### Installing them

herdr-hunk-diff is written in TypeScript, so it needs **Node 22.12+** and npm on each machine. It also needs [Hunk](hunk.md) if you point it at the system copy (see the tip below):

```bash
herdr plugin install jhochenbaum/herdr-hunk-diff
herdr plugin install paulbkim-dev/vim-herdr-navigation
herdr plugin list                    # check they're installed and enabled
herdr server reload-config           # after editing key bindings in config.toml
```

Then add the `[[keys.command]]` bindings from the config above. herdr-hunk-diff can also write its default bindings itself with `herdr plugin action invoke setup-keys --plugin jhochenbaum.hunkdiff`. It never overwrites a key that's already bound.

**vim-herdr-navigation needs a Neovim half too.** Herdr handles `Ctrl+h/j/k/l` between panes, but inside Neovim the same keys must move between splits first and only hand over to Herdr at the edge. Copy the plugin's `editor/nvim.lua` to `~/.config/nvim/after/plugin/herdr-navigation.lua`. Files in `after/plugin/` load last, so they override other `Ctrl+h/j/k/l` mappings such as vim-tmux-navigator. Outside Herdr it falls back to tmux or plain window moves.

**Remote panes need `PATH` from `.zshenv`.** `herdr --remote` starts the server in a non-interactive shell, which only reads `~/.zshenv`, not `.zshrc`. Plugins that call `node`, `hunk` or `jq` fail there unless their paths are set in `.zshenv`:

```zsh title="~/.zshenv (excerpt)"
typeset -U path
path=($HOME/.local/bin $HOME/.hunk/bin $HOME/.nvm/versions/node/*/bin(Nn[-1]) $path)
```

`(Nn[-1])` is a zsh glob qualifier: it picks the newest nvm-installed Node version, and expands to nothing if there isn't one.

#### Pinning

Third-party plugins run code on every machine, so I read each one first and **pin it to the commit I reviewed**. A chezmoi `run_onchange` script installed them, and reran whenever a pinned ref changed:

```bash title="run_onchange_after_herdr-install-plugins.sh"
#!/bin/sh
# Install audited herdr plugins pinned to reviewed commits; reruns when a ref changes.
PATH="$HOME/.local/bin:/opt/homebrew/bin:$PATH"
command -v herdr >/dev/null || exit 0
herdr plugin install -y --ref <reviewed-sha> jhochenbaum/herdr-hunk-diff
herdr plugin install -y --ref <reviewed-sha> paulbkim-dev/vim-herdr-navigation
```

My own plugin is just a folder in `~/.config/herdr/close-pane/` with a manifest (`herdr-plugin.toml`) and a shell script, registered with `herdr plugin link ~/.config/herdr/close-pane`:

```toml title="~/.config/herdr/close-pane/herdr-plugin.toml"
id = "kiyam.close-pane"
name = "Close pane"
version = "0.1.0"
min_herdr_version = "0.9.5"
platforms = ["linux", "macos"]

[[actions]]
id = "confirm"
title = "Close pane (confirm)"
command = ["sh", "-c", "exec \"$HERDR_BIN_PATH\" plugin pane open --plugin kiyam.close-pane --entrypoint confirm >/dev/null"]

[[panes]]
id = "confirm"
title = "Close pane"
placement = "popup"
width = 64
height = 12
command = ["sh", "confirm.sh"]
```

`confirm.sh` reads the focused pane from `$HERDR_PLUGIN_CONTEXT_JSON`, prints the details, waits for one key and runs `herdr pane close <id>` on `y`. It needs `jq`. To build your own local plugin like this, make the folder with a manifest and script, then:

```bash
herdr plugin link ~/.config/herdr/close-pane    # register a local plugin folder
herdr server reload-config
```

`herdr plugin list` shows what's installed and where each one came from.

!!! tip
    herdr-hunk-diff bundles its own copy of Hunk. I point it at the system one with `bin = "~/.hunk/bin/hunk"` in `~/.config/herdr/plugins/config/jhochenbaum.hunkdiff/config.toml`, so there's only one Hunk version to keep updated.

### Remote machines

The laptop runs the Herdr client, and any servers I work on are saved as **SSH machines**. They all appear in one sidebar: local workspaces plus each server's workspaces. The agent list covers every machine, so I can see at a glance which Claude Code session, wherever it's running, is waiting for an answer.

Each server runs its own Herdr server (the `default` session), so agents keep running there when the laptop sleeps or the connection drops. Herdr reconnects by itself, and a dropped connection to one machine doesn't affect the others.

#### SSH first

Herdr uses plain OpenSSH underneath, so everything starts with a normal `~/.ssh/config` entry for each machine:

```text title="~/.ssh/config"
Host <computer_name>
    HostName <ip_or_hostname>
    ForwardAgent yes
    AddKeysToAgent yes
```

- `ForwardAgent yes` lets `git push` over SSH and commit signing inside remote panes use the keys on the laptop. Herdr doesn't turn on forwarding by itself. Only enable it for hosts you trust.
- Herdr's background connections can't answer prompts. If the key has a passphrase, load it with `ssh-add` first, which `AddKeysToAgent` handles after the first use.

Check plain `ssh <computer_name>` works before involving Herdr. For how my machines reach each other from anywhere, see [Homelab](../homelab/index.md).

#### Adding and using machines

```bash
herdr machine add <computer_name>        # installs/starts Herdr on the server if needed (asks first)
herdr machine list                       # saved profiles and their IDs
herdr machine status                     # non-interactive health check: "reachable" or not
herdr machine reconnect <computer_name>  # redo SSH auth in this terminal if a machine shows "! auth"
```

- **Switching:** click a machine or workspace in the sidebar, or press `prefix` + `w` and then use the arrow keys to move through workspaces across all machines, with `Enter` to jump.
- **Scripting:** `herdr --machine <computer_name> agent list` runs API commands against a saved machine without opening the UI.
- **One-off attach** without saving a profile: `herdr --remote <computer_name>`.

!!! tip "Claude Code integration"
    Install Herdr's Claude integration **on each machine where Claude Code runs**, not just on the Mac. It adds a small `SessionStart` hook script to `~/.claude/hooks/` that tells Herdr which Claude session is running in which pane, so panes map to the right conversation. My chezmoi-managed `settings.json` only adds the hook entry on machines that have that script and don't have Rex (see [Claude Code setup](../claude/claude-code-setup.md#rex-integration)):

    ```bash
    herdr integration install claude
    herdr integration status        # check it's installed and up to date
    ```

### Updating

```bash
herdr update --handoff
```

`--handoff` hands the open panes over to the new server, so running agents and shells keep going through the upgrade. Afterwards, run `herdr` to reattach, and re-run `herdr integration install claude` if it says the integrations are out of date. Do this on each remote machine too, since they don't update with the Mac.

## tmux

!!! info "No longer used"
    This is my old tmux setup, kept for posterity. I moved to [Herdr](#herdr), and then to [Rex](rex.md).

!!! warning "Older computing clusters"
    TPM and many of its plugins need a fairly recent tmux. On some older computing clusters, the system tmux is far too old, and installing a new enough version yourself (without root, with old compilers and libraries) can be a real challenge.

Config lives at `~/.config/tmux/tmux.conf`. Like most of my config, it lives under `~/.config` rather than as `~/.tmux.conf`, and note there's no dot in front of `tmux.conf`.

### Plugins

Plugins are managed by [TPM](https://github.com/tmux-plugins/tpm). Install it once, then press `prefix` + `I` inside tmux to fetch everything listed in the config:

```bash
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm
```

| Plugin | What it does |
|---|---|
| [tmux-sensible](https://github.com/tmux-plugins/tmux-sensible) | Sensible defaults everyone agrees on. |
| [tmux-cpu](https://github.com/tmux-plugins/tmux-cpu) | CPU / RAM usage for the status bar. |
| [tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect) | Save and restore sessions, windows and panes across reboots. |
| [tmux-continuum](https://github.com/tmux-plugins/tmux-continuum) | Saves automatically, and with `@continuum-restore 'on'` restores when tmux starts. |
| [tmux-better-mouse-mode](https://github.com/nhdaly/tmux-better-mouse-mode) | Mouse scrolling that behaves. |
| [tmux-menus](https://github.com/jaclu/tmux-menus) | Popup menus for tmux actions, handy when you forget a keybinding. |
| [tmux-fzf](https://github.com/sainnhe/tmux-fzf) | Fuzzy-find sessions, windows, panes and commands. |
| [tmux-fzf-url](https://github.com/wfxr/tmux-fzf-url) | Fuzzy-pick any URL visible in the pane and open it. |

The theme is [catppuccin/tmux](https://github.com/catppuccin/tmux). Unlike the others it's cloned manually and loaded with a `run` line:

```bash
git clone https://github.com/catppuccin/tmux.git ~/.config/tmux/plugins/catppuccin/tmux
```

### Settings worth copying

```bash
set -g base-index 1              # start indexing windows at 1 instead of 0
set -g history-limit 1000000     # increase history size (from 2,000)
set -g renumber-windows on       # renumber all windows when any window is closed
set -g update-environment -r     # pick up the newest environment variables
set-option -g mouse on
set-option -g default-shell $SHELL
set -g set-clipboard on
```

### Linux-only bits

My tmux config is a [chezmoi](terminal-setup.md#chezmoi) template, and a few lines only apply on Linux servers:

```bash
{{ if ne .chezmoi.os "darwin" }}
set-option -g prefix C-g
{{ end }}

{{ if ne .chezmoi.os "darwin" }}
set -as terminal-features ',ghostty*:clipboard'
set -as terminal-overrides ',ghostty*:Ms=\E]52;%p1%s;%p2%s\007'
{{ end }}

{{ if ne .chezmoi.os "darwin" }}
set -g default-terminal "tmux-256color"
set -ag terminal-overrides ",ghostty*:RGB"
{{ end }}
```

- **Prefix `Ctrl+G` on servers.** It stays `Ctrl+B` on the Mac. When a server's tmux is running inside the Mac's tmux, each one has its own prefix, so there's no pressing `Ctrl+B` twice.
- **OSC 52 clipboard.** Tells tmux that Ghostty supports OSC 52, so copying in tmux on a server lands in the Mac's clipboard. This is the same mechanism as the [Neovim clipboard](neovim.md#clipboard-over-ssh-osc-52).
- **True colour.** `tmux-256color` plus the `RGB` override, so the Catppuccin colours render properly instead of being approximated.

??? note "Full tmux.conf (chezmoi template)"

    ```bash
    # List of plugins
    set -g @plugin 'tmux-plugins/tpm'
    set -g @plugin 'tmux-plugins/tmux-sensible'
    set -g @plugin 'tmux-plugins/tmux-cpu'
    set -g @plugin 'tmux-plugins/tmux-resurrect'
    set -g @plugin 'tmux-plugins/tmux-continuum'
    set -g @plugin 'nhdaly/tmux-better-mouse-mode'
    set -g @plugin 'jaclu/tmux-menus'
    set -g @plugin 'sainnhe/tmux-fzf'
    set -g @plugin 'wfxr/tmux-fzf-url'

    set -g update-environment -r     # Update the tmux environment to use the newest environmental variables
    set -g base-index 1              # start indexing windows at 1 instead of 0
    set -g history-limit 1000000     # increase history size (from 2,000)
    set -g renumber-windows on       # renumber all windows when any window is closed

    # some general status bar options
    # set-option -g status-position top
    # set-option -g status-style bg=default

    # Catpuccin options
    set -g @catppuccin_flavor "macchiato" # latte, frappe, macchiato, mocha

    set -g @catppuccin_window_status_style "rounded"
    set -g @catppuccin_window_number_position "right"

    set -g @catppuccin_window_number "#I"
    set -g @catppuccin_window_text "#W"
    set -g @catppuccin_window_number_color "#{@thm_lavender}"

    set -g @catppuccin_window_current_number "#I"
    set -g @catppuccin_window_current_text "#W"
    #set -g @catppuccin_window_current_background "#{@thm_lavendar}"

    set -g @catppuccin_status_left_separator  " "
    set -g @catppuccin_status_right_separator ""
    set -g @catppuccin_status_fill "icon"
    set -g @catppuccin_status_connect_separator "no"

    # Load catppuccin
    set -g status-right-length 80
    set -g status-left ""
    set -g status-right "#{E:@catppuccin_status_application}"
    set -ag status-right "#{E:@catppuccin_status_directory}"
    set -ag status-right "#{E:@catppuccin_status_user}"
    set -ag status-right "#{E:@catppuccin_status_host}"

    # Load Catppuccin
    run ~/.config/tmux/plugins/catppuccin/tmux/catppuccin.tmux

    # Enable automatic restore
    set -g @continuum-restore 'on'

    # Mouse options
    set-option -g mouse on

    # Use configured shell as default shell in tmux
    set-option -g default-shell $SHELL

    # Change the prefix key if not on a mac
    {{ if ne .chezmoi.os "darwin" }}
    set-option -g prefix C-g
    {{ end }}

    set -g set-clipboard on
    # Set some options for OSC 52 clipboard
    {{ if ne .chezmoi.os "darwin" }}
    set -as terminal-features ',ghostty*:clipboard'
    set -as terminal-overrides ',ghostty*:Ms=\E]52;%p1%s;%p2%s\007'
    {{ end }}

    # Then set some tmux terminal colours for macos ghostty
    {{ if ne .chezmoi.os "darwin" }}
    set -g default-terminal "tmux-256color"
    set -ag terminal-overrides ",ghostty*:RGB"
    {{ end }}

    # Initialize TMUX plugin manager (keep this line at the very bottom of tmux.conf)
    run '$XDG_CONFIG_HOME/tmux/plugins/tpm/tpm'
    ```
