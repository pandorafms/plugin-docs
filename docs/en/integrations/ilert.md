# ilert integration

*Article last updated: 2026-12-02.*

## What it does

The ilert integration forwards Pandora FMS alerts to an ilert alert source. Each execution sends one event to the ilert Events API with the integration key of the alert source, the event type, an incident key and the alert details.

The script is a shell command, not a monitoring plugin: it does not read agents or modules by itself. Pandora FMS calls it from an alert action, and the action supplies the event type, the incident key and the alert context.

## Prepare the external service

1. In ilert, create an **alert source** of the type that accepts a generic API integration.
2. Copy the **integration key** from the alert source. It is the value that goes in the URL path of the API call.
3. Decide the event type values that the alert source expects for opening and closing an incident. They are sent as the `eventType` field.
4. Keep the ilert API reachable from the Pandora FMS server over HTTPS.

## Configure Pandora FMS

Create an alert command in **Alerts → Commands** that runs the script with ten positional arguments:

```text
/usr/share/pandora_server/util/plugin/pandorafms_ilert.sh _field1_ _field2_ _field3_ _field4_ _field5_ _field6_ _field7_ _field8_ _field9_ _field10_
```

| Position | Field | Meaning | Example |
| --- | --- | --- | --- |
| 1 | `_field1_` | ilert integration key | `<INTEGRATION_KEY>` |
| 2 | `_field2_` | Event type expected by the alert source | `trigger` or `resolve` |
| 3 | `_field3_` | Incident key used to correlate the trigger and the resolve | `_alert_id_` |
| 4 | `_field4_` | Event title | `Pandora FMS alert` |
| 5 | `_field5_` | Event description | `Agent _agent_, module _module_, value _value_` |
| 6 | `_field6_` | Creation timestamp | `_timestamp_` |
| 7 | `_field7_` | Priority | `high` |
| 8 | `_field8_` | Agent name | `_agent_` |
| 9 | `_field9_` | Module name | `_module_` |
| 10 | `_field10_` | Module data | `_value_` |

The exact Pandora FMS macro names available in an alert command depend on the alert action and the console version. Use the macros that the command editor offers; the table shows the intended value for each position.

Then create an alert action that uses the command and associate it with the modules or templates that must notify ilert.

## Verify

Run the script with a test integration key and a manual event:

```bash
/usr/share/pandora_server/util/plugin/pandorafms_ilert.sh <INTEGRATION_KEY> trigger test-incident-1 "Pandora FMS test" "Manual test from Pandora FMS" "2026-12-02 12:00:00" high test-agent test-module 0
```

A successful call prints `Alert has been submitted!` and the ilert alert source shows the event. An HTTP error prints `HTTP POST ERROR: <code>`.

## Understand the integration

- **The incident key correlates events.** Send the same value in the trigger and in the resolve so ilert closes the incident that the trigger opened. The Pandora FMS alert identifier is the natural choice.
- **The script always exits with status `0`.** It prints the HTTP code but does not return a failure status, so Pandora FMS cannot detect a rejected event from the command result. Check the ilert alert source when notifications do not arrive.
- **The payload contains the alert context.** ilert receives the agent name, the module name and the module value in the `details` object, in addition to the title and the description.
- **No authentication header is used.** The integration key in the URL is the only credential. Treat the command definition as sensitive and restrict who can read it.

## Troubleshoot

- **`HTTP POST ERROR: 401` or `403`** — the integration key is wrong or the alert source no longer accepts events.
- **`HTTP POST ERROR: 404`** — the URL path or the integration key does not exist. Confirm the key in ilert.
- **`HTTP POST ERROR: 400`** — one of the fields does not match the expected type or value, usually the event type or the timestamp.
- **The event arrives but the incident is not closed** — the resolve uses a different incident key. Send the same key as the trigger.
- **No output and no event** — the script could not reach `api.ilert.com`. Check DNS, proxy and outbound HTTPS from the Pandora FMS server.
- **Pandora FMS reports the alert as sent although ilert rejected it** — this is expected with the current script; it does not propagate the HTTP error as an exit status.

## Reference

### Command-line execution

```bash
pandorafms_ilert.sh <integration_key> <event_type> <incident_key> <title> <description> <created_at> <priority> <agent_name> <module_name> <module_data>
```

All ten arguments are positional. The script does not read a configuration file and has no options.

### API request

| Element | Value |
| --- | --- |
| Endpoint | `https://api.ilert.com/api/v1/events/pandorafms/<integration_key>` |
| Method | `POST` |
| Content type | `application/json` |
| Authentication | Integration key in the URL path |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.ilert` |
| Marketplace name | ilert |
| Package | `pandorafms_ilert.sh.zip` |
| Type | Integration, alert command |
| Executable | `pandorafms_ilert.sh` |
| License | Free download |
