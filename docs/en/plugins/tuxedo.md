# Tuxedo monitoring plugin

*Article last updated: 2026-12-02.*

## What it does

The Tuxedo monitoring plugin reads an Oracle Tuxedo domain through `tmadmin` and publishes the domain totals, interfaces, queues, services, servers and clients as Pandora FMS modules. It is an **agent plugin**: the Pandora FMS agent on the Tuxedo host runs it, reads the module XML and updates the modules of that agent.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Oracle Tuxedo with `tmadmin` available on the agent host | `Required` | The plugin runs `tmadmin` commands |
| Tuxedo environment configured for the agent user | `Required` | `TUXDIR`, `APPDIR` and `TUXCONFIG` must resolve the domain |
| Perl on the agent host | `Required` | The plugin is a Perl script |
| Tuxedo 11gR1 | `Documented target` | The sample configuration uses Tuxedo 11gR1 paths |
| Tuxedo 22.1 and later | `Not validated` | No release-specific validation record exists |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **Oracle Tuxedo** on the host that runs the Pandora FMS agent.
2. **The Tuxedo environment variables** configured for the agent user.
3. **`tmadmin` in `PATH`**.
4. **Perl** on the agent host.
5. **The plugin script and configuration file** in the agent plugin directory.

### Install the plugin

Copy `Pandora_Plugin_Tuxedo.pl` and `zbea-tuxedo.conf` to the Pandora FMS agent plugin directory, for example `/usr/share/pandora_agent/plugins/`, and give the script execute permission.

## Configure

The plugin takes the configuration file as its only argument:

```bash
Pandora_Plugin_Tuxedo.pl zbea-tuxedo.conf
```

The configuration file contains one `tuxedo_stats` line per check:

```text
tuxedo_stats <instance>;<check>;<argument>
```

| Check | What it reads | Argument |
| --- | --- | --- |
| `bbstats` | Domain totals: servers, services, queues and interfaces | None |
| `check_interface` | Interface status and counters | Interface name or `*` |
| `check_queue` | Queue load, requests and average length | Queue name or `*` |
| `check_service` | Service status and requests | Service name or `*` |
| `check_server` | Server status, uptime, requests and load | Server name or `*` |
| `check_client` | Client status and requests | Client name or `*` |

Example:

```text
tuxedo_stats tmadmin;bbstats;
tuxedo_stats tmadmin;check_interface;*
tuxedo_stats tmadmin;check_queue;*
tuxedo_stats tmadmin;check_service;*
tuxedo_stats tmadmin;check_server;*
```

The first field is the Tuxedo instance name used in the module names. The second field is the check. The third field is the object name or `*` for all objects.

## Verify

Run the plugin manually from the Tuxedo host:

```bash
./Pandora_Plugin_Tuxedo.pl zbea-tuxedo.conf
```

A successful run prints the module XML on standard output. If `tmadmin` is not in the Tuxedo environment, the command returns no data or an error.

## Understand the results

The plugin creates modules named `Tux_<Metric>_<instance>` and, for per-object checks, `Tux_<Metric>_<instance>_<object>`:

- `Tux_TotalServerCount_<instance>`, `Tux_TotalServiceCount_<instance>`, `Tux_TotalQueueCount_<instance>`, `Tux_TotalInterfaceCount_<instance>`.
- `Tux_InterfaceStatus_*`, `Tux_InterfaceRequestsDone_*`, `Tux_InterfaceRequestsQueued_*`, `Tux_InterfaceActiveObjects_*`.
- `Tux_WkQueued_*`, `Tux_RequestsQueued_*`, `Tux_AvgQueueLength_*`.
- `Tux_ServiceStatus_*`, `Tux_ServiceRequestsDone_*`.
- `Tux_ServerStatus_*`, `Tux_ServerUptime_*`, `Tux_ServerRequestsDone_*`, `Tux_ServerLoadDone_*`.
- `Tux_ClientStatus_*`, `Tux_ClientUptime_*`, `Tux_ClientRequestsMade_*`, `Tux_ClientRequestsOutstanding_*`.

The exact set depends on the checks in the configuration file and on the Tuxedo version. The plugin does not add thresholds; configure them in Pandora FMS.

## Operate and troubleshoot

- **No modules** — `tmadmin` is not in `PATH`, the Tuxedo environment is not configured for the agent user, or the domain is not running.
- **A check returns nothing** — the check name or the object name is wrong, or the object does not exist.
- **The module names change after a rename** — the object name is part of the module name.
- **The agent does not execute the plugin** — check the `module_plugin` line in the agent configuration and the script permissions.
- **Tuxedo 22 returns different output** — compare the `tmadmin` output and adjust the parsing in the script.

## Reference

### Configuration lines

| Field | Description |
| --- | --- |
| `tuxedo_stats` | Fixed keyword. |
| `<instance>` | Tuxedo instance name used in the module names. |
| `<check>` | `bbstats`, `check_interface`, `check_queue`, `check_service`, `check_server` or `check_client`. |
| `<argument>` | Object name or `*`. |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.tuxedo` |
| Marketplace name | Tuxedo monitoring |
| Package | `Pandora_Plugin_Tuxedo_windows.zip` |
| Type | Agent plugin, module XML |
| Executable | `Pandora_Plugin_Tuxedo.pl` |
| License | Free download |
