# JBoss monitoring plugin

*Article last updated: 2026-12-02.*

## What it does

The JBoss monitoring plugin reads a JBoss EAP or WildFly instance through its management API and creates one main Pandora FMS agent plus one child agent per deployment, datasource and EJB thread pool. The main agent carries the JVM memory and the resource counts; the child agents carry the detailed metrics of each resource.

The plugin is a **standalone agent generator**. It runs on a host that can reach the JBoss management interface and delivers the agents through Tentacle or a local data folder. Nothing is installed on the JBoss server.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| JBoss EAP or WildFly with the management interface reachable | `Required` | The plugin connects to the management API |
| A management user with read permission on runtime resources | `Required` | The plugin reads memory, deployments, datasources and thread pools |
| Python 3 and the bundled `pyjboss` library | `Required` when running from source | The plugin imports `pyjboss` and `pandoraPlugintools` |
| Network access to the management port (`9990` by default) | `Required` | The plugin connects from the host where it runs |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A JBoss EAP or WildFly instance** with the management interface enabled.
2. **A management user** that can read the runtime resources.
3. **Python 3**, `pyjboss` and `pandoraPlugintools` on the plugin host.
4. **A destination for the agents**: Tentacle or a local data folder.
5. **Network access** to the management port.

### Install the plugin

Copy the `pandora_jboss` executable (or `pandora_jboss.py` and its `lib/` folder) to the host that will run it. The packaged version includes Python and the `pyjboss` library; the source version needs the dependencies installed.

## Configure

Run the plugin with the management address and credentials:

```bash
./pandora_jboss --host <JBOSS_HOST> --user <USER> --password <PASSWORD>
```

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `-i`, `--host` | Yes | — | JBoss host controller address. |
| `-u`, `--user` | Yes | — | Management user. |
| `-p`, `--password` | Yes | — | Management password. |
| `--scan_deployments` | No | `1` | `1` scans deployments. |
| `--scan_datasources` | No | `1` | `1` scans datasources. |
| `--scan_threadpools` | No | `1` | `1` scans EJB thread pools. |
| `--agent_name` | No | `WildFly` | Base agent name. |
| `--module_prefix` | No | `WildFly` | Module name prefix. |
| `--interval` | No | `300` | Agent interval in seconds. |
| `--temporal` | No | `/tmp` | Temporary folder. |
| `--data_dir` | No | `/var/spool/pandora/data_in/` | Data folder. |
| `--group` | No | Empty | Agent group. |
| `--transfer_mode` | No | `tentacle` | `tentacle` or `local`. |
| `--tentacle_client` | No | `tentacle_client` | Tentacle client path. |
| `--tentacle_opts` | No | Empty | Extra Tentacle options. |
| `--tentacle_port` | No | `41121` | Tentacle port. |
| `--tentacle_address` | No | `127.0.0.1` | Tentacle address. |
| `--log` | No | `0` | `1` enables the plugin log. |

### Agents created

- **Main agent:** `<agent_name>`, with heap and non-heap memory, datasource count and list, deployment count and list, and thread pool count and list.
- **Deployment agents:** `<agent_name>.<deployment>`, with the Undertow deployment metrics.
- **Datasource agents:** `<agent_name>.<datasource>`, with the datasource pool metrics.
- **Thread pool agents:** `<agent_name>.<threadpool>`, with the EJB thread pool metrics.

The child agent names use the MD5 of the alias as the agent name and the alias as the display name, following the same pattern as the other Pandora FMS agent generators.

## Verify

Run the plugin with a test agent name and a local data folder:

```bash
./pandora_jboss --host <JBOSS_HOST> --user <USER> --password '<PASSWORD>' \
  --agent_name JBoss_Test --transfer_mode local --data_dir /tmp/jboss_test
ls -l /tmp/jboss_test
```

A successful run writes the agent documents and prints the result. Check that the main agent and the child agents appear in Pandora FMS after the data folder is processed.

## Understand the results

- **Main agent:** JVM heap and non-heap memory in MB, plus the counts and lists of datasources, deployments and thread pools.
- **Deployment agents:** the metrics returned by the Undertow deployment information.
- **Datasource agents:** the metrics returned by the datasource pool information.
- **Thread pool agents:** the metrics returned by the EJB thread pool information.
- **Module names:** `<module_prefix>.<metric>`; the prefix is set with `--module_prefix`.
- **No thresholds or units beyond the memory modules:** configure them in Pandora FMS.

The exact child metrics depend on the JBoss or WildFly version and on the resources deployed.

## Operate and troubleshoot

- **Connection refused or 401** — the management interface is not reachable, the port is wrong or the user cannot authenticate.
- **No deployments or datasources** — the scan is disabled, the resource does not exist or the user cannot read it.
- **The main agent appears but the child agents do not** — the scan is disabled or the resource list is empty.
- **`No module named pyjboss`** — use the packaged binary or install the bundled library.
- **Tentacle delivery fails** — check `--tentacle_address`, `--tentacle_port` and `--tentacle_client`.
- **The main agent name is not the expected one** — the name is set with `--agent_name`; the alias is the same value.

## Reference

### Command-line options

| Option | Description |
| --- | --- |
| `-i`, `--host` | JBoss host controller. |
| `-u`, `--user` | Management user. |
| `-p`, `--password` | Management password. |
| `--scan_deployments` | Scan deployments. |
| `--scan_datasources` | Scan datasources. |
| `--scan_threadpools` | Scan EJB thread pools. |
| `--agent_name` | Base agent name. |
| `--module_prefix` | Module prefix. |
| `--interval` | Agent interval. |
| `--temporal` | Temporary folder. |
| `--data_dir` | Data folder. |
| `--group` | Agent group. |
| `--transfer_mode` | `tentacle` or `local`. |
| `--tentacle_client` | Tentacle client. |
| `--tentacle_opts` | Tentacle options. |
| `--tentacle_port` | Tentacle port. |
| `--tentacle_address` | Tentacle address. |
| `--log` | Enable the log. |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.jboss` |
| Marketplace name | JBoss monitoring |
| Package | `pandora_jboss` |
| Type | Standalone plugin, agent generator |
| Executable | `pandora_jboss` |
| License | Free download |
