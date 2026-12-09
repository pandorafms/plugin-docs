# HBase monitoring plugin

*Article last updated: 2026-12-03.*

## What it does

The HBase monitoring plugin checks a local HBase installation and returns the process state, CPU and memory usage, network connections, version, region server state, tables, cache hit ratio, compaction and flush queues, memstore size and read and write request counters as Pandora FMS modules.

The plugin is an **agent plugin**: the Pandora FMS agent on the HBase host runs the script, reads the module XML and updates the modules of that agent.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| HBase 0.98 with the local HBase shell and `jps` | `Documented target` | The plugin reads the local HBase process and shell output |
| `ps`, `netstat`, `grep`, `awk` and the HBase scripts on the agent host | `Required` | The plugin runs those commands |
| HBase installed in the agent user environment | `Required` | The commands must resolve the local installation |
| HBase 2.x/3.x | `Not validated` | The plugin was written for HBase 0.98 |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **HBase installed** on the host that runs the Pandora FMS agent.
2. **`ps`, `netstat`, `grep`, `awk` and the HBase shell** in the agent environment.
3. **The Pandora FMS agent** on the HBase host.

### Install the plugin

Copy `hbase_plugin.pl` to the Pandora FMS agent plugin directory and give it execute permission:

```bash
chmod +x /usr/share/pandora_agent/plugins/hbase_plugin.pl
```

## Configure

The plugin takes no arguments. Add it to the agent configuration with a `module_plugin` line:

```text
module_plugin hbase_plugin.pl
```

The plugin runs once per agent interval and prints the module XML.

## Verify

Run the plugin manually on the HBase host:

```bash
./hbase_plugin.pl
```

A successful run prints the module blocks. If HBase is not running, the plugin returns the `HBase Alive` module in critical state and stops.

## Understand the results

The plugin creates these modules:

- **Availability:** `HBase Alive`.
- **Resources:** `HBase CPU Usage`, `HBase Memory Usage`, `HBase Heap Memory Used`, `HBase Time in CPU`.
- **Process and connections:** `HBase Process State`, `HBase Connections`.
- **Version and tables:** `HBase Version`, `HBase Tables`.
- **Logs:** `HBase Log Warning Messages`.
- **Region servers:** `HBase/Region Servers Online`, `HBase/Region Server Number of Online Regions`, `HBase/Region Server Cache Hit Ratio`, `HBase/Region Server Compaction Queue Time`, `HBase/Region Server Flush Queue Size`, `HBase/Region Server Memstore Size`, `HBase/Region Server Read Request Count`, `HBase/Region Server Write Request Count`, `HBase/RegionServer Request per Second`.

The plugin does not add thresholds; configure them in Pandora FMS.

## Operate and troubleshoot

- **`HBase Alive` is critical** — HBase is not running. Start it and run the plugin again.
- **No modules after the alive check** — the HBase shell or `jps` is not in `PATH` for the agent user.
- **Version or region modules are empty** — the HBase 0.98 shell output has changed in the installed version.
- **Connection count is zero** — `netstat` is not installed or the port `2181` is not used by the local installation.
- **The agent does not execute the plugin** — check the `module_plugin` line and the script permissions.

## Reference

### Command-line execution

```bash
hbase_plugin.pl
```

No arguments and no configuration file.

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.hbase` |
| Marketplace name | HBase monitoring |
| Package | `hbase_plugin.tar.gz` |
| Type | Agent plugin, module XML |
| Executable | `hbase_plugin.pl` |
| License | Free download |
