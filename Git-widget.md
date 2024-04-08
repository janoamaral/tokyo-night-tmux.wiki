## About

A git status plugin with handy features:

- Branch name
- Branch status: changes, additions, deletions and untracked files
- Repo status indicator: dirty, needs pull, needs push or synced.

With all this information directly available minimize the change that you forget to pull or push changes from remote, very useful if you use various computers. This is the logic of every indicator

```mermaid
flowchart TD
    A[Git Status]
    A --> B{Is dirty?}
    B -->|YES| D[Sync icon]
    B -->|NO| E{Has to push?}
    E -->|YES| F[Push icon]
    E -->|NO| G{Has to fetch? <5min>}
    G -->|YES| J{Has to pull?}
    G -->|NO| I[End]
    J -->|YES| H[Pull icon]
    J -->|NO| K[Clean icon]
``` 

![image](https://github.com/janoamaral/tokyo-night-tmux/assets/10008708/59330342-2d92-4b4c-9622-6a1c3c4a3b8a)


## Configuration