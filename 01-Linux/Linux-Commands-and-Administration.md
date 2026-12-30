# Linux Commands and Administration

These notes cover the Linux commands and administration topics practised during the learning sessions. Examples use Ubuntu/Debian unless mentioned otherwise.

## 1. Navigation and files

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Show current directory | `pwd` |
| `ls` | List files | `ls -l` |
| `ls -la` | Include hidden files | `ls -la` |
| `cd` | Change directory | `cd /var/log` |
| `mkdir` | Create directory | `mkdir linux-revision` |
| `touch` | Create an empty file or update timestamp | `touch notes.txt` |
| `cat` | Display or concatenate files | `cat notes.txt` |
| `cp` | Copy files/directories | `cp a.txt backup.txt` |
| `mv` | Move or rename | `mv old.txt new.txt` |
| `rm` | Remove files | `rm file.txt` |
| `rmdir` | Remove an empty directory | `rmdir old-dir` |

Be careful with `rm -r` and especially `rm -rf`: they can permanently remove directory contents. Check the path before running them.

## 2. Read and inspect files

- `head -n 10 file.log` — first 10 lines.
- `tail -n 20 file.log` — last 20 lines.
- `tail -f app.log` — follow new log lines live.
- `less file.log` — scroll through a file; press `q` to quit.
- `grep "ERROR" app.log` — find matching lines.
- `grep -i "error" app.log` — case-insensitive search.
- `grep -n "ERROR" app.log` — show line numbers.

## 3. Editing files

- `nano notes.txt` — open the Nano editor.
- `vi notes.txt` — open the Vi editor.
- In Vi, press `i` to enter insert mode, `Esc` to leave it, then type `:wq` and press Enter to save and quit. Use `:q!` to quit without saving.

## 4. Users, groups and permissions

Linux permissions apply to **user (u)**, **group (g)** and **others (o)**. The three permission bits are read (r=4), write (w=2) and execute (x=1).

| Numeric mode | Meaning |
|---|---|
| 7 | rwx |
| 6 | rw- |
| 5 | r-x |
| 4 | r-- |

Examples:

```bash
chmod 755 script.sh
chmod 644 notes.txt
chmod u+x script.sh
chmod g-w shared.txt
chown ubuntu:ubuntu file.txt
```

- `chmod` changes permissions.
- `chown` changes owner and optionally group.
- `getent passwd username` looks up a user.
- `getent group groupname` looks up a group.
- `id username` displays user and group IDs.
- `sudo command` runs one command with elevated privileges.
- `sudo -i` opens a root login shell. Exit it with `exit`.

Use elevated privileges only when required.

## 5. Processes

- `ps aux` — list running processes.
- `ps -ef` — another full process listing.
- `pgrep nginx` — find process IDs by process name.
- `pgrep -a nginx` — show matching process IDs and command lines.
- `kill PID` — request a process to terminate.
- `top` — live process and resource view.

A process ID (PID) identifies a running process. Try graceful termination before force-killing a process.

## 6. Disk and memory

- `df -h` — filesystem space in human-readable units.
- `du -sh /var/log` — total size of a directory.
- `du -h file.txt` — size of a file or path.
- `du -ah /var/log` — show files and directories, including individual files.
- `free -h` — memory and swap summary.

Remember: `df` reports filesystem usage; `du` estimates space used by files and directories.

## 7. Text-processing commands

```bash
grep "failed" app.log
sort names.txt | uniq
cut -d: -f1 /etc/passwd
tr 'a-z' 'A-Z' < input.txt
sed 's/old/new/g' input.txt
awk '{print $1}' access.log
cat app.log | grep "ERROR" | wc -l
```

- `sort` sorts lines.
- `uniq` removes or counts adjacent duplicate lines; sort first when duplicates may not be adjacent.
- `cut` extracts fields or character positions.
- `tr` translates or deletes characters.
- `sed` edits or filters text streams.
- `awk` processes text by fields and patterns.
- `xargs` builds command arguments from standard input, for example: `find . -name "*.log" -print0 | xargs -0 ls -l`.

## 8. Package management

Ubuntu/Debian uses APT and usually installs `.deb` packages.

```bash
sudo apt update
apt search apache2
apt show apache2
sudo apt install apache2
sudo apt remove apache2
sudo apt purge apache2
sudo apt autoremove
dpkg -l | grep apache2
```

- `apt update` refreshes package metadata; it does not upgrade installed packages.
- `apt upgrade` upgrades installed packages.
- `apt search` searches package names and descriptions.
- `apt show` displays package details.
- `apt remove` removes a package but may leave configuration files.
- `apt purge` also removes package configuration files.
- `dpkg -l` lists installed package records.

On RHEL-family distributions, package management commonly uses `dnf` (and older systems may use `yum`). Useful commands include `dnf search PACKAGE`, `dnf info PACKAGE`, `dnf list installed`, `dnf repolist`, and `sudo dnf remove PACKAGE`. Do not mix APT commands with RPM-based systems.

## 9. Services, logs and system basics

```bash
systemctl status ssh
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl enable ssh
journalctl -u ssh
journalctl -u ssh -f
uname -a
cat /etc/os-release
```

- `systemctl status` checks a service.
- `start` and `stop` control it now.
- `enable` configures it to start at boot.
- `journalctl` reads systemd journal logs.
- `/var/log` commonly contains application and system log files.

## 10. Scheduling with cron

Edit the current user's crontab:

```bash
crontab -e
crontab -l
```

Cron format:

```text
minute hour day-of-month month day-of-week command
```

Example — run a script every day at 2:30 AM:

```cron
30 2 * * * /home/ubuntu/backup.sh
```

Use absolute paths in cron jobs and redirect output to a log when troubleshooting:

```cron
30 2 * * * /home/ubuntu/backup.sh >> /home/ubuntu/backup.log 2>&1
```

## 11. Shutdown and reboot

- `sudo reboot` — reboot the system.
- `sudo shutdown -h now` — shut down now.
- `sudo shutdown -r now` — reboot now.
- `sudo init 6` — request a reboot on systems using the traditional SysV runlevel interface; prefer `reboot` on modern systemd distributions.

## 12. Quick troubleshooting workflow

1. Check the exact error message.
2. Confirm the current user and path: `whoami`, `pwd`.
3. Check whether the service is running: `systemctl status SERVICE`.
4. Check logs: `journalctl -u SERVICE -n 100` or inspect the application's log.
5. Check CPU/memory/processes: `top`, `free -h`, `ps aux`.
6. Check disk space: `df -h`, then locate large directories with `du -sh`.
7. Make one safe change at a time and verify.

## Interview revision

**Q: Difference between `df` and `du`?**  
A: `df` shows filesystem-level free and used space. `du` estimates the space used by selected files and directories.

**Q: Difference between `rm` and `rmdir`?**  
A: `rm` removes files; `rmdir` removes empty directories.

**Q: Difference between `sudo` and `sudo -i`?**  
A: `sudo` runs a command with elevated privileges. `sudo -i` starts a root login shell.

**Q: What does `chmod 755` mean?**  
A: Owner gets read, write and execute; group and others get read and execute.

**Q: How do you follow a log file live?**  
A: Use `tail -f app.log`.

---
