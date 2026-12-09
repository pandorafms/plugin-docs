# Squid clients monitoring plugin

*Article last updated: 2026-12-03.*

## What it does

The Squid clients monitoring plugin reads a Squid access log and returns the number of accesses per client IP and the total number of accesses since the previous run. It keeps an index file to avoid counting the same log lines twice.

The plugin is an **agent plugin**: the Pandora FMS agent on the Squid host runs the script, reads the module XML and updates the modules of that agent. It does not query Squid over a management socket; it parses the access log.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Squid access log with the client IP in the third field | `Required` | The script counts the values of `$data[2]` |
| Perl on the agent host | `Required` | The plugin is a Perl script |
| Read permission on the access log and `/tmp` | `Required` | The script reads the log and writes the index file |
| Squid 3/4/5/6 | `Not validated` | The script only depends on the log format; no version-specific test record exists |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A Squid access log** on the host that runs the Pandora FMS agent.
2. **Perl** on the agent host.
3. **Read permission** on the access log for the agent user.
4. **Write permission** on `/tmp` for the index file.

### Install the plugin

Copy `squid_clients.pl` (or the packaged `squid_clients` binary) to the Pandora FMS agent plugin directory and give it execute permission.

## Configure

The plugin takes the access log as its first argument and two optional arguments:

```bash
./squid_clients.pl <access_log> [n] [idx_file]
```

| Argument | Required | Description |
| --- | --- | --- |
| `access_log` | Yes | Path to the Squid access log. |
| `n` | No | Show only the top `n` client sources. `0` or omitted shows all. |
| `idx_file` | No | Index file path. Default: `/tmp/<log_name>.idx`. |

Add the plugin to the agent configuration with a `module_plugin` line:

```text
module_plugin squid_clients.pl /var/log/squid/access.log 10
```

The script reads only the lines added since the last run. The index stores the file position, the inode and the size; when the log is rotated, the index is reset.

## Verify

Run the plugin manually:

```bash
./squid_clients.pl /var/log/squid/access.log 10
```

A successful run prints one `<module>` block per client and a final `Total accesses` block. The first run creates the index and counts the whole log; subsequent runs count only new lines.

## Understand the results

- **`Top 1 access`, `Top 2 access`, …** — `generic_data` modules with the number of accesses from each client IP. The description contains the client IP.
- **`Total accesses`** — `generic_data` module with the total number of new log lines processed in the run.
- **Module names** are positional (`Top 1`, `Top 2`, …); the client IP is in the description, not in the module name.
- **No thresholds** — configure them in Pandora FMS.

The client IP is the third whitespace-separated field of each log line. A log format that does not put the client IP in that position produces wrong counts.

## Operate and troubleshoot

- **`Usage` message** — the access log argument is missing or the file does not exist.
- **`Cannot create the index file`** — `/tmp` is not writable by the agent user.
- **The counts are zero** — the log has no new lines or the client IP is not in the third field.
- **The counts are duplicated** — the index file was deleted or the log was rotated without a new index.
- **The agent does not execute the plugin** — check the `module_plugin` line and the script permissions.
- **The module names change between runs** — the top order depends on the counts. Use the description or a custom parser if you need stable names.

## Reference

### Command-line execution

```bash
squid_clients.pl <access_log> [n] [idx_file]
```

### Index file

| Item | Value |
| --- | --- |
| Default path | `/tmp/<log_name>.idx` |
| Contents | Position, inode and size of the processed log |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.squid` |
| Marketplace name | Squid clients monitoring |
| Package | `squid_clients_linux.zip` |
| Type | Agent plugin, module XML |
| Executable | `squid_clients` |
| License | Free download |
