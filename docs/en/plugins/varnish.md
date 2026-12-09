# Varnish monitoring plugin

*Article last updated: 2026-12-03.*

## What it does

The Varnish monitoring plugin reads the statistics of a local Varnish cache with `varnishstat -1` and returns the selected counters and the calculated ratios as Pandora FMS modules. The metrics are selected in a plain-text configuration file.

The plugin is an **agent plugin**: the Pandora FMS agent on the Varnish host runs the script, reads the module XML and updates the modules of that agent.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Varnish 3 with `varnishstat` | `Documented target` | The plugin parses the `varnishstat -1` output |
| `varnishstat` on the agent host | `Required` | The script runs that command |
| Perl on the agent host | `Required` | The plugin is a Perl script |
| Varnish 4 and later | `Not validated` | The `varnishstat` output changed after Varnish 3 |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **Varnish installed** on the host that runs the Pandora FMS agent.
2. **`varnishstat` in `PATH`**.
3. **Perl** on the agent host.
4. **The Pandora FMS agent** on the Varnish host.

### Install the plugin

Copy `varnish-plugin.pl` and `varnish-plugin.conf` to the Pandora FMS agent plugin directory and give the script execute permission.

## Configure

The plugin takes the configuration file as its only argument:

```bash
./varnish-plugin.pl varnish-plugin.conf
```

The configuration file has two sections:

```ini
METRIC
hit_ratio
connect_accept_ratio
backend_success_ratio
work_thread_ratio
STATS
client_conn
client_req
backend_fail
cache_miss
n_object
n_wrk
n_wrk_create
n_wrk_failed
n_wrk_max
n_wrk_drop
n_lru_nuked
esi_errors
n_expired
```

| Section | Meaning |
| --- | --- |
| `METRIC` | Calculated ratios: cache hit ratio, accepted connections ratio, backend success ratio and working threads ratio. |
| `STATS` | Any counter shown in the left column of `varnishstat -1`. |

Add the plugin to the agent configuration with a `module_plugin` line:

```text
module_plugin varnish-plugin.pl varnish-plugin.conf
```

## Verify

Run the plugin manually:

```bash
./varnish-plugin.pl varnish-plugin.conf
```

A successful run prints the module blocks. If `varnishstat` is not available or Varnish is not running, the script returns no data or an error.

## Understand the results

- **Ratio modules:** `hit_ratio`, `connect_accept_ratio`, `backend_success_ratio`, `work_thread_ratio`.
- **Stat modules:** one module per name listed in `STATS`, with the value returned by `varnishstat -1`.
- **Module names:** the name in the configuration file; the description comes from the script or the Varnish statistics table.
- **No thresholds:** configure them in Pandora FMS.

The exact `STATS` names depend on the Varnish version and on the counters enabled in the instance. Use the left column of `varnishstat -1` as the source of valid names.

## Operate and troubleshoot

- **No modules** — `varnishstat` is not in `PATH` or Varnish is not running.
- **A stat module is empty** — the counter does not exist in the installed Varnish version.
- **The ratio is wrong or zero** — the underlying counters used by the calculation are not present.
- **The agent does not execute the plugin** — check the `module_plugin` line and the script permissions.
- **Varnish 4+ output differs** — the plugin parses the Varnish 3 table format; the module names or values may not match.

## Reference

### Command-line execution

```bash
varnish-plugin.pl <configuration_file>
```

### Configuration sections

| Section | Values |
| --- | --- |
| `METRIC` | `hit_ratio`, `connect_accept_ratio`, `backend_success_ratio`, `work_thread_ratio` |
| `STATS` | Any `varnishstat -1` counter name |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.varnish` |
| Marketplace name | Varnish monitoring |
| Package | `pandora_varnish_v1r1.zip` |
| Type | Agent plugin, module XML |
| Executable | `varnish-plugin.pl` |
| License | Free download |
