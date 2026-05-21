# Linux Troubleshooting Scenarios

## Disk Full Issue
Commands:
- df -h
- du -sh /*
- find / -size +1G

## High CPU Usage
Commands:
- top
- ps -ef
- pidstat

## Service Down
Commands:
- systemctl status
- journalctl -xe
