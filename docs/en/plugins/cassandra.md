# Cassandra monitoring plugin

*Article last updated: 2026-12-03.*

## What it does

The Cassandra monitoring plugin checks a local Cassandra node and returns its process state, resource usage, log errors, network connections, Thrift status, cluster gossip state, key cache, command and response counters and thread pool pending tasks as Pandora FMS modules.

The plugin is an **agent plugin**: the Pandora FMS agent on the Cassandra host runs the script, reads the module XML and updates the modules of that agent. It does not create a separate agent and does not connect to Cassandra over the network.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Cassandra 2.x with `nodetool` and the Thrift service | `Documented target` | The plugin calls `nodetool statusthrift`, `nodetool gossipinfo`, `nodetool info` and `nodetool netstat` |
| `nodetool`, `ps`, `top`, `netstat` and `grep` on the agent host | `Required` | The script runs those commands |
| Cassandra log at `/var/log/cassandra/system.log` | `Required` | The error and warning modules read that file |
| Cassandra 4 and later | `Not supported` | Thrift and some `nodetool` outputs used by the plugin no longer exist |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **Cassandra installed** on the host that runs the Pandora FMS agent.
2. **`nodetool` in `PATH`** and permission to query the local node.
3. **`ps`, `top`, `netstat` and `grep`** on the agent host.
4. **The Cassandra system log** at `/var/log/cassandra/system.log`.
5. **The Pandora FMS agent** on the Cassandra host.

### Install the plugin

Copy `cassandra.sh` to the Pandora FMS agent plugin directory and give it execute permission:

```bash
chmod +x /usr/share/pandora_agent/plugins/cassandra.sh
```

## Configure

The plugin takes no arguments and does not use a configuration file. Add it to the agent configuration with a `module_plugin` line:

```text
module_plugin cassandra.sh
```

The script runs once per agent interval and prints the module XML. The paths and the node address (`localhost:7199`) are hardcoded in the script.

## Verify

Run the plugin manually on the Cassandra host:

```bash
./cassandra.sh
```

A successful run prints the module blocks. If `nodetool` cannot reach the node, the affected modules return empty or error values.

## Understand the results

The plugin creates 30 modules in these groups:

- **Process and resources:** `Cassandra_Process`, `Cassandra_CPU_Usage`, `Cassandra_Memory_Use`.
- **Logs:** `Cassandra_Error_Log_Messages`, `Cassandra_Warning_Log_Messages`.
- **Network and Thrift:** `Cassandra_Network_Connections`, `Cassandra_Thrift_Server_Status`.
- **Cluster:** `Cassandra_Cluster_Status`.
- **Cache and commands:** `Cassandra_Key_Cache_Size`, `Cassandra_Active_Commands`, `Cassandra_Pending_Commands`, `Cassandra_Completed_Commands`, `Cassandra_Active_Responses`, `Cassandra_Pending_Responses`, `Cassandra_Completed_Responses`.
- **Thread pools:** pending tasks for `ReadStage`, `RequestResponseStage`, `MutationStage`, `ReadRepairStage`, `ReplicateOnWriteStage`, `GossipStage`, `AntiEntropyStage`, `MigrationStage`, `MemoryMeter`, `MemtablePostFlusher`, `FlushWriter`, `MiscStage`, `PendingRangeCalculator`, `HintedHandoff`, `InternalResponseStage` and `commitlog_archiver`.
- **Configuration:** `Cassandra_Nodetool_Configuration`.

The plugin does not add thresholds; configure them in Pandora FMS.

## Operate and troubleshoot

- **No modules** — `nodetool` is not in `PATH`, the node is not running or the agent cannot read the Cassandra log.
- **Thrift module is empty** — Cassandra 4 removed Thrift. The module is not applicable to that version.
- **Thread pool modules are empty** — the pool name does not exist in the installed Cassandra version. The plugin uses the names of Cassandra 2.x.
- **Log modules are zero** — the log path is different or the agent cannot read `/var/log/cassandra/system.log`.
- **`netstat` modules are empty** — `netstat` is not installed or the command output has a different format.
- **The agent does not execute the plugin** — check the `module_plugin` line and the script permissions.

## Reference

### Command-line execution

```bash
cassandra.sh
```

No arguments and no configuration file.

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.cassandra` |
| Marketplace name | Cassandra monitoring |
| Package | `Cassandra_Plugin.tar.gz` |
| Type | Agent plugin, module XML |
| Executable | `cassandra.sh` |
| License | Free download |
