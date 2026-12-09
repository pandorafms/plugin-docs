# Alfresco monitoring plugin

*Article last updated: 2026-12-02.*

## What it does

The Alfresco monitoring plugin reads an Alfresco repository through JMX and returns one Pandora FMS module per configured attribute. It covers JVM memory, system load, thread count, authority users and groups, connection pool, repository sessions, runtime memory and content store sizes.

The plugin is an **agent plugin**: the Pandora FMS agent on the Alfresco host runs the Java check, reads the module XML and updates the modules of that agent. The JMX endpoint can be local or remote.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Alfresco with the JMX RMI interface enabled | `Required` | The check connects to the `service:jmx:rmi:///jndi/rmi://...` URL |
| Java on the host that runs the agent | `Required` | The plugin is a JAR executed with `java -jar` |
| A JMX user and password with read access | `Required` | The configuration lines include credentials |
| `check_alfresco.jar` | `Packaged as-is` | The JAR was built in 2016 and is migrated without changes |
| Current Alfresco versions | `Not validated` | No release-specific validation record exists |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **Java** on the host that runs the Pandora FMS agent.
2. **Alfresco with JMX RMI enabled** and reachable from the agent host.
3. **A JMX user and password** with read access.
4. **`check_alfresco.jar` and `pandora_alfresco.conf`** on the agent host.
5. **The Pandora FMS agent** installed on the Alfresco host.

### Install the plugin

Copy `check_alfresco.jar` and `pandora_alfresco.conf` to the agent plugin directory and give the agent user permission to read them. The JAR is executed by the agent; no installation inside Alfresco is required.

## Configure

The plugin runs with the configuration file:

```bash
java -jar check_alfresco.jar -P pandora_alfresco.conf
```

Each non-comment line defines one module:

```text
name;type;description;url;username;password;object_name;attribute_name;attribute_key;min_warning;max_warning;min_critical;max_critical;group;interval
```

Example:

```text
check_alfresco_HeapMemoryUsage_Used;generic_data;Heap used;service:jmx:rmi:///jndi/rmi://'$HOSTADDRESS$':'$ARG1$'/alfresco/jmxrmi;username;password;java.lang:type=Memory;HeapMemoryUsage;used;0;0;0;0;alfresco;1
check_alfresco_SystemLoadAverage;generic_data;System load;service:jmx:rmi:///jndi/rmi://'$HOSTADDRESS$':'$ARG1$'/alfresco/jmxrmi;username;password;java.lang:type=OperatingSystem;SystemLoadAverage;null;0;0;0;0;alfresco;1
check_alfresco_ThreadCount;generic_data;Threads;service:jmx:rmi:///jndi/rmi://'$HOSTADDRESS$':'$ARG1$'/alfresco/jmxrmi;username;password;java.lang:type=Threading;ThreadCount;null;0;0;0;0;alfresco;1
```

| Field | Description |
| --- | --- |
| `name` | Module name. |
| `type` | Module type, usually `generic_data`. |
| `description` | Module description. |
| `url` | JMX service URL. |
| `username` | JMX user. |
| `password` | JMX password. |
| `object_name` | JMX object name. |
| `attribute_name` | JMX attribute. |
| `attribute_key` | Key inside a composite attribute, or `null`. |
| `min_warning` / `max_warning` | Warning thresholds. |
| `min_critical` / `max_critical` | Critical thresholds. |
| `group` | Module group. |
| `interval` | Module interval. |

The default file includes the JVM, authority, connection pool, repository, runtime and content store metrics. Replace `$HOSTADDRESS$` and `$ARG1$` with the values that the agent provides, or with fixed values.

## Verify

Run the check manually:

```bash
java -jar check_alfresco.jar -P pandora_alfresco.conf
```

A successful run prints one `<module>` block per line. If a line fails, the module is skipped or returned with an error; check the JMX URL, the credentials and the object name.

## Understand the results

- **Module name:** the first field of the configuration line.
- **Value:** the JMX attribute value, or the value of the composite key when `attribute_key` is set.
- **Type:** the second field, usually `generic_data`.
- **Thresholds and group:** the last fields of the line.
- **No automatic discovery:** every module comes from a configuration line.

The default file covers JVM heap usage, system load, thread count, authority users and groups, connection pool active connections, Hibernate connect count, repository sessions and users, runtime memory, and content and audit store sizes.

## Operate and troubleshoot

- **No modules** — Java is not available, the JAR is not readable or the configuration file path is wrong.
- **Connection refused** — JMX RMI is not enabled or the URL is wrong.
- **Authentication failed** — the JMX user or password is wrong.
- **A line returns no module** — the object name, the attribute or the key does not exist in the Alfresco version.
- **`Unsupported major.minor version`** — the JAR was compiled for an older Java runtime. This is a known limitation of the packaged version.
- **The agent does not execute the plugin** — check the `module_plugin` line and the agent user permissions.

## Reference

### Configuration line

```text
name;type;description;url;username;password;object_name;attribute_name;attribute_key;min_warning;max_warning;min_critical;max_critical;group;interval
```

### Default JMX objects

| Object | Attribute | Key |
| --- | --- | --- |
| `java.lang:type=Memory` | `HeapMemoryUsage` | `used` |
| `java.lang:type=OperatingSystem` | `SystemLoadAverage` | `null` |
| `java.lang:type=Threading` | `ThreadCount` | `null` |
| `Alfresco:Name=Authority` | `NumberOfUsers` | `null` |
| `Alfresco:Name=Authority` | `NumberOfGroups` | `null` |
| `Alfresco:Name=ConnectionPool` | `NumActive` | `null` |
| `Alfresco:Name=Hibernate` | `ConnectCount` | `null` |
| `Alfresco:Name=RepoServerMgmt` | `TicketCountAll`, `UserCountAll` | `null` |
| `Alfresco:Name=Runtime` | `TotalMemory`, `FreeMemory`, `MaxMemory` | `null` |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.alfresco` |
| Marketplace name | Alfresco monitoring |
| Package | `Pandora_alfresco.zip` |
| Type | Agent plugin, module XML |
| Executable | `check_alfresco.jar` |
| License | Free download |
