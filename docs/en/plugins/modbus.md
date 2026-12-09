# ModBus monitoring plugin

*Article last updated: 2026-12-03.*

## What it does

The ModBus monitoring plugin queries a ModBus device through the `pollmb` tool from mblogic and returns the requested register value as a single number. It is a **server plugin**: it runs on the Pandora FMS server, executes one ModBus query and prints the value (or `-1` on error).

The plugin does not create an agent and does not return module XML. You register it as a Pandora FMS plugin and create a `generic_data` module for each register you want to monitor.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| ModBus TCP device reachable from the Pandora FMS server | `Required` | The plugin calls `pollmb.py` with the target host and port |
| mblogic `pollmb` installed at `/opt/mblogic_all/mbtools_2011-01-07/pollmb/pollmb.py` | `Required` | The path is hardcoded in the script |
| Python 2 for `pollmb.py` | `Required` | The mblogic tool is Python 2 |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A ModBus TCP device** reachable from the Pandora FMS server.
2. **The mblogic `pollmb` tool** at the expected path, with Python 2 available.
3. **Network access** to the ModBus port (`502` by default).
4. **The ModBus query** in the mblogic syntax, for example `-f 3 -a 80 -q 2`.

### Install the plugin

Copy `modbus_pandoraplugin.sh` to the Pandora FMS server plugin directory and give it execute permission. Install mblogic in `/opt/mblogic_all/mbtools_2011-01-07/` or edit the `POLLMB` path in the script.

## Configure

The plugin takes these options:

```bash
modbus_pandoraplugin.sh -t <HOST> -p <PORT> -c "<QUERY>"
```

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `-t` | Yes | — | ModBus device address. |
| `-p` | No | `502` | ModBus TCP port. |
| `-c` | Yes | — | mblogic query, for example `-f 3 -a 80 -q 2`. |
| `-u` | No | — | Optional user value passed to the script; it is not used by the query. |
| `-h` | No | — | Show help. |

Example:

```bash
modbus_pandoraplugin.sh -t 192.0.2.50 -p 502 -c "-f 3 -a 80 -q 2"
```

Register the plugin in **Plugins → Management → Create** and create a `generic_data` module that uses it. The plugin returns the decimal value of the register or `-1` when the query fails.

## Verify

Run the plugin manually:

```bash
./modbus_pandoraplugin.sh -t <HOST> -p 502 -c "-f 3 -a 80 -q 2"
```

A successful query prints a decimal number. A failed query prints `-1` and exits with the mblogic error code.

## Understand the results

- **One value per execution.** The plugin returns the register value selected by the mblogic query.
- **`-1` on error.** The module receives `-1` when the query fails; use a threshold or a `generic_proc` module if you need to alert on it.
- **No units or thresholds.** Configure them in the module definition.
- **The query format is mblogic-specific.** `-f` is the function code, `-a` the address and `-q` the quantity.

## Operate and troubleshoot

- **`-1`** — the device is unreachable, the port is wrong or the query is invalid.
- **`pollmb.py` not found** — install mblogic at the hardcoded path or edit `POLLMB` in the script.
- **`python: command not found`** — install Python 2 or adapt the interpreter path.
- **The module is always `-1`** — check the function code, the register address and the device permissions.
- **The plugin is not registered** — create the server plugin and the module in the console; the script alone does not create modules.

## Reference

### Command-line options

| Option | Description |
| --- | --- |
| `-t` | ModBus host. |
| `-p` | ModBus port, default `502`. |
| `-c` | mblogic query. |
| `-u` | Optional user value. |
| `-h` | Help. |

### mblogic path

```text
/opt/mblogic_all/mbtools_2011-01-07/pollmb/pollmb.py
```

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.modbus` |
| Marketplace name | ModBus monitoring |
| Package | `modbus_pandoraplugin.sh.zip` |
| Type | Server plugin, single value |
| Executable | `modbus_pandoraplugin.sh` |
| License | Free download |
