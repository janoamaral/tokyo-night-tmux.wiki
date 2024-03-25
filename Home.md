## About

A clean, dark Tmux theme that celebrates the lights of Downtown [Tokyo at night.](https://www.google.com/search?q=tokyo+night&newwindow=1&sxsrf=ACYBGNRiOGCstG_Xohb8CgG5UGwBRpMIQg:1571032079139&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiayIfIhpvlAhUGmuAKHbfRDaIQ_AUIEigB&biw=1280&bih=666&dpr=2) The perfect companion for [tokyonight-vim](https://github.com/ghifarit53/tokyonight-vim) Adapted from the original, [Visual Studio Code theme](https://github.com/enkia/tokyo-night-vscode-theme).

## Branches

- Master: stable production branch.
- Next: staging branch, has all release candidate features.
- Experimental: branch that I use daily. It can be unstable and can be changed anytime.
- Legacy: old unmaintained tokyo-night-tmux version.

## Installation

You can install using any method below:

### With TPM

Add this line to your `tmux.conf`:

```tmux
set -g @plugin "janoamaral/tokyo-night-tmux"
```

### Manually

Clone this repo

```bash
git clone https://github.com/janoamaral/tokyo-night-tmux.git /home/your_user/somewhere/tokyo-night-tmux
```

Add this line to your `tmux.conf`:

```tmux
run-shell "/home/your_user/somewhere/tokyo-night-tmux/tokyo-night.tmux
```