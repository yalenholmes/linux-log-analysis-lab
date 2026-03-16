# Linux Log Investigation Commands

## View log file

cat /var/log/syslog

## Search logs

grep error /var/log/syslog

## Follow logs live

tail -f /var/log/syslog

## View authentication logs

cat /var/log/auth.log

## Systemd logs

journalctl