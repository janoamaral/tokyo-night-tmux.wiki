## About

![image](https://github.com/janoamaral/tokyo-night-tmux/assets/10008708/292d2ebc-ceda-44ca-bb73-a69163cf2af9)

The ideal companion for the modern developer! Get stats from GitHub or GitLab assigned to the user.

**Features**:

- Automatic provider detection (currently GitHub or Gitlab)
- Provider indicator
- PR count
- Issue count
- Issues tagged as bugs
- Comments

## Requirements

- [jq](https://jqlang.github.io/jq/)
- [github-cli](https://cli.github.com/) for GitHub
- [gitlab-cli](https://gitlab.com/gitlab-org/cli) for Gitlab
- [GNU BC](https://www.gnu.org/software/bc/)

## Configuration

This widget is enabled by default. To change the visibility add this to your `.tmux.conf` file

```
set -g @tokyo-night-tmux_show_wbg 0 # use 0 to disable
set -g @tokyo-night-tmux_show_wbg 1 # or use 1 to enable
```