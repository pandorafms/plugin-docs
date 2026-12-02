# PagerDuty integration

*Article last updated: 2026-12-02.*

## What it does

The PagerDuty integration turns Pandora FMS alerts into PagerDuty incidents. The script supports two PagerDuty APIs:

- **API v2 (recommended):** creates an incident through the PagerDuty Incidents API with an API key and a service identifier.
- **API v1 (legacy):** sends an event to the retired PagerDuty Events API v1 with a service integration key.

The script is an alert command, not a monitoring plugin. Pandora FMS calls it from an alert action and supplies the alert values as positional arguments.

## Prepare the external service

### API v2

1. In PagerDuty, create or select the **service** that will receive the incidents and copy its **service ID**.
2. Create a **REST API key** with permission to create incidents.
3. Choose the **email address** that PagerDuty shows as the sender of the incident (`From` header).
4. Confirm that the Pandora FMS server can reach `api.pagerduty.com` over HTTPS.

### API v1 (legacy)

1. In PagerDuty, create an integration of the **Events API v1** type on the target service.
2. Copy the **service integration key**.
3. Confirm that the Pandora FMS server can reach `events.pagerduty.com` over HTTPS.

PagerDuty retired the Events API v1. Use the v2 path for new integrations; the v1 path is documented only for existing installations that still depend on it.

## Configure Pandora FMS

Create an alert command in **Alerts → Commands**. The first argument is always the API version.

### API v2 command

```text
/usr/share/pandora_server/util/plugin/PandoraFMS_pagerduty_v1_v2.pl 2 <API_KEY> <SERVICE_ID> <FROM_EMAIL> "_field1_" "_field2_"
```

| Position | Value | Meaning |
| --- | --- | --- |
| 1 | `2` | API version. |
| 2 | `<API_KEY>` | PagerDuty REST API key. |
| 3 | `<SERVICE_ID>` | PagerDuty service identifier. |
| 4 | `<FROM_EMAIL>` | Email address sent in the `From` header. |
| 5 | `_field1_` | Incident title. |
| 6 | `_field2_` | Incident details, usually the agent, module and value. |

### API v1 command (legacy)

```text
/usr/share/pandora_server/util/plugin/PandoraFMS_pagerduty_v1_v2.pl 1 <SERVICE_KEY> _field1_ _field2_ _field3_ _field4_ _field5_ _field6_ _field7_ _field8_
```

| Position | Value | Meaning |
| --- | --- | --- |
| 1 | `1` | API version. |
| 2 | `<SERVICE_KEY>` | Events API v1 service integration key. |
| 3 | `_field1_` | Pandora FMS alert identifier. |
| 4 | `_field2_` | Event type (`trigger` or `resolve`). |
| 5 | `_field3_` | Event description. |
| 6 | `_field4_` | Fired timestamp. |
| 7 | `_field5_` | Severity. |
| 8 | `_field6_` | Agent name. |
| 9 | `_field7_` | Module name. |
| 10 | `_field8_` | Module data. |

Then create an alert action that uses the command and associate it with the modules or templates that must notify PagerDuty.

The v1 path keeps one hidden file per alert in the directory that contains the script (`.pandora_pagerduty_id_<alert_id>`) to correlate the trigger and the resolve, and writes diagnostics to `/var/log/pandora/pager_duty.log`. The Pandora FMS user must be able to write to both locations.

## Verify

Run the v2 command with test values:

```bash
/usr/share/pandora_server/util/plugin/PandoraFMS_pagerduty_v1_v2.pl 2 <API_KEY> <SERVICE_ID> <FROM_EMAIL> "Pandora FMS test" "Manual test from Pandora FMS"
```

A successful run prints `PagerDuty ID of the incident: <incident_key>`. The incident appears in PagerDuty under the configured service.

For v1, run the command with a test integration key and check the `status` and `incident_key` printed by the script. Remember that the v1 endpoint is retired and may answer with an error even when the command syntax is correct.

## Understand the integration

- **v2 is stateless.** Every run creates an incident; the script does not store a correlation identifier. Use the PagerDuty incident title and details to identify the Pandora FMS alert.
- **v1 correlates trigger and resolve.** The alert identifier is used as the file name, and the stored PagerDuty identifier is sent as the incident key of the next event with the same alert identifier.
- **The v1 diagnostic log is mandatory.** If `/var/log/pandora/pager_duty.log` does not exist or is not writable, the script stops before sending the event.
- **The v2 API key is a credential.** It travels in the command line and is visible in the process list while the alert runs. Restrict access to the command definition and prefer a dedicated API key with the minimum scope.

## Troubleshoot

- **`Usage` message** — fewer than four arguments were passed. Check the positional arguments and the API version.
- **v1: `Could not open file '/var/log/pandora/pager_duty.log'`** — create the file and give write permission to the Pandora FMS user.
- **v1: `HTTP POST error code`** — the service key is wrong or the Events API v1 endpoint no longer accepts events. Migrate to v2.
- **v2: `ERROR` followed by a dump of the response** — the API key, the service ID or the `From` email is wrong, or the key lacks permission to create incidents.
- **The incident is created but the title or details are empty** — the alert action is not filling the command fields. Check the field order and the macros used by the action.
- **TLS or connection errors** — the script disables certificate verification. If the connection still fails, check DNS, proxy and outbound HTTPS access.

## Reference

### Command-line execution

```bash
PandoraFMS_pagerduty_v1_v2.pl <api_version> <arguments...>
```

| API version | Arguments |
| --- | --- |
| `2` | `<api_key> <service_id> <from_email> <title> <message>` |
| `1` | `<service_key> <alert_id> <event_type> <description> <fired_timestamp> <severity> <agent_name> <module_name> <module_data>` |

The script is a Perl program. It requires `LWP::UserAgent`, `JSON`, `IO::Socket::SSL` and `HTTP::Request`.

### Endpoints

| API version | Endpoint |
| --- | --- |
| `1` | `https://events.pagerduty.com/generic/2010-04-15/create_event.json` |
| `2` | `https://api.pagerduty.com/incidents` |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.pagerduty` |
| Marketplace name | PagerDuty |
| Package | `PandoraFMS_pagerduty_v1_v2.pl_.zip` |
| Type | Integration, alert command |
| Executable | `PandoraFMS_pagerduty_v1_v2.pl` |
| License | Free download |
