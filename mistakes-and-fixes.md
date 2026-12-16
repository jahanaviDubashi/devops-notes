## Day 1 mistakes
1. WSL: Ubuntu not in Start menu. Cause: distro not installed. Fix: wsl --install Ubuntu-24.04
2. code: command not found. Cause: VS Code/WSL extension not set up. Fix: install WSL extension, wsl --shutdown, reopen.
3. mkdir -p logs/scripts made a nested folder. Cause: / means a path. Fix: use a space, or mv.
4. rm instead of mv. Cause: wrong command word. Fix: mv old new.
5. find -name "*.bak" found nothing. Cause: file was app.log.bak. (trailing dot). Fix: read ls -la, use Tab completion.
6. cd app.log failed. Cause: cd is only for folders. Fix: use cat or nano for files.
