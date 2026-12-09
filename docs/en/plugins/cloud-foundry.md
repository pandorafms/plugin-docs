# Cloud Foundry monitoring plugin

*Article last updated: 2026-12-02.*

## What it does

The Cloud Foundry monitoring plugin reads an organization, its spaces and its applications through the Cloud Foundry CLI and creates one Pandora FMS agent for the organization, one per space and one per application. The organization and space agents carry the aggregate values; the application agents carry the memory, CPU, disk and status of each application.

The plugin is a **server-side agent generator**. It runs on a host with the `cf` CLI installed and delivers the agents through Tentacle or a local data folder. Nothing is installed on the Cloud Foundry platform.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Cloud Foundry with the `cf` CLI available on the plugin host | `Required` | The plugin runs `cf login`, `cf curl` and `cf logout` |
| A user with access to the organization and space | `Required` | The CLI must list the organization, spaces and applications |
| Cloud Foundry v2 API | `Documented target` | The plugin calls `/v2/organizations` and `/v2/spaces` |
| Cloud Foundry CLI v7/v8 and the v3 API | `Not validated` | No release-specific validation record exists |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **The Cloud Foundry CLI** on the plugin host.
2. **A Cloud Foundry user** with access to the target organization and space.
3. **The API endpoint, organization and space names**.
4. **Perl with `JSON`, `LWP::UserAgent` and `PandoraFMS::PluginTools`**.
5. **A destination for the agents**: Tentacle or a local data folder.

### Install the plugin

Copy `Cloud_Foundry_v1.0.pl` and `cloud_foundry.conf` to the plugin host. Install the Perl dependencies and make sure `cf` is in `PATH`.

## Configure

The plugin takes the configuration file as its only argument:

```bash
./Cloud_Foundry_v1.0.pl cloud_foundry.conf
```

| Key | Description |
| --- | --- |
| `api_url` | Cloud Foundry API endpoint. |
| `username` | Cloud Foundry user. |
| `password` | Cloud Foundry password. |
| `organization` | Organization to monitor. |
| `space` | Space to monitor. |
| `mode` | `tentacle` or local delivery. |
| `tentacle_ip`, `tentacle_port` | Tentacle destination. |
| `tentacle_client` | Tentacle client. |
| `local_folder` | Local delivery folder. |
| `temp` | Temporary folder. |

Example:

```ini
api_url https://api.example.com
username <USER>
password <PASSWORD>
organization Company
space development
mode tentacle
tentacle_ip 127.0.0.1
tentacle_port 41121
tentacle_client tentacle_client
local_folder /var/spool/pandora/data_in
temp /tmp/
```

## Verify

Run the plugin manually and check the generated agents:

```bash
./Cloud_Foundry_v1.0.pl cloud_foundry.conf
```

A successful login and read creates the organization, space and application agents. If the login fails, check the API URL, the credentials, the organization and the space.

## Understand the results

- **Organization agent:** `CF_ORG_<organization>`, with status and memory used.
- **Space agents:** `CF_SPACE_<space>`, with application count, service count and memory used percentage.
- **Application agents:** `CF_APP_<application>_<space>_<organization>`, with memory usage, CPU usage, disk usage and status.
- **Hierarchy:** the space agent is a child of the organization agent, and the application agent is a child of the space agent.
- **No thresholds:** configure them in Pandora FMS.

The exact module set depends on the Cloud Foundry v2 API response and on the applications deployed.

## Operate and troubleshoot

- **Login fails** — the API URL, user, password, organization or space is wrong, or the API is not reachable.
- **No applications** — the space is empty or the user cannot list its applications.
- **Only the organization agent appears** — the space query failed or the space name is wrong.
- **The `cf` command is not found** — install the Cloud Foundry CLI on the plugin host.
- **Tentacle delivery fails** — check `tentacle_ip`, `tentacle_port` and `tentacle_client`.
- **The v3 API is mandatory** — the plugin uses v2 endpoints; review and update the API calls.

## Reference

### Configuration keys

| Key | Description |
| --- | --- |
| `api_url` | API endpoint. |
| `username` | User. |
| `password` | Password. |
| `organization` | Organization. |
| `space` | Space. |
| `mode` | Delivery mode. |
| `tentacle_ip`, `tentacle_port` | Tentacle destination. |
| `tentacle_client` | Tentacle client. |
| `local_folder` | Local delivery folder. |
| `temp` | Temporary folder. |

### Commands executed

| Command | Purpose |
| --- | --- |
| `cf login` | Authenticate against the API, organization and space |
| `cf curl /v2/organizations` | List organizations |
| `cf curl /v2/spaces/<guid>/apps` | List applications of a space |
| `cf logout` | Close the session |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.cloudfoundry` |
| Marketplace name | Cloud Foundry monitoring |
| Package | `Cloud_foundry_v1.0.zip` |
| Type | Server-side plugin, agent generator |
| Executable | `Cloud_Foundry_v1.0.64` |
| License | Free download |
