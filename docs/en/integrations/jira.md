# Jira integration

*Article last updated: 2026-12-02.*

## What it does

The Jira integration connects Pandora FMS alerts to Jira. When an alert fires, the integration creates an issue in the configured project with the summary, description, assignee, issue type, priority and security level supplied by the alert action. When the alert recovers, a second execution transitions the issue to the configured closing state.

The integration is an **alert command**, not a monitoring plugin. Pandora FMS calls it from an alert action; it does not read agents or modules by itself. It stores the Jira issue identifier in a local file keyed by the Pandora FMS module, so the recovery execution can find the issue created by the trigger.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| Jira Server or Jira Cloud with the REST API v2 reachable | `Required` | The script calls `/rest/api/2/issue/` and `/rest/api/2/issue/<id>/transitions` |
| A Jira user with create-issue and transition permissions | `Required` | The script authenticates with HTTP Basic |
| `curl` on the Pandora FMS server | `Required` | Every Jira request uses `curl` |
| Write access to `/usr/share/pandora_server/jira_ticket/` | `Required` | The issue identifier is stored there |
| Jira Cloud API v3 and scoped API tokens | `Not supported` | The script uses the v2 field names and basic authentication |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **A Jira project** and the project key, issue type name, priority name and, optionally, security level name.
2. **A Jira user** that can create issues and apply the recovery transition in that project.
3. **The Jira user name and password or API token**.
4. **Network access** from the Pandora FMS server to the Jira instance.
5. **A Pandora FMS alert command and alert action** that call the script.

### Install the integration

Copy `jira_ticket.sh` to the Pandora FMS server, for example to `/usr/share/pandora_server/util/plugin/`, and give it execute permission:

```bash
chmod +x /usr/share/pandora_server/util/plugin/jira_ticket.sh
```

Create the directory used to store the issue identifiers and give the Pandora FMS user write permission:

```bash
mkdir -p /usr/share/pandora_server/jira_ticket
chmod 755 /usr/share/pandora_server/jira_ticket
```

## Configure

The script takes the Jira connection and the issue fields:

```bash
jira_ticket.sh -c <JIRA_SERVER> -u <USER> -k <PASSWORD_OR_TOKEN> -t <PROJECT> \
  -d "<SUMMARY>" -p "<DESCRIPTION>" -a "<ASSIGNEE>" -g "<ISSUE_TYPE>" \
  -i "<PRIORITY>" -s "<SECURITY>" -m <MODULE_ID>
```

| Option | Required | Description |
| --- | --- | --- |
| `-c` | Yes | Jira server URL, for example `https://jira.example.com`. |
| `-u` | Yes | Jira user name. |
| `-k` | Yes | Jira password or API token. |
| `-t` | Yes | Project key. |
| `-d` | Yes | Issue summary. |
| `-p` | Yes | Issue description. |
| `-a` | Yes | Assignee user name. |
| `-g` | Yes | Issue type name, for example `Incident`. |
| `-i` | Yes | Priority name, for example `High`. |
| `-s` | Yes | Security level name. |
| `-m` | Yes | Pandora FMS module identifier. The script exits with help when it is empty. |
| `-o` | No | Value for the hardcoded custom field `customfield_13401`. |
| `-M` | No | `validate` runs the recovery path; any other value creates an issue. |

### Create the alert command and action

Create an alert command in **Alerts → Commands** with the fixed Jira connection data and the fields that come from the alert:

```text
/usr/share/pandora_server/util/plugin/jira_ticket.sh -c https://jira.example.com -u <USER> -k <TOKEN> -t <PROJECT> -d "_field1_" -p "_field2_" -a <ASSIGNEE> -g <ISSUE_TYPE> -i <PRIORITY> -s <SECURITY> -m _field3_
```

Use the alert macros that the command editor offers for `_field1_`, `_field2_` and `_field3_` (summary, description and module identifier). The recovery action uses the same command with `-M validate`.

The script reads the last issue identifier from `/usr/share/pandora_server/jira_ticket/<module_id>.txt` and sends the fixed transition `111`. Change the transition identifier in the script if the target Jira workflow uses a different one.

## Verify

Create a test issue manually:

```bash
/usr/share/pandora_server/util/plugin/jira_ticket.sh -c https://jira.example.com -u <USER> -k <TOKEN> \
  -t <PROJECT> -d "Pandora FMS test" -p "Manual test" -a <ASSIGNEE> \
  -g Incident -i High -s <SECURITY> -m 12345
```

A successful creation writes the issue identifier to `/usr/share/pandora_server/jira_ticket/12345.txt`. Check that the issue appears in Jira and that the file contains the identifier returned by the API.

For the recovery path, run the same command with `-M validate` and check that the issue moves to the expected state.

## Understand the integration

- **One issue per trigger.** The script does not search for an existing issue; it creates a new one every time it runs without `-M validate`.
- **The module identifier is the correlation key.** The file name is `<module_id>.txt`, so the recovery action must use the same module identifier as the trigger.
- **The recovery transition is fixed.** The script posts `{"transition":{"id":"111"}}`. A workflow that does not expose transition `111` returns an error.
- **The local file is removed after the transition.** The current check assigns `Completed` instead of comparing it, so the file is removed even if the issue is not in that state.
- **The optional field is fixed.** `-o` writes to `customfield_13401`; change the field identifier for your Jira instance.

## Troubleshoot

- **The script prints the help text** — `-m` is empty. The module identifier is mandatory even for a manual test.
- **HTTP 401 or 403** — the user, password or token is wrong, or the user cannot create issues in the project.
- **HTTP 400 with field errors** — the project key, issue type, priority, security level or assignee does not match the Jira configuration. Check the exact names in Jira.
- **The issue is created but no file appears** — `/usr/share/pandora_server/jira_ticket/` does not exist or is not writable by the Pandora FMS user.
- **The recovery path does not move the issue** — transition `111` does not exist or is not available from the current issue status. Change it in the script.
- **Jira Cloud rejects the authentication** — the script uses basic authentication and the v2 `assignee.name` field. Jira Cloud may require an API token and the `accountId` field; adapt the request.
- **The issue identifier is empty** — the script parses the JSON response with `cut`; a different response shape breaks the extraction.

## Reference

### Command-line options

| Option | Description |
| --- | --- |
| `-c` | Jira server URL. |
| `-u` | Jira user. |
| `-k` | Password or API token. |
| `-t` | Project key. |
| `-d` | Summary. |
| `-p` | Description. |
| `-a` | Assignee. |
| `-g` | Issue type. |
| `-i` | Priority. |
| `-s` | Security level. |
| `-o` | Custom field value. |
| `-m` | Pandora FMS module identifier. |
| `-M` | `validate` for the recovery path. |

### Files and endpoints

| Item | Value |
| --- | --- |
| Issue identifier file | `/usr/share/pandora_server/jira_ticket/<module_id>.txt` |
| Create issue | `POST /rest/api/2/issue/` |
| Transition issue | `POST /rest/api/2/issue/<issue_id>/transitions` |
| Read issue status | `GET /rest/api/2/issue/<issue_id>?fields=status` |
| Recovery transition | `111` (hardcoded) |
| Optional custom field | `customfield_13401` (hardcoded) |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.jira` |
| Marketplace name | Jira integration |
| Package | `jira_ticket.sh` |
| Type | Integration, alert command |
| Executable | `jira_ticket.sh` |
| License | Free download |
