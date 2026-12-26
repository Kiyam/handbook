# Rex

[Rex](https://www.superlogical.com/rex) is a terminal and a multiplexer in one. Sessions live in a small server on each machine, and the app on the Mac connects to all of them. Closing the laptop or losing the connection doesn't stop anything running on a server.

It replaced both [Ghostty](terminal-setup.md#fallback-ghostty) and [Herdr](tmux-herdr.md#herdr) for me in December 2026, on two Macs and two servers. Herdr and Ghostty stay installed as fallbacks until Rex has proven itself.

| Rex term | Roughly |
|---|---|
| Session | A workspace. I keep one per area of work. |
| Window | A tab |
| Block | A pane |

## Install

=== "macOS"

    ```bash
    brew install --cask rex-app     # needs macOS 15 or later
    ```

=== "Linux server"

    ```bash
    # user-level install, no sudo: goes to ~/.local/bin
    curl -fsSL https://pkgs.superlogical.com/rex/install.sh | sh -s -- --user
    sudo loginctl enable-linger $USER    # keep the server running while logged out
    ```

Then, once per account on each machine:

```bash
rex terminfo setup               # installs the xterm-rex terminfo entry and an ssh guard
rex skill setup --agent claude   # teaches Claude Code to drive Rex
```

My [chezmoi](terminal-setup.md#chezmoi) dotfiles run the terminfo step by themselves. Panes that were already open keep their old `TERM` until reopened.

!!! warning "macOS permissions go on the server app"
    Shells in Rex are children of a helper called **Rex Server.app**, not of Rex.app. Full Disk Access and Screen Recording have to be granted to the helper, in *System Settings → Privacy & Security*:

    ```text
    ~/Library/Application Support/com.superlogical.rex/RexServer/Versions/Current/Rex Server.app
    ```

    To test Full Disk Access, run `ls ~/Library/Safari` in a Rex pane. "Operation not permitted" means it's missing. Check again after a Rex update, since each version gets its own folder.

## Config

Key bindings live in `~/.config/rex/init.lua`, which is Lua and managed by chezmoi. Theme, font and the app's own list of remote hosts are set in the app instead.

```bash
rex config check     # load the file and report problems
rex config reload    # apply changes
rex keymap           # what every key does
```

I carried my Herdr keys over, with `Ctrl+B` as the prefix:

| Keys | Action |
|---|---|
| `prefix` `v` / `-` | Split right / down |
| `prefix` `h`/`j`/`k`/`l` | Focus the pane left / down / up / right |
| `prefix` `z` | Zoom the pane |
| `prefix` `r` | Resize mode: `h`/`j`/`k`/`l`, then `Esc` |
| `prefix` `x` | Close the pane, after a confirmation |
| `prefix` `c`, `n` / `p`, `1`–`9` | New tab, next / previous tab, go to tab |
| `prefix` `w`, `N` | Switch session, new session |
| `prefix` `a` | Activity picker |
| `prefix` `b` | Toggle the sidebar |
| `prefix` `?` | Show all keys |

A binding is one line:

```lua title="~/.config/rex/init.lua (excerpt)"
rex.bind("ctrl+b>v", "pane.split", { direction = "right" })
rex.bind("ctrl+b>a", "pane.view_activity")
```

The **activity picker** is the one I use most. It lists panes by what they're doing, across every machine, so a Claude session waiting for an answer is easy to find.

### Confirm before closing a pane

A custom action asks first, so I don't kill a running agent by accident:

```lua title="~/.config/rex/init.lua (excerpt)"
rex.action{
  name = "close_pane_confirm",
  title = "Close Pane (confirm)",
  run = function(ctx)
    if rex.ui.pick{ title = "Close this pane?", items = { "No", "Yes" } } == "Yes" then
      rex.client.queue("pane.close")
    end
  end,
}
rex.bind("ctrl+b>x", "close_pane_confirm")
```

### One set of keys for panes and Neovim splits

`Ctrl+h/j/k/l` moves between Rex panes and [Neovim](neovim.md) splits as if they were one grid. It takes two halves.

Rex moves between panes, unless Neovim is in front. In that case returning `false` passes the key through:

```lua title="~/.config/rex/init.lua (excerpt)"
local term = "com.superlogical.terminal"
local vims = { nvim = true, vim = true }
for key, dir in pairs{ h = "left", j = "down", k = "up", l = "right" } do
  rex.bind("ctrl+" .. key, function(ctx)
    local p = rex.block.call(term, "process", { block_id = ctx.block_id })
    local fg = p and p.foreground or {}
    if vims[fg.argv0] or vims[fg.name] then return false end
    rex.client.queue("pane.focus", { direction = dir })
    return true
  end)
end
```

Neovim moves between its own splits, and hands over to Rex at the edge:

```lua title="~/.config/nvim/after/plugin/ (excerpt)"
local function nav(wincmd, dir)
  local prev = vim.api.nvim_get_current_win()
  vim.cmd("wincmd " .. wincmd)
  if vim.api.nvim_get_current_win() ~= prev then
    return -- moved within Neovim
  end
  if vim.env.REX_BLOCK and vim.env.REX_BLOCK ~= "" then
    vim.fn.system({ "rex", "focus", dir, "-s", vim.env.REX_BLOCK })
  end
end

for key, dir in pairs({ h = "left", j = "down", k = "up", l = "right" }) do
  vim.keymap.set("n", "<C-" .. key .. ">", function() nav(key, dir) end, { silent = true })
end
```

Files in `after/plugin/` load last, so this overrides other `Ctrl+h/j/k/l` mappings.

### Hunk in a split

Three more actions open [Hunk](hunk.md) beside the current pane, in that pane's folder:

| Keys | Opens |
|---|---|
| `prefix` `H` | `hunk diff`: working tree changes |
| `prefix` `A` | `hunk diff --staged` |
| `prefix` `C` | `hunk show`: the last commit |

## Remote machines

Each server runs its own Rex server. From the CLI, a host is a label with one or more addresses, tried in order:

```bash
rex hosts add <computer_name> https://<computer_name>-rex.<tailnet>.ts.net ssh://<computer_name>
rex hosts check                      # which hosts are reachable
rex -S <computer_name> ls            # run any command on that host
rex cp notes.md <computer_name>:docs/
```

`ssh://` works with nothing more than a normal `~/.ssh/config` entry. The first address uses Tailscale and is faster: about 0.25 s per command instead of 1 s.

!!! note "The app has its own host list"
    `rex hosts` only affects the CLI. Add the same addresses in the app under *Settings → Remote Hosts*. If you change one, change the other. `rex -S <computer_name> client ls` shows how the app is connected.

### Built-in Tailscale

A Rex server can join the [tailnet](../homelab/index.md#tailscale) as a device of its own, separate from the machine's normal Tailscale. By default only the Tailscale user who owns that device can connect. I turn it on with a systemd drop-in, which chezmoi deploys to the servers only:

```ini title="~/.config/systemd/user/rex.service.d/tailscale.conf"
[Service]
ExecStart=
ExecStart=%h/.local/bin/rex server run --log-format text --tailscale --tailscale-hostname <computer_name>-rex
```

The first run needs a sign-in. The empty `ExecStart=` clears the original command, which systemd requires before setting a new one.

Why not use the Tailscale already on the server? My servers are registered with a [tag](https://tailscale.com/kb/1068/tags), and a tagged device has no owner. The owner-only rule then can't work, and the alternative would let in everyone else on the tailnet. The built-in device belongs to me, so owner-only does what it should.

### SSH keys on servers

On both Ubuntu servers `ssh-add` hung forever. `gpg-agent` owned the SSH agent socket, and its passphrase prompt opened on some other terminal. The fix is to turn off only gpg-agent's SSH support and run a plain `ssh-agent` on the same socket path, so open panes keep working:

```ini title="~/.config/systemd/user/ssh-agent.service"
[Unit]
Description=OpenSSH agent (replaces gpg-agent's SSH support)
After=gcr-ssh-agent.socket gpg-agent.socket
Before=rex.service

[Service]
ExecStartPre=/usr/bin/mkdir -p -m 700 %t/gnupg
ExecStartPre=/usr/bin/rm -f %t/gnupg/S.gpg-agent.ssh
ExecStart=/usr/bin/ssh-agent -D -a %t/gnupg/S.gpg-agent.ssh
ExecStartPost=/usr/bin/systemctl --user set-environment SSH_AUTH_SOCK=%t/gnupg/S.gpg-agent.ssh
Restart=on-failure

[Install]
WantedBy=default.target
```

```bash
systemctl --user mask --now gpg-agent-ssh.socket
systemctl --user stop gpg-agent.service      # it keeps holding the socket after the mask
systemctl --user daemon-reload
systemctl --user enable --now ssh-agent.service
ssh-add                                      # once per reboot
```

## Claude Code

`rex skill setup --agent claude` installs a skill and a `SessionStart` hook. The hook tells Claude which pane it's in, and the skill teaches it the `rex` CLI, so it can open a split, run a server in another tab or read a pane's output. The hook entry in my managed settings is described in [Claude Code setup](../claude/claude-code-setup.md#rex-integration).

Rex also records which Claude conversation runs in each pane, and has a built-in rule to bring it back with `claude --resume` after the server restarts. I've checked that the records are there, but haven't yet tested it across a real restart. The manual fallback is `claude --resume`.
