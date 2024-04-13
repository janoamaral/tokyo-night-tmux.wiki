## About

![image](https://github.com/janoamaral/tokyo-night-tmux/assets/10008708/e7ee0213-5d37-4785-a466-7b539dc2a812)


A clean, dark Tmux theme that celebrates the lights of Downtown [Tokyo at night.](https://www.google.com/search?q=tokyo+night&newwindow=1&sxsrf=ACYBGNRiOGCstG_Xohb8CgG5UGwBRpMIQg:1571032079139&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiayIfIhpvlAhUGmuAKHbfRDaIQ_AUIEigB&biw=1280&bih=666&dpr=2) The perfect companion for [tokyonight-vim](https://github.com/ghifarit53/tokyonight-vim) Adapted from the original, [Visual Studio Code theme](https://github.com/enkia/tokyo-night-vscode-theme).

## Branches

- Master: stable production branch.
- Next: staging branch, has all release candidate features.
- Experimental: branch that I use daily. It can be unstable and can be changed anytime.
- Legacy: old unmaintained tokyo-night-tmux version.

## Dependencies

- A patched font with **Nerd Font**. Ensure your terminal is set to use one before installing this theme. Any patched font will do. See
[`nerdfonts.com`](https://www.nerdfonts.com/) for more informations.
- For some styles, support for **Unicode 13** (see issue [#36](https://github.com/janoamaral/tokyo-night-tmux/issues/36))
- [Git](https://git-scm.com)
- [GitHub-cli](https://cli.github.com) / [Gitlab-cli](https://gitlab.com/gitlab-org/cli) (see [Web based Git widget](https://github.com/janoamaral/tokyo-night-tmux/wiki/Web-based-Git-widget))
- [GNU bc](https://www.gnu.org/software/bc/) for precise mathematical calculation (see [netspeed-widget](https://github.com/janoamaral/tokyo-night-tmux/wiki/Netspeed-widget))
- playerctl / nowplaying-cli (see [NowPlaying-widget](https://github.com/janoamaral/tokyo-night-tmux/wiki/NowPlaying-widget)

## Installation

You can install using any method below:

### With TPM

Add this line to your `tmux.conf`:

```tmux
set -g @plugin "janoamaral/tokyo-night-tmux"
```
Install as any [other plugin](https://github.com/tmux-plugins/tpm?tab=readme-ov-file#installing-plugins)

### Manually

Clone this repo

```bash
git clone https://github.com/janoamaral/tokyo-night-tmux.git /home/your_user/somewhere/tokyo-night-tmux
```

Add this line to your `tmux.conf`:

```tmux
run-shell "/home/your_user/somewhere/tokyo-night-tmux/tokyo-night.tmux
```

Reload tmux and you're done

## Configuration

Every widget has his own configuration section. Please go to the corresponding page.

To change the global theme add this line to your `tmux.conf`:

```tmux
set -g @tokyo-night-tmux_theme "night" # default night theme
set -g @tokyo-night-tmux_theme "storm" # Storm theme
set -g @tokyo-night-tmux_theme "day"   # Day theme
```

## Demo

https://github.com/janoamaral/tokyo-night-tmux/assets/10008708/59ecd814-bc2b-47f2-82b1-ffdbfbc54fbf