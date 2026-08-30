# ram - High-Performance RAM Workspace for Git Repositories

`ram` is a lightweight Bash utility designed primarily for Linux systems and SBCs like the **Raspberry Pi**. It mounts a temporary workspace inside RAM (`/dev/shm`), drastically reducing SD card write wear and accelerating file operations and build/compilation times.

---

## Key Features

- **SD Card Lifespan Protection**: Intermediate build files (`.o`, build logs, binary artifacts) are generated inside RAM (`tmpfs`) and never touch the SD card.
- **Direct Git Proxy**: Symlinks the `.git` directory back to disk. Every `git commit`, `git branch`, or `git add` executed inside RAM updates your on-disk repository instantly.
- **Smart `.gitignore` Filtering**: Leverages `rsync --filter=':- .gitignore'` on exit:
  - Tracked source files & persistent untracked files (e.g. `notes.txt`, `.env`) are mirrored back to disk.
  - Ignored build artifacts are automatically scrapped when the session ends.
- **Safety Traps**: Gracefully captures `exit`, `Ctrl+D`, `Ctrl+C` (`SIGINT`), `SIGTERM`, and terminal hangups (`SIGHUP`) to guarantee changes sync back before cleaning up RAM.
- **Visual Prompt Indicator**: Spawns an interactive shell with a modified `$PS1` prompt (`[RAM:repo-name]`) so you always know when you are working inside RAM.

---

## License

[CC0 1.0 Universal (Public Domain Dedication)](LICENCE.md). Feel free to use, modify, and share without restrictions!

---

## Installation

1. Clone this repository or copy the `ram` script to a directory in your `$PATH`:
   ```bash
   chmod +x ram
   cp ram ~/.local/bin/ram   # or /usr/local/bin/ram
   ```

2. Ensure `rsync` and `git` are installed on your system:
   ```bash
   sudo apt install rsync git
   ```

---

## Usage

Navigate to any Git repository root and run `ram`:

```bash
cd ~/projects/my-app
ram
```
