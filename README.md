# Installation

**1. Install tmux and xclip**

```bash
sudo apt update
sudo apt install tmux xclip -y
```

**2. Open tmux configuration & download plugins**

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
vi ~/.tmux.conf
```

**3. Add the following configuration**

```bash
Download or copy tmux.conf file
```

**4. Save the file**

- `Shift + wq` → Enter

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
**7. Install plugins**

press `Ctrl + B`, then `Shift + I` → Enter = When see successful or done

