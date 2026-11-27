# tmux_config

My personal [tmux](https://github.com/tmux/tmux) configuration.

## Contents

| File        | Description              |
|-------------|--------------------------|
| `tmux.conf` | The tmux configuration file. |

### Current settings

- `status-left-length 40`: lets the left side of the status bar (session name and similar) use up to 40 characters before it is cut off. The tmux default is 10.

## Installation

Clone the repository and link the config to where tmux looks for it:

```sh
git clone <repo-url> ~/Projects/tmux_config
ln -s ~/Projects/tmux_config/tmux.conf ~/.tmux.conf
```

On tmux 3.1 or later you can use `~/.config/tmux/tmux.conf` instead of `~/.tmux.conf`.

If you already have a `~/.tmux.conf`, back it up first.

## Applying changes

Reload the config in a running tmux server without restarting:

```sh
tmux source-file ~/.tmux.conf
```

Or from inside tmux: press the prefix (`Ctrl-b` by default), type `:`, then enter `source-file ~/.tmux.conf`.
