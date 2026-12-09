# RavenDB monitoring plugin

*Article last updated: 2026-12-03.*

## What it does

The RavenDB monitoring plugin checks a local RavenDB server on Windows and returns the server process state, PID, memory and CPU usage, sessions, database count and size, uptime, request counters and per-database document, request and concurrency metrics as Pandora FMS modules.

The plugin is an **agent plugin**: the Pandora FMS Windows agent runs the VBS script, reads the module XML and updates the modules of that agent. It does not create a separate agent.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| RavenDB 2.5 on Windows | `Documented target` | The plugin uses the RavenDB 2.5 build path and Windows process commands |
| Windows `tasklist`, `wmic` and `find` | `Required` | The script runs those commands |
| RavenDB installed at `C:\RavenDB-Build-2874` | `Required` | The script uses that fixed path |
| RavenDB 5/6 and Linux | `Not supported` | The script is Windows-specific and uses the RavenDB 2.5 layout |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **RavenDB 2.5 on Windows** at `C:\RavenDB-Build-2874`.
2. **The Windows commands** used by the script (`tasklist`, `wmic`, `find`).
3. **The Pandora FMS Windows agent** on the RavenDB host.
4. **Permission to read the process information** of the RavenDB server.

### Install the plugin

Copy `RavenDB_Plugin.vbs` to the Pandora FMS agent plugin directory, for example `C:\Program Files\Pandora_Agent\util\`.

## Configure

The script takes no arguments. Add it to the Windows agent configuration with a `module_plugin` line that runs it with `cscript`:

```text
module_plugin cscript //nologo "C:\Program Files\Pandora_Agent\util\RavenDB_Plugin.vbs"
```

The script runs once per agent interval and prints the module XML. The RavenDB path and the process names are hardcoded.

## Verify

Run the script manually from a Windows terminal:

```text
cscript //nologo "C:\Program Files\Pandora_Agent\util\RavenDB_Plugin.vbs"
```

A successful run prints the module blocks. If RavenDB is not running, the process modules report the stopped state.

## Understand the results

The plugin creates these modules:

- **Server process:** `RavenDB_Server_Process_Running`, `RavenDB_Server_Process_PID`, `RavenDB_Server_Process_Memory_Usage`, `RavenDB_Server_Process_CPU_Usage_Percentage`.
- **Sessions:** `RavenDB_Server_Process_Sessions`, `RavenDB_Server_Process_Session_Name`.
- **Databases:** `RavenDB_Database_Number`, `RavenDB_Databases_Size`.
- **Server activity:** `RavenDB_Uptime`, `RavenDB_Requests`.
- **Per database:** `<database>_Documents`, `<database>_Requests_Per_Second`, `<database>_Concurrent_Requests`.

The plugin does not add thresholds; configure them in Pandora FMS.

## Operate and troubleshoot

- **No modules** — the script path is wrong or the agent cannot run `cscript`.
- **Process modules report stopped** — RavenDB is not running or the process name does not match the installed version.
- **No per-database modules** — the RavenDB 2.5 build path or the database name has changed.
- **`wmic` or `tasklist` not found** — the Windows environment does not provide the expected commands.
- **The agent does not execute the plugin** — check the `module_plugin` line and the script permissions.

## Reference

### Command-line execution

```text
cscript //nologo RavenDB_Plugin.vbs
```

No arguments and no configuration file.

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.ravendb` |
| Marketplace name | RavenDB monitoring |
| Package | `RavenDB_Plugin.rar` |
| Type | Agent plugin, module XML |
| Executable | `RavenDB_Plugin.vbs` |
| License | Free download |
