# Installation

**1. Install tmux and xclip**

```bash
sudo apt update
sudo apt install tmux xclip -y
```

**2. Open tmux configuration**

```bash
nano ~/.tmux.conf
```

**3. Add the following configuration**

```bash
set -g mouse on
set -g mode-keys vi

bind -T copy-mode-vi MouseDragEnd1Pane send-keys -X copy-pipe-and-cancel "xclip -selection clipboard -in"
bind -T copy-mode MouseDragEnd1Pane send-keys -X copy-pipe-and-cancel "xclip -selection clipboard -in"
```

**4. Save the file**

- `Ctrl + O` → Enter
- `Ctrl + X`

**5. Start tmux**

```bash
tmux
```

**6. Reload configuration**

Press `Ctrl + B`, then `Shift + :` to open the tmux command prompt.

Run:

```bash
source-file ~/.tmux.conf
```
