# OpenNebula monitoring plugin

*Article last updated: 2026-12-02.*

## What it does

The OpenNebula monitoring plugin reads the clusters, hosts, datastores and virtual machines of an OpenNebula cloud through the OpenNebula CLI. It creates one Pandora FMS agent per object and publishes the state and capacity of each one.

The plugin is a **server-side agent generator**. It runs on a host with the OpenNebula CLI configured and delivers the agents through Tentacle or a local data folder. It can run the CLI locally or through a `pre_cmd` such as an SSH connection to the OpenNebula front-end.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| OpenNebula with `onecluster`, `onehost`, `onedatastore` and `onevm` available | `Required` | The plugin runs those commands |
| A user that can list the cloud objects | `Required` | The CLI must return the XML output |
| Perl `XML::Simple` and `PandoraFMS::PluginTools` | `Required` | The plugin imports those modules |
| OpenNebula 4/5 (2017 CLI output) | `Documented target` | The plugin was written for the 2017 XML output |
| OpenNebula 6/7 | `Not validated` | No release-specific validation record exists |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **The OpenNebula CLI** on the plugin host, or a `pre_cmd` that reaches the front-end.
2. **A user with permission** to list clusters, hosts, datastores and VMs.
3. **Perl, `XML::Simple` and `PandoraFMS::PluginTools`**.
4. **A destination for the agents**: Tentacle or a local data folder.
5. **SSH keys** when `pre_cmd` is used.

### Install the plugin

Copy `pandora_opennebula.pl` and `pandora_opennebula.conf` to the plugin host. Install the Perl dependencies and make sure the `one*` commands work for the plugin user.

## Configure

The plugin takes the configuration file as its only argument:

```bash
./pandora_opennebula.pl pandora_opennebula.conf
```

The main keys are:

| Key | Description |
| --- | --- |
| `mode` | `tentacle` or local delivery. |
| `tentacle_ip`, `tentacle_port` | Tentacle destination. |
| `tentacle_client`, `tentacle_opts` | Tentacle client and options. |
| `local_folder` | Folder for local delivery. |
| `temp` | Temporary folder. |
| `pre_cmd` | Command executed before each `one*` invocation, for example `ssh root@frontend`. |
| `agent_interval` | Agent interval. |
| `agent_group` | Agent group. |
| `MODULE_GROUP`, `MODULE_INTERVAL`, `MODULE_TAGS` | Module defaults. |
| `cluster_agent_header`, `host_agent_header`, `storage_agent_header`, `vm_agent_header` | Prefixes for the agent names. |
| `cluster_monitoring`, `host_monitoring`, `storage_monitoring`, `vm_monitoring` | Enable or disable each object type. |
| `RENAME <source> TO <target>` | Rename an object before publishing. |
| `REJECT <object>` | Exclude an object. |

Example:

```ini
mode=tentacle
tentacle_ip=<PANDORA_SERVER>
tentacle_port=41121
agent_interval=300
agent_group=OpenNebula
cluster_agent_header=ON_Cluster_
storage_agent_header=ON_DS_
cluster_monitoring=1
host_monitoring=1
storage_monitoring=1
vm_monitoring=1
```

## Verify

Run the plugin manually and check the generated agents:

```bash
./pandora_opennebula.pl pandora_opennebula.conf
```

To confirm the CLI output before running the plugin:

```bash
onecluster list -x
onehost list -x
onedatastore list -x
onevm list -k -x
```

## Understand the results

- **Cluster agents:** `ON_Cluster_<cluster>`, with reserved memory and CPU.
- **Host agents:** the host name, with state, zombies, error, available memory, available CPU, available disk and running VMs.
- **Datastore agents:** `ON_DS_<datastore>`, with disk free percentage.
- **VM agents:** the VM name, with state, network TX and RX, assigned memory, assigned CPU and time running. The host agent is the parent.

The exact module set depends on the object type and the fields returned by the OpenNebula CLI. The plugin does not add thresholds; configure them in Pandora FMS.

## Operate and troubleshoot

- **No agents** — the `one*` commands fail, the user cannot list the objects or the `pre_cmd` cannot reach the front-end.
- **Only some object types appear** — the corresponding `*_monitoring` key is disabled.
- **A datastore or host is missing** — the object was rejected or the XML output does not contain it.
- **The agent names are not the expected ones** — check the `*_agent_header` keys and the `RENAME` rules.
- **Tentacle delivery fails** — check `tentacle_ip`, `tentacle_port` and the `tentacle_client` path.
- **OpenNebula 6/7 output differs** — compare the XML fields and adjust the parsing.

## Reference

### Configuration keys

| Key | Description |
| --- | --- |
| `mode` | Delivery mode. |
| `tentacle_ip`, `tentacle_port` | Tentacle destination. |
| `tentacle_client`, `tentacle_opts` | Tentacle client and options. |
| `local_folder` | Local delivery folder. |
| `temp` | Temporary folder. |
| `pre_cmd` | Command before each CLI call. |
| `agent_interval` | Agent interval. |
| `agent_group` | Agent group. |
| `MODULE_GROUP`, `MODULE_INTERVAL`, `MODULE_TAGS` | Module defaults. |
| `cluster_agent_header`, `host_agent_header`, `storage_agent_header`, `vm_agent_header` | Agent name prefixes. |
| `cluster_monitoring`, `host_monitoring`, `storage_monitoring`, `vm_monitoring` | Object type switches. |
| `RENAME`, `REJECT` | Object filters. |

### Commands executed

| Command | Objects |
| --- | --- |
| `onecluster list -x` | Clusters |
| `onehost list -x` | Hosts |
| `onedatastore list -x` | Datastores |
| `onevm list -k -x` | Virtual machines |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.opennebula` |
| Marketplace name | OpenNebula monitoring |
| Package | `pandora_opennebula_linux.zip` |
| Type | Server-side plugin, agent generator |
| Executable | `pandora_opennebula` |
| License | Free download |
