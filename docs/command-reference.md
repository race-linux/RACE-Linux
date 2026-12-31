# RACE Linux Command Reference

## 1. Purpose

This document provides commonly used Linux terminal commands for RACE Linux users.

## 2. System Information

| Command | Description |
|---|---|
| `uname -a` | Display kernel information |
| `hostnamectl` | Display system information |
| `lsb_release -a` | Display distribution information |
| `uptime` | Show system running time |
| `free -h` | Display memory usage |
| `df -h` | Display disk usage |
| `lscpu` | Display CPU information |

## 3. File and Directory Management

| Command | Description |
|---|---|
| `pwd` | Show current directory |
| `ls` | List files |
| `ls -la` | List all files with details |
| `cd` | Change directory |
| `mkdir` | Create directory |
| `touch` | Create an empty file |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `find` | Search for files |

## 4. Package Management

| Command | Description |
|---|---|
| `sudo apt update` | Refresh package information |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install package-name` | Install a package |
| `sudo apt remove package-name` | Remove a package |
| `apt search keyword` | Search for packages |
| `apt show package-name` | Display package information |

## 5. Process Management

| Command | Description |
|---|---|
| `ps aux` | List running processes |
| `top` | Monitor system processes |
| `htop` | Interactive process monitoring, if installed |
| `kill PID` | Send a termination signal |
| `pgrep process-name` | Find process IDs |

## 6. Networking

| Command | Description |
|---|---|
| `ip addr` | Display network interfaces |
| `ip route` | Display routing information |
| `ping hostname` | Test network connectivity |
| `ss -tuln` | Display listening network sockets |
| `nmcli device status` | Display network device status |
| `curl URL` | Transfer data from a URL |

## 7. Storage Management

| Command | Description |
|---|---|
| `lsblk` | List storage devices |
| `blkid` | Display block device information |
| `du -sh directory` | Display directory size |
| `mount` | Display mounted filesystems |
| `findmnt` | Display filesystem mount information |

## 8. Permissions

| Command | Description |
|---|---|
| `chmod` | Change file permissions |
| `chown` | Change file ownership |
| `groups` | Display user groups |
| `id` | Display user and group IDs |

## 9. Development Tools

| Command | Description |
|---|---|
| `git --version` | Display Git version |
| `gcc --version` | Display GCC version |
| `python3 --version` | Display Python version |
| `java --version` | Display Java version |
| `make --version` | Display Make version |

These tools must be installed before their commands can be used.

## 10. Important Safety Notes

- Understand a command before executing it.
- Avoid running commands copied from untrusted sources.
- Review commands that use `sudo`.
- Be especially careful with disk formatting and deletion commands.
- Never share passwords, access tokens, or private keys.

## 11. Documentation Status

Status: Initial command reference.

Commands and examples should be reviewed against the final RACE Linux base system.
