The Configuration Dispatch Daemon is part of the Node Configuration
Manager subsystem. cdispd waits for new incoming configuration
profiles. In case of changes with respect to the previous profile,
cdispd will invoke the affected components via the 'ncd' program.

## Monitoring

Systemd restarts the daemon five seconds after a failure. An explicit
stop leaves it stopped. If a monitor calls `check-ncm-cdispd`, switch
it to `systemctl is-active ncm-cdispd.service` for a liveness check or
`systemctl is-failed ncm-cdispd.service` to detect a failed unit.

Use `journalctl -u ncm-cdispd.service` to inspect starts, stops and
failures. The daemon's own log defaults to `/var/log/ncm-cdispd.log`.
