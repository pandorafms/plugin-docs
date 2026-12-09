# Bacula monitoring plugin

*Article last updated: 2026-12-02.*

## What it does

The Bacula monitoring plugin reads the Bacula catalog and publishes the backup inventory, the stored data size and the backup job results as Pandora FMS modules. It covers clients, tapes, storage devices, jobs, files, catalog sizes and the backup jobs completed with and without errors for today, yesterday, the current month and the previous month.

The plugin is an **agent plugin**: the Pandora FMS agent runs the script, reads the module XML and updates the modules of that agent. It does not create a separate agent.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Bacula catalog on MySQL or MariaDB | `Required` | The script runs a `mysql` query against the catalog |
| The `mysql` client on the agent host | `Required` | The script executes `mysql` |
| A database user with read permission on the catalog | `Required` | The user and password are passed as arguments |
| Bacula 5/7 catalog schema | `Documented target` | The script was written in 2013 |
| Bacula 9/11/13 and PostgreSQL catalogs | `Not validated` | No release-specific validation record exists |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A Bacula catalog** on MySQL or MariaDB reachable from the agent host.
2. **The `mysql` client** on the agent host.
3. **A database user** with read permission on the catalog.
4. **The catalog database name**.
5. **The Pandora FMS agent** on the host that runs the script.

### Install the plugin

Copy `baculadir_plugin` to the Pandora FMS agent plugin directory and give it execute permission. The agent user needs access to the `mysql` client and to the Bacula catalog.

## Configure

The plugin takes three positional arguments:

```bash
baculadir_plugin <db_user> <db_password> <catalog_name>
```

Example:

```bash
baculadir_plugin bacula '<PASSWORD>' bacula
```

The script builds a single SQL query with all the counters and runs it with `mysql`. It does not read a configuration file.

Add the plugin to the agent configuration with a `module_plugin` line, or register it as a local plugin module. The script prints one `<module>` block per value.

## Verify

Run the plugin manually:

```bash
./baculadir_plugin <DB_USER> '<DB_PASSWORD>' <CATALOG>
```

A successful run prints the module blocks. If the connection fails, check the user, the password, the catalog name and the `mysql` client.

## Understand the results

The plugin creates these modules:

| Module | Meaning |
| --- | --- |
| `Bacula Dir: Clients (#)` | Number of clients in the catalog. |
| `Bacula Dir: Tapes (#)` | Number of enabled tapes. |
| `Bacula Dir: Storage devices (#)` | Number of storage devices. |
| `Bacula Dir: Jobs (#)` | Number of jobs. |
| `Bacula Dir: Files (#)` | Files from successful backup jobs still stored. |
| `Bacula Dir: Stored data size (MB)` | Data stored in tapes, in MB. |
| `Bacula Dir: Catalog index size (MB)` | Index size of the catalog. |
| `Bacula Dir: Catalog data size (MB)` | Data size of the catalog. |
| `Bacula Dir: Backup jobs wo errors today` | Successful backups today. |
| `Bacula Dir: Backup jobs w errors today` | Failed backups today. |
| `Bacula Dir: Backup jobs wo errors yesterday` | Successful backups yesterday. |
| `Bacula Dir: Backup jobs w errors yesterday` | Failed backups yesterday. |
| `Bacula Dir: Backup jobs wo errors this month` | Successful backups this month. |
| `Bacula Dir: Backup jobs w errors this month` | Failed backups this month. |
| `Bacula Dir: Backup jobs wo errors past month` | Successful backups last month. |
| `Bacula Dir: Backup jobs w errors past month` | Failed backups last month. |

The module names keep the original spelling, including `wo` and `w` for “without” and “with”.

## Operate and troubleshoot

- **No modules** — the `mysql` client is not available, the connection fails or the catalog name is wrong.
- **The numbers are zero** — the catalog has no data for the period or the date format does not match the Bacula schema.
- **The query fails after a Bacula upgrade** — the catalog schema changed. Compare the columns with the current schema.
- **The password is visible** — the script passes it on the command line. Use a dedicated read-only user and restrict access to the agent host.
- **PostgreSQL catalog** — the script uses `mysql`; a PostgreSQL catalog needs a different client and query.
- **The agent does not execute the plugin** — check the `module_plugin` line and the script permissions.

## Reference

### Command-line execution

```bash
baculadir_plugin <db_user> <db_password> <catalog_name>
```

### Catalog queries

The script reads `Client`, `Media`, `Storage`, `Job` and `information_schema.TABLES` from the Bacula catalog. The date filters use `LEFT(StartTime,10)` for days and `LEFT(StartTime,7)` for months.

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.bacula` |
| Marketplace name | Bacula monitoring |
| Package | `baculadir_plugin` |
| Type | Agent plugin, module XML |
| Executable | `baculadir_plugin` |
| License | Free download |
