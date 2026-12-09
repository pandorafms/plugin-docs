# Legacy modules for Linux

*Article last updated: 2026-12-03.*

## What it does

The Legacy modules for Linux collection packages 24 module definitions from the old Pandora FMS Library that use the `module_begin…module_end` format. It contains the OpenVPN sessions check and the 23 DRBD checks.

This is a **collection of module definitions**, not a plugin. It does not install an agent or a binary: each block is imported into the Pandora FMS Linux agent configuration or created as a module in the console.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Pandora FMS Linux agent on the monitored host | `Required` | The definitions are executed by the agent |
| OpenVPN log at `/var/log/openvpn.log` | `Required` for the OpenVPN module | The module reads that file |
| DRBD 8 with `drbd-overview`, `drbdadm` and `/proc/drbd` | `Required` for the DRBD modules | The definitions use those commands and files |
| Pacemaker/Corosync with `crm` | `Required` for the cluster status modules | The definitions run `crm status` |
| DRBD 9 and later | `Not validated` | The definitions use DRBD 8 commands |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A Pandora FMS Linux agent** on the monitored host.
2. **`cat`, `grep`, `gawk`, `drbd-overview`, `drbdadm` and `crm`** on the host, depending on the modules used.
3. **Access to `/var/log/openvpn.log`, `/proc/drbd`** and the DRBD/Heartbeat tools.
4. **Permission to read the log and the DRBD state** for the agent user.

## Configure

Copy the blocks from `linux.txt` into the Linux agent configuration file, or create the modules in the console with the same fields.

Recommended module groups:

| Group | Modules |
| --- | --- |
| `Legacy Linux OpenVPN` | `OpenVPN_Sessions` |
| `Legacy Linux DRBD` | Filesystem use, state, role, filesystem status, network, disk, activity log, bitmap, pending, local count, unacknowledged, epoch, application pending, write order, out-of-sync |
| `Legacy Linux DRBD Cluster` | MySQL, Apache, Pandora server, filesystem and IP status through `crm status` |
| `Legacy Linux DRBD Heartbeat` | Heartbeat process count |

The modules are migrated as-is. Review the commands and paths before enabling them.

## Verify

Run the modules manually from the agent or create them disabled first, then enable them and check the first value. The OpenVPN module counts historical log lines; the DRBD modules return the values of `drbd-overview`, `drbdadm` and `/proc/drbd`.

## Understand the results

- **OpenVPN:** `OpenVPN_Sessions`, `generic_data_inc`, counts `Peer Connection Initiated` lines in the log.
- **DRBD filesystem:** percentage of filesystem use, status, role and filesystem state.
- **DRBD network and disk:** send/receive, write/read, activity log, bitmap, pending, local count, unacknowledged, epoch, application pending, write order and out-of-sync.
- **DRBD cluster:** MySQL, Apache, Pandora server, filesystem and IP status through `crm status`.
- **Heartbeat:** number of running Heartbeat processes.

The exact value depends on the DRBD version and on the cluster state.

## Operate and troubleshoot

- **The OpenVPN module returns a large number** — it counts historical log lines, not active sessions.
- **The DRBD modules are empty** — DRBD 9 does not provide the same `drbd-overview` output or `/proc/drbd` format.
- **`crm: command not found`** — the host does not have Pacemaker/Corosync or the `crm` shell.
- **The filesystem module fails** — the `drbd-overview` command is not installed.
- **The agent does not execute the module** — check the `module_plugin` line or the module command in the console.

## Reference

### Modules

| Module | Type | Check |
| --- | --- | --- |
| `OpenVPN_Sessions` | `generic_data_inc` | Historical OpenVPN log lines |
| `% Use filesystem` | `generic_data` | Filesystem use |
| `Status drbd` | `generic_data_string` | DRBD connection state |
| `Role drbd` | `generic_data_string` | DRBD role |
| `Filesystem Status` | `generic_data_string` | DRBD disk state |
| `Network_Send__DRBD` | `generic_data` | KB sent to the peer |
| `Network_Received__DRBD` | `generic_data` | KB received from the peer |
| `Disk_write__DRBD` | `generic_data` | KB written locally |
| `Disk_read__DRBD` | `generic_data` | KB read locally |
| `Activity_log__DRBD` | `generic_data` | Activity log number |
| `Bit_map__DRBD` | `generic_data` | Bitmap area |
| `Pending__DRBD` | `generic_data` | Pending requests |
| `Local_count__DRBD` | `generic_data` | Local requests |
| `Unacknowledged__DRBD` | `generic_data` | Unacknowledged requests |
| `Epoch__DRBD` | `generic_data` | Epoch items |
| `Aplication_pending__DRBD` | `generic_data` | Application pending requests |
| `Write_Order__DRBD` | `generic_data_string` | Write order method |
| `Out_of_sync__DRBD` | `generic_data` | Out-of-sync storage |
| `Mysql_drbd_status` | `generic_data_string` | MySQL status through `crm` |
| `Apache_drbd_status` | `generic_data_string` | Apache status through `crm` |
| `Pandora_server_drbd_status` | `generic_data_string` | Pandora server status through `crm` |
| `fs_mysql_status` | `generic_data_string` | MySQL filesystem status through `crm` |
| `Heartbeat Processes` | `generic_data` | Running Heartbeat processes |
| `IP_mysql_status` | `generic_data_string` | MySQL IP status through `crm` |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.legacy_modules_linux` |
| Marketplace name | Legacy modules for Linux |
| Package | `linux.txt` |
| Type | Collection of module definitions |
| License | Free download |
