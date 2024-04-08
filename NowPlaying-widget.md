## About

![image](https://github.com/janoamaral/tokyo-night-tmux/assets/10008708/dddf63f1-ef1a-4b4e-97dc-a3e633c6dd58)

A Now playing widget with support for multiple players through playerctl or nowplaying-cli.

Features:

- Media title
- Progress bar
- Media duration and current position

## Requirements

- On Linux systems [playerctl](https://github.com/altdesktop/playerctl)
- On macOS [nowplaying-cli](https://github.com/kirtan-shah/nowplaying-cli)

## Configuration

This widget is enabled by default. To change the visibility add this to your `.tmux.conf` file

```tmux
set -g @tokyo-night-tmux_show_music 0  # use 0 to disable
set -g @tokyo-night-tmux_show_music 1  # or use 1 to enable
```