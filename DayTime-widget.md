## About

A simple date/time widget.

## Configuration

This widget is enabled by default. To change the visibility add this to your `.tmux.conf` file

```
set -g @tokyo-night-tmux_show_datetime 0 # use 0 to disable
set -g @tokyo-night-tmux_show_datetime 1 # or use 1 to enable
```

### Format

#### Date format:

```
set -g @tokyo-night-tmux_date_format <format>
```
Formats

- `YMD`: (Year Month Day), 2024-01-31
- `MDY`: (Month Day Year), 01-31-2024
- `DMY`: (Day Month Year), 31-01-2024

Example:

```
set -g @tokyo-night-tmux_date_format YMD # Shows 2024-01-31 < 21:25
```


#### Time format:

```
set -g @tokyo-night-tmux_date_format <format>
```
Formats

- `YMD`: (Year Month Day), 2024-01-31
- `MDY`: (Month Day Year), 01-31-2024
- `DMY`: (Day Month Year), 31-01-2024

Example:

```
set -g @tokyo-night-tmux_date_format YMD # Shows 2024-01-31 < 21:25
```

