# iptables monitoring plugin

*Article last updated: 2026-12-03.*

## What it does

The iptables monitoring plugin reads the Netfilter connection tracking tables and the IP forwarding flag of a Linux host and returns the active, new and invalid conntrack entries, the established, time-wait, SYN-wait, FIN-wait and unreplied connections and the forwarding state as Pandora FMS modules.

The plugin is an **agent plugin**: the Pandora FMS agent on the Linux host runs the script, reads the module XML and updates the modules of that agent.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Linux kernel with `/proc/net/stat/ip_conntrack` and `/proc/net/ip_conntrack` | `Required` | The script reads both files |
| `bc`, `grep`, `awk`, `cat` and `rm` on the agent host | `Required` | The script uses those commands |
| Modern kernels with `nf_conntrack` instead of `ip_conntrack` | `Not supported` | The old `/proc/net/ip_conntrack` file is not available |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A Linux host with Netfilter conntrack enabled**.
2. **The legacy `/proc/net/ip_conntrack` and `/proc/net/stat/ip_conntrack` files**.
3. **`bc`, `grep`, `awk`, `cat` and `rm`** on the agent host.
4. **The Pandora FMS Linux agent** on the host.

### Install the plugin

Copy `iptables_plugin.sh` to the Pandora FMS agent plugin directory and give it execute permission.

## Configure

The plugin takes no arguments. Add it to the agent configuration with a `module_plugin` line:

```text
module_plugin iptables_plugin.sh
```

The script runs once per agent interval and prints the module XML. It writes temporary files under `/tmp`.

## Verify

Run the plugin manually on the Linux host:

```bash
./iptables_plugin.sh
```

A successful run prints the module blocks. If the conntrack files do not exist, the counts are empty or the script fails.

## Understand the results

The plugin creates these modules:

| Module | Meaning |
| --- | --- |
| `Conntrack Active Entries` | Active entries in the conntrack table. |
| `Conntrack New` | New connections in the conntrack table. |
| `Conntrack Invalid` | Invalid conntrack entries. |
| `fw_con_established` | Established connections. |
| `fw_con_timewait` | Connections in `TIME_WAIT`. |
| `fw_con_syn_wait` | Connections in `SYN_WAIT`. |
| `fw_con_fin_wait` | Connections in `FIN_WAIT`. |
| `fw_con_unreplied` | Unreplied connections. |
| `fw_enabled` | IPv4 forwarding state (`/proc/sys/net/ipv4/ip_forward`). |

The counters are read from `/proc/net/stat/ip_conntrack` and `/proc/net/ip_conntrack`. The plugin does not add thresholds; configure them in Pandora FMS.

## Operate and troubleshoot

- **No modules** — `/proc/net/ip_conntrack` does not exist. Modern kernels expose `nf_conntrack` instead.
- **`bc: command not found`** — install `bc` on the agent host.
- **The counts are empty** — the conntrack table is disabled or the kernel module is not loaded.
- **Permission denied** — the agent user cannot read the `/proc/net` files.
- **The agent does not execute the plugin** — check the `module_plugin` line and the script permissions.

## Reference

### Command-line execution

```bash
iptables_plugin.sh
```

No arguments and no configuration file.

### Files read

| File | Purpose |
| --- | --- |
| `/proc/net/stat/ip_conntrack` | Conntrack counters |
| `/proc/net/ip_conntrack` | Connection states |
| `/proc/sys/net/ipv4/ip_forward` | Forwarding state |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.iptables` |
| Marketplace name | iptables monitoring |
| Package | `iptables_plugin.zip` |
| Type | Agent plugin, module XML |
| Executable | `iptables_plugin.sh` |
| License | Free download |
