# Pushover integration

*Article last updated: 2026-12-02.*

## What it does

The Pushover integration sends Pandora FMS alerts to Pushover, which delivers them as push notifications to the mobile devices and desktop clients of the configured Pushover users. Each execution sends one notification through the Pushover Message API and exits.

The script sends a title, a message, a priority and, optionally, a supplementary URL, a device name, a notification sound and an image attachment. It does not read Pandora FMS data by itself: it is an alert command, so the values it sends come from the alert action that calls it.

## Prepare the external service

1. Create or sign in to a Pushover account at <https://pushover.net>.
2. Register an application in the Pushover dashboard. The application provides the **API token** (`--token`).
3. Copy the **user key** or **group key** of the recipient (`--user`). It is visible in the Pushover dashboard.
4. If the notification must go to a single device, note the device name shown in the Pushover dashboard (`--device`).
5. If the message includes an image, place the image on the Pandora FMS server and note its path, file name and format.

## Configure Pandora FMS

Create an alert command in **Alerts → Commands** that runs the script with the required parameters. The command receives the alert values through its fields; the console substitutes `_fieldN_` at execution time.

Example command:

```text
/usr/share/pandora_server/util/plugin/pandora_pushover --token <APP_TOKEN> --user <USER_KEY> --message "_field1_" --title "_field2_" --priority 1
```

| Field | Meaning | Example |
| --- | --- | --- |
| `_field1_` | Notification body. Use the alert macros you need, such as the agent, the module and the current value | `Agent _agent_ module _module_ is in CRITICAL` |
| `_field2_` | Notification title | `Pandora FMS alert` |

The remaining options can be fixed in the command or exposed as additional fields:

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `--token` | Yes | — | Pushover application API token. |
| `--user` | Yes | — | Pushover user key or group key. |
| `--message` | Yes | — | Notification body. |
| `--title` | No | Application name | Notification title. |
| `--priority` | No | `0` | Priority from `-2` to `2`. Priority `2` requires `--retry` and `--expire`. |
| `--retry` | With priority `2` | — | Seconds between retries, minimum `30`. |
| `--expire` | With priority `2` | — | Seconds the notification is retried, maximum `10800`. |
| `--html` | No | `0` | `1` enables HTML in the message. |
| `--timestamp` | No | Current time | Unix timestamp to display instead of the reception time. |
| `--url` | No | — | Supplementary URL shown with the message. |
| `--url_title` | No | — | Title for the supplementary URL. |
| `--device` | No | All devices | Send only to the named device. |
| `--sound` | No | `pushover` | Pushover sound name. |
| `--attachment` | No | — | Image attachment as `<path>|<filename>|<format>`, for example `/var/lib/pandora/alert.png|alert.png|png`. |

Then create an alert action that uses the command and associate it with the modules or templates that must notify Pushover. The action supplies the fields declared by the command.

## Verify

Run the command manually with a test token and user key:

```bash
/usr/share/pandora_server/util/plugin/pandora_pushover --token <APP_TOKEN> --user <USER_KEY> --message "Test from Pandora FMS" --title "Pandora FMS test"
```

A successful run prints `Your notification has been received and queued. Well done.` and exits with status `0`. The notification appears in the Pushover application or device.

A manual run with an invalid token prints the Pushover error text and exits with a non-zero status, because the script calls `raise_for_status()` after the request.

## Understand the integration

- **One notification per execution.** The script does not keep state and does not group or deduplicate messages.
- **The alert action decides the content.** The script only formats and sends the values it receives; it does not add the agent, module or severity by itself.
- **Priority `2` is an emergency notification.** It repeats until the user acknowledges it or `--expire` is reached, so use it only for alerts that require immediate attention.
- **Attachments are read from the Pandora FMS server.** The path in `--attachment` is resolved on the host that executes the alert command, not on the device that receives the notification.

## Troubleshoot

- **`Your input was invalid`** — the token, the user key or another required parameter is wrong, or the application has exhausted its monthly message quota. The script does not retry because the request cannot succeed until the input changes.
- **`You were unable to connect to our API`** — Pushover is temporarily unreachable or the server has no outbound HTTPS access. Retry after a few seconds.
- **`With priority 2 you need to use the parameter retry and the parameter expire`** — add both options; priority `2` is rejected without them.
- **The notification arrives without the expected title or URL** — check that `--title` and `--url` are present in the command and that the alert action fills the fields.
- **The attachment is not sent** — check the three parts of `--attachment`, that the file exists on the Pandora FMS server and that the format matches the image (`png`, `jpeg`, and so on).

## Reference

### Command-line execution

```bash
pandora_pushover --token <APP_TOKEN> --user <USER_KEY> --message <MESSAGE> [options]
```

The script is a Python 3 executable. It requires the `requests` library when it is run from source; the packaged binary includes it.

### Delivery behavior

| Situation | Result |
| --- | --- |
| HTTP `200` | Prints the success message and exits `0`. |
| HTTP `4xx` | Prints the invalid-input message and exits non-zero. |
| Network error or HTTP `5xx` | Prints the temporary-problem message and exits non-zero. |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.pushover` |
| Marketplace name | Pushover |
| Package | `pandora_pushover.pspz2` |
| Type | Integration, alert command |
| Executable | `pandora_pushover` |
| License | Free download |
