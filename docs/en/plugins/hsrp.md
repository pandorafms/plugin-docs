# HSRP monitoring plugin

*Article last updated: 2026-12-02.*

## What it does

The HSRP monitoring plugin checks the Hot Standby Router Protocol groups of a Cisco router over SNMP. It walks the HSRP groups, reads the virtual IP, the active and standby router addresses and the group state, and returns a single status code.

The plugin is a **server plugin**. It runs on the Pandora FMS server, connects to the router with an SNMP v2c community and prints a numeric state. It does not create an agent or a module by itself.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Cisco router with HSRP and the HSRP MIB enabled | `Required` | The plugin reads `1.3.6.1.9.9.106.1.2.1.1` |
| SNMP v2c | `Required` | The script uses `snmpwalk` and `snmpget` with `-v 2c` |
| SNMP v3 | `Not supported` | The script has no SNMPv3 options |
| Net-SNMP tools (`snmpwalk`, `snmpget`) | `Required` | The script calls both tools |
| Current IOS/IOS-XE releases | `Not validated` | No release-specific validation record exists |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A Cisco router with HSRP** and the HSRP MIB enabled.
2. **The SNMP v2c community** with read access.
3. **The Net-SNMP tools** on the Pandora FMS server.
4. **Network access** to the router on UDP `161`.

### Install the plugin

Copy `cisco_hsrp_plugin.sh` to the Pandora FMS server plugin directory and give it execute permission:

```bash
cp cisco_hsrp_plugin.sh /usr/share/pandora_server/util/plugin/
chmod +x /usr/share/pandora_server/util/plugin/cisco_hsrp_plugin.sh
```

Register it in the console or run it from an alert command or a scheduled task.

## Configure

The script takes seven positional arguments:

```bash
cisco_hsrp_plugin.sh -H <ROUTER> -C <COMMUNITY> -m <active|standby|state> <VALUE>
```

| Argument | Description |
| --- | --- |
| `-H <router>` | Router address or host name. Use the physical router, not the HSRP virtual IP. |
| `-C <community>` | SNMP v2c read community. |
| `-m active` | Checks that the active router has the IP in `<VALUE>`. |
| `-m standby` | Checks that the standby router has the IP in `<VALUE>`. |
| `-m state` | Checks that the router is in the state in `<VALUE>` (`active` or `standby`). |
| `<VALUE>` | IP address or state to check. |

Examples:

```bash
cisco_hsrp_plugin.sh -H 192.0.2.1 -C public -m active 192.0.2.254
cisco_hsrp_plugin.sh -H 192.0.2.1 -C public -m standby 192.0.2.253
cisco_hsrp_plugin.sh -H 192.0.2.1 -C public -m state active
```

The script walks all HSRP groups on the router and evaluates each one. It prints the final state code.

## Verify

Run the plugin manually:

```bash
./cisco_hsrp_plugin.sh -H <ROUTER> -C <COMMUNITY> -m state active
```

The output is one of these values:

| Value | Meaning |
| --- | --- |
| `1` | OK. |
| `0` | Critical. |
| `3` | Warning. |
| `2` | Unknown. |

Check that the router exposes the HSRP MIB:

```bash
snmpwalk -v2c -c <COMMUNITY> <ROUTER> 1.3.6.1.9.9.106.1.2.1.1
```

## Understand the results

The script evaluates every HSRP group found on the router:

- **Active IP:** the `cHsrpGrpActiveRouter` value must match the IP passed on the command line.
- **Standby IP:** the `cHsrpGrpStandbyRouter` value must match the IP passed on the command line.
- **State:** the `cHsrpGrpStandbyState` value `5` is `standby` and `6` is `active`. A different state is critical or unknown.

The final value is the worst state found across the groups. Create a `generic_proc` module if you only expect `0`/`1`, or a `generic_data` module with thresholds if you want to preserve the warning and unknown values.

## Operate and troubleshoot

- **`snmpwalk` or `snmpget` not found** — install the Net-SNMP tools on the Pandora FMS server.
- **No HSRP groups found** — the router does not expose the HSRP MIB, the community is wrong or the HSRP groups are not configured.
- **Always unknown** — the router host name matches the HSRP virtual IP. Query the physical router address.
- **The state check fails after a failover** — the expected state is no longer the current state. Update the check or use the active/standby IP check.
- **The community is visible** — the script passes it on the command line. Use a read-only community and restrict access to the server.
- **SNMPv3 is required** — the script has no SNMPv3 support; adapt it or use another plugin.

## Reference

### Command-line options

| Option | Description |
| --- | --- |
| `-H <router>` | Router address or host name. |
| `-C <community>` | SNMP v2c community. |
| `-m active\|standby\|state` | Check type. |
| `<VALUE>` | IP address or expected state. |

### OIDs

| Object | OID |
| --- | --- |
| HSRP group table | `1.3.6.1.9.9.106.1.2.1.1` |
| Virtual IP | `1.3.6.1.9.9.106.1.2.1.1.11` |
| Active router | `1.3.6.1.9.9.106.1.2.1.1.13` |
| Standby router | `1.3.6.1.9.9.106.1.2.1.1.14` |
| Standby state | `1.3.6.1.9.9.106.1.2.1.1.15` |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.hsrp` |
| Marketplace name | HSRP monitoring |
| Package | `cisco_hsrp_plugin.sh` |
| Type | Server plugin, SNMP |
| Executable | `cisco_hsrp_plugin.sh` |
| License | Free download |
