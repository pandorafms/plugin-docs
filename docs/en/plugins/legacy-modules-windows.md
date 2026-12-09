# Legacy modules for Windows

*Article last updated: 2026-12-03.*

## What it does

The Legacy modules for Windows collection packages 16 module definitions from the old Pandora FMS Library that use the `module_begin…module_end` format. It contains the MS Cluster group check and the Lotus Domino service, process, data folder and TSM scheduler checks.

This is a **collection of module definitions**, not a plugin. It does not install an agent or a binary: each block is imported into the Pandora FMS Windows agent configuration or created as a module in the console.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Pandora FMS Windows agent on the monitored host | `Required` | The definitions are executed by the agent |
| MS Cluster and Lotus Domino services and processes | `Required` for the specific modules | The modules check those services and processes |
| Windows `tasklist`, `wmic` or the agent service/process modules | `Required` | The definitions use the agent module fields |
| Windows Server versions | `Not validated` | The definitions were migrated from the 2017 Library |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A Pandora FMS Windows agent** on the monitored host.
2. **The services and processes** referenced by the modules: MS Cluster, Lotus Domino, PGPserv, slapd, nhttp, nrouter, nsmtp, nldap, namgr, npop3, diiop, nserver and TSM_Scheduler.
3. **Permission to read the services and the data folder** used by the modules.

## Configure

Copy the blocks from `windows.txt` into the Windows agent configuration file, or create the modules in the console with the same fields.

Recommended module groups:

| Group | Modules |
| --- | --- |
| `Legacy Windows MS Cluster` | `Group Online` |
| `Legacy Windows Lotus Domino` | `LotusDominoServer`, `nhttp.exe`, `nrouter.exe`, `nsmtp.exe`, `nldap.exe`, `namgr.exe`, `npop3.exe`, `diiop`, `TSM_Scheduler` |
| `Legacy Windows Lotus Processes` | `Proc PGPserv`, `nserver.exe` |
| `Legacy Windows Lotus Security` | `Service PGPserv`, `slapd-ssg0x116`, `slapd-duct` |
| `Legacy Windows Lotus Storage` | `FileDirSize` |

The modules are migrated as-is. Review the commands, service names and paths before enabling them.

## Verify

Run each module manually from the agent or create it disabled first, then enable it and check the first value. The service and process modules return `1` when the service or process is running and `0` when it is not.

## Understand the results

- **MS Cluster:** `Group Online`, `generic_data`, counts the cluster groups that are not online.
- **Lotus Domino service:** `LotusDominoServer`, `generic_proc`, checks the Domino service.
- **Lotus Domino services:** `nhttp.exe`, `nrouter.exe`, `nsmtp.exe`, `nldap.exe`, `namgr.exe`, `npop3.exe`, `diiop` and `TSM_Scheduler`, all `generic_proc`.
- **Lotus processes:** `Proc PGPserv` and `nserver.exe`, both `generic_proc`.
- **Security services:** `Service PGPserv`, `slapd-ssg0x116` and `slapd-duct`, all `generic_proc`.
- **Storage:** `FileDirSize`, `generic_data`, size of `i:LotusDominoData2`.

The exact value depends on the service or process state and on the command output.

## Operate and troubleshoot

- **A service module is always critical** — the service name is different on the host or the service is stopped.
- **The process modules are always critical** — the process name includes `.exe` or the process runs under another account.
- **`FileDirSize` returns nothing** — the path `i:LotusDominoData2` does not exist. Change it in the module command.
- **`Group Online` returns no data** — the `module_exec` line contains a placeholder (`<cluster group>`) and must be completed with the cluster command.
- **The remote TCP checks are missing** — the Library describes port 45103 and port 25 checks as remote network modules, without a `module_begin` block, so they are not in this collection.

## Reference

### Modules

| Module | Type | Check |
| --- | --- | --- |
| `Group Online` | `generic_data` | MS Cluster group state |
| `LotusDominoServer` | `generic_proc` | Lotus Domino service |
| `FileDirSize` | `generic_data` | Lotus Domino data folder size |
| `Proc PGPserv` | `generic_proc` | PGPserv process |
| `Service PGPserv` | `generic_proc` | PGPserv service |
| `slapd-ssg0x116` | `generic_proc` | slapd-ssg0x116 service |
| `slapd-duct` | `generic_proc` | slapd-duct service |
| `nhttp.exe` | `generic_proc` | HTTP service |
| `nrouter.exe` | `generic_proc` | Router service |
| `nsmtp.exe` | `generic_proc` | SMTP service |
| `nldap.exe` | `generic_proc` | LDAP service |
| `namgr.exe` | `generic_proc` | AgentManager service |
| `npop3.exe` | `generic_proc` | POP3 service |
| `diiop` | `generic_proc` | DIIOP service |
| `nserver.exe` | `generic_proc` | Server process |
| `TSM_Scheduler` | `generic_proc` | TSM scheduler service |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.legacy_modules_windows` |
| Marketplace name | Legacy modules for Windows |
| Package | `windows.txt` |
| Type | Collection of module definitions |
| License | Free download |
