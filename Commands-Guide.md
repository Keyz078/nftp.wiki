
---
# Commands Guide

nftp provides commands similar to `sftp` or Unix file operations.

| Command | Description | Example |
|---------|-------------|---------|
| `ls` | List directory contents (supports `-l`, `-lh`) | `ls -lh dir/` |
| `cd` | Change directory | `cd Documents` |
| `pwd` | Show current remote path | `pwd` |
| `get` | Download file(s) from server | `get file.txt` |
| `put` | Upload file(s) to server, supports direct target path | `put local.txt dir/` |
| `cp` | Copy remote file/directory. Supports `-r`, `-i` | `cp -r src/ dest/` |
| `mv` | Move/rename remote file. Supports `-i` | `mv old.txt new.txt` |
| `rm` | Remove remote file/directory. Supports `-f` (force) | `rm -f file.txt` |
| `mkdir` | Create directory | `mkdir new_folder` |
| `exit` / `quit` | Exit CLI | `exit` |

---
