# Hadoop monitoring plugin

*Article last updated: 2026-12-02.*

## What it does

The Hadoop monitoring plugin reads the NameNode and DataNode JMX endpoints of a Hadoop cluster and creates one Pandora FMS agent for the NameNode and one child agent per DataNode. The metrics are the MBeans and attributes selected in the configuration file: JVM, RPC, filesystem, blocks, capacity and node state.

The plugin is a **server-side agent generator**. It runs on a host that can reach the Hadoop JMX endpoints and delivers the agents through Tentacle or a local data folder. Nothing is installed on the Hadoop nodes.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Hadoop NameNode and DataNodes with the JMX endpoint enabled | `Required` | The plugin requests `http://<host>:<port>/jmx` |
| Hadoop 2 with NameNode port `50070` | `Documented target` | The sample configuration uses `port;50070` |
| Hadoop 3 with NameNode port `9870` | `Review required` | Change `port` in the configuration; the sample targets Hadoop 2 |
| Kerberos or HTTPS on the JMX endpoint | `Not supported` | The plugin has no authentication or TLS options |
| Perl `LWP::UserAgent`, `JSON` and `PandoraFMS::PluginTools` | `Required` | The plugin imports those modules |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A Hadoop cluster** with the NameNode and DataNode JMX endpoints reachable from the plugin host.
2. **The NameNode JMX port**: `50070` on Hadoop 2, `9870` on Hadoop 3 by default.
3. **The Perl modules** listed above on the plugin host.
4. **A destination for the agents**: Tentacle or a local data folder.
5. **Network access** from the plugin host to every DataNode JMX port.

### Install the plugin

Copy `hadoop_monitor.pl`, `hadoop_monitor.conf` and `hadoop_description` to the plugin host. Install the Perl dependencies and make sure the `PandoraFMS::PluginTools` library is available. The `desc_file` key must point to the `hadoop_description` file.

## Configure

The plugin takes the configuration file as its only argument:

```bash
./hadoop_monitor.pl hadoop_monitor.conf
```

The file has three parts:

```ini
[configuration]
host;192.168.10.220
port;50070
logfile;/tmp/hadoop_monitor.log
temp;/tmp/
mode;tentacle
tentacle_ip;127.0.0.1
tentacle_port;41121
desc_file;/usr/share/pandora_server/util/plugin/hadoop_description

[namenode_metrics]
name;Hadoop:service=NameNode,name=JvmMetrics
metrics;MemNonHeapUsedM MemHeapUsedM ThreadsRunnable GcCount

[datanodes_metrics]
name;Hadoop:service=DataNode,name=JvmMetrics
metrics;MemNonHeapUsedM MemHeapUsedM ThreadsRunnable
```

| Key | Required | Description |
| --- | --- | --- |
| `host` | Yes | NameNode address. |
| `port` | Yes | NameNode JMX port. |
| `logfile` | Yes | Plugin log file. |
| `temp` | No | Temporary folder for the agent documents. |
| `mode` | Yes | `tentacle` or a local delivery mode. |
| `tentacle_ip` | With Tentacle | Pandora FMS server address. |
| `tentacle_port` | No | Tentacle port, default `41121`. |
| `desc_file` | Yes | Metric description file. |
| `[namenode_metrics]` | Yes | `name;` and `metrics;` pairs for the NameNode. |
| `[datanodes_metrics]` | Yes | `name;` and `metrics;` pairs for the DataNodes. |

Each `name;` line is a JMX MBean name and each `metrics;` line is the list of attributes to read from it. The plugin reads the same metric lists for every DataNode.

## Verify

Run the plugin manually:

```bash
./hadoop_monitor.pl hadoop_monitor.conf
```

Check that the NameNode agent and the DataNode child agents appear in Pandora FMS. To confirm the JMX endpoint before running the plugin:

```bash
curl -s http://<NAMENODE>:50070/jmx | head
curl -s http://<DATANODE>:50075/jmx | head
```

The DataNode JMX port is `50075` on Hadoop 2 and `9864` on Hadoop 3 by default.

## Understand the results

- **NameNode agent:** the agent name is the NameNode host name. It contains the metrics selected in `[namenode_metrics]`.
- **DataNode agents:** one child agent per live DataNode, with the NameNode agent as parent. The name is the DataNode name reported by the NameNode.
- **Module names:** the attribute name exactly as it appears in the JMX response. The description comes from `hadoop_description` when the name is listed there.
- **Metric types:** the plugin uses `generic_data` for numeric fields and `generic_data_string` for text fields.
- **No thresholds or units:** configure them in Pandora FMS.

The sample configuration covers the usual NameNode groups: JVM, RetryCache, NameNodeActivity, OperatingSystem, NameNodeInfo, RpcActivityForPort9000, FSNamesystemState and UgiMetrics. The DataNode sample covers JVM, OperatingSystem, DataNodeActivity and DataNodeInfo.

## Operate and troubleshoot

- **The NameNode agent is not created** — check `host`, `port`, the JMX URL and the `logfile`. The plugin logs the connection error there.
- **A DataNode agent is missing** — the DataNode JMX endpoint is not reachable, or the NameNode did not report it as live. Check the DataNode port and firewall.
- **Some modules are missing** — the MBean or attribute name does not exist in the Hadoop version. Compare the names with the output of `/jmx`.
- **`Can't locate JSON.pm` or `LWP/UserAgent.pm`** — install the Perl modules on the plugin host.
- **Tentacle delivery fails** — check `tentacle_ip`, `tentacle_port` and the `tentacle_client` path.
- **Hadoop 3 returns no data** — change `port` to `9870` and review the MBean names, which can differ from Hadoop 2.
- **Kerberos is enabled** — the plugin cannot authenticate. Use an unauthenticated JMX endpoint or adapt the plugin.

## Reference

### Configuration keys

| Key | Description |
| --- | --- |
| `host` | NameNode address. |
| `port` | NameNode JMX port. |
| `logfile` | Log file. |
| `temp` | Temporary folder. |
| `mode` | Delivery mode. |
| `tentacle_ip` | Tentacle address. |
| `tentacle_port` | Tentacle port. |
| `desc_file` | Metric description file. |

### Default ports

| Service | Hadoop 2 | Hadoop 3 |
| --- | --- | --- |
| NameNode JMX | `50070` | `9870` |
| DataNode JMX | `50075` | `9864` |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.hadoop` |
| Marketplace name | Hadoop monitoring |
| Package | `Hadoop.zip` |
| Type | Server-side plugin, agent generator |
| Executable | `hadoop_monitor` |
| License | Free download |
