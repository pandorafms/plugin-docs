# IPAM DHCP plugin

*Article last updated: 2026-12-02.*

## What it does

The IPAM DHCP plugin reads the scopes, exclusion ranges, reservations and leases of a Windows DHCP server and publishes the usage, available, free, assigned and reserved addresses of each scope. It can print the modules for a Pandora FMS agent or publish a Discovery document for the IPAM inventory.

The plugin is an **agent plugin with an optional Discovery mode**. In agent plugin mode the agent executes it and ingests the module XML; in server plugin mode it builds a discovery document with the DHCP network data.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Windows DHCP server with the PowerShell DHCP module | `Required` | The plugin runs `Get-DhcpServerv4*` cmdlets |
| A host that can run the PowerShell commands | `Required` | The commands run locally or through the configured `exe` |
| Perl with `PandoraFMS::PluginTools`, `Net::Ping` and `Thread::Queue` | `Required` when running from source | The script imports those modules |
| Current Windows Server versions | `Not validated` | No release-specific validation record exists |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A Windows DHCP server** with the PowerShell DHCP module.
2. **A host that can execute the PowerShell commands**, locally or through `exe`.
3. **The Perl modules** listed above, or the packaged Windows executable.
4. **Permission to read** the DHCP scopes, reservations and leases.
5. **The Pandora FMS agent** for agent plugin mode, or the Pandora FMS server for Discovery mode.

### Install the plugin

Copy `ipam_agent_tool.pl` or `ipam_agent_tool.exe` to the host that will run it. The source version needs the Perl modules and `PandoraFMS::PluginTools`; the executable includes the runtime.

## Configure

The plugin reads a configuration file through `PandoraFMS::PluginTools`. The main keys are:

| Key | Description |
| --- | --- |
| `exe` | Command prefix used to execute PowerShell, for example `powershell` or a remote execution wrapper. |
| `module_header` | Prefix of the module names. |
| `agent_name` | Agent name for server plugin mode. |
| `agent_alias` | Agent alias. |
| `ping_enabled` | `1` pings the addresses to verify whether they are in use. |
| `ping_timeout` | Ping timeout in seconds. |
| `ping_block` | Number of addresses per ping block. |
| `as_server_plugin` | `1` publishes a Discovery document instead of module XML. |
| Delivery keys | `mode`, `tentacle_ip`, `tentacle_port`, `local_folder`, `temp`. |

Example:

```ini
exe=powershell
module_header=DHCP_
agent_name=dhcp01
ping_enabled=0
ping_timeout=1
ping_block=50
as_server_plugin=0
```

The module names are `<module_header>[<network>] dhcp usage`, `... dhcp available ips`, `... dhcp free ips`, `... dhcp assigned ips` and `... dhcp reserved ips`.

## Verify

Run the plugin manually and check the output:

```bash
./ipam_agent_tool.pl ipam.conf
```

In agent plugin mode it prints the module XML; in server plugin mode it prints the discovery document. If the PowerShell commands fail, the plugin reports the error and returns no data for the affected scope.

## Understand the results

- **Usage:** percentage of addresses in use in the scope.
- **Available:** addresses in the valid ranges, including reserved ones.
- **Free:** available addresses that are not reserved.
- **Assigned:** leases plus reservations.
- **Reserved:** reservation count.
- **Discovery mode:** a JSON object with the DHCP networks, ranges, exclusion ranges, reservations and leases.

The plugin calculates the available addresses from the scope range and the exclusion ranges; it does not count addresses outside the range.

## Operate and troubleshoot

- **No scopes** — the PowerShell DHCP module is not available or the user cannot read the scopes.
- **`exe` is empty on Linux** — set `exe` to a command that runs PowerShell remotely, or run the plugin on Windows.
- **The ping option is slow** — reduce `ping_block` or disable `ping_enabled`.
- **The discovery document is empty** — `as_server_plugin` is not enabled or the DHCP queries failed.
- **The module names are not the expected ones** — review `module_header`.
- **The agent does not execute the plugin** — check the `module_plugin` line and the script permissions.

## Reference

### Configuration keys

| Key | Description |
| --- | --- |
| `exe` | PowerShell execution prefix. |
| `module_header` | Module name prefix. |
| `agent_name`, `agent_alias` | Agent identity for server mode. |
| `ping_enabled`, `ping_timeout`, `ping_block` | Ping options. |
| `as_server_plugin` | Discovery mode. |
| `mode`, `tentacle_ip`, `tentacle_port`, `local_folder`, `temp` | Delivery options. |

### PowerShell commands

| Command | Data |
| --- | --- |
| `Get-DhcpServerv4Scope` | Scopes |
| `Get-DhcpServerv4ExclusionRange` | Exclusion ranges |
| `Get-DhcpServerv4ScopeStatistics` | Usage percentage |
| `Get-DhcpServerv4Reservation` | Reservations |
| `Get-DhcpServerv4Lease` | Active leases |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.ipam` |
| Marketplace name | IPAM DHCP |
| Package | `ipam_agent_tool.zip` |
| Type | Agent plugin, optional Discovery |
| Executable | `ipam_agent_tool` |
| License | Free download |
