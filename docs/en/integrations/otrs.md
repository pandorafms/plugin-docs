# OTRS integration

*Article last updated: 2026-12-02.*

## What it does

The OTRS integration connects Pandora FMS alerts to OTRS through the `GenericTicketConnector` web service. It creates a ticket when an alert fires and updates the same ticket when the alert changes or recovers, using the ticket identifier stored for the Pandora FMS module.

The integration is an **alert command**, not a monitoring plugin. Pandora FMS calls it from an alert action, and the action supplies the customer, queue, title, body, priority, state and the other ticket fields. The script supports the `TicketCreate` and `TicketUpdate` operations of the OTRS web service.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| OTRS or Znuny with the `GenericTicketConnector` web service enabled | `Required` | The script sends SOAP requests to the GenericTicketConnector |
| An OTRS agent with permission to create and update tickets | `Required` | The script authenticates with `--UserLogin` and `--Password` |
| Perl `SOAP::Lite`, `DBI`, `Encode` and `Getopt::Long` | `Required` | The script imports those modules |
| Network access to the OTRS web service | `Required` | The SOAP endpoint must be reachable from the Pandora FMS server |
| Pandora FMS database access for `--StoreID` | `Required` when storing the ticket number | The script reads `pandora_server.conf` and updates the module |
| OTRS 7/8 and current Znuny releases | `Not validated` | No release-specific validation record exists |
| Pandora FMS NG 784 and later | `Not validated` | No release-specific validation record exists |

### Requirements

1. **An OTRS or Znuny instance** with the `GenericTicketConnector` web service enabled.
2. **An OTRS agent user** that can create and update tickets in the target queue.
3. **The customer user and queue names** used by the tickets.
4. **The Perl modules** listed above on the Pandora FMS server.
5. **Network access** from the Pandora FMS server to the OTRS web service.
6. **For `--StoreID`**, the path to `pandora_server.conf` and permission to update the Pandora FMS database.

### Install the integration

Copy `pandora_otrs_ticket` to the Pandora FMS server, for example to `/usr/share/pandora_server/util/plugin/`, and give it execute permission. Install the Perl dependencies from the distribution packages or CPAN.

The package also includes `GenericTicketConnector.yml`, the web service definition used by OTRS. Import it in OTRS if the `GenericTicketConnector` web service is not already configured.

## Configure

The script has two operations. The default is `TicketCreate`:

```bash
pandora_otrs_ticket --Server <OTRS_SERVER> --Ssl \
  --UserLogin <AGENT> --Password <PASSWORD> \
  --CustomerUser <CUSTOMER> --Queue <QUEUE> \
  --Title "<TITLE>" --Body "<BODY>" \
  --Type "<TYPE>" --Priority "<PRIORITY>" \
  [--StoreID <MODULE_ID> --PandoraConf /etc/pandora/pandora_server.conf]
```

To update a ticket:

```bash
pandora_otrs_ticket --Operation TicketUpdate \
  --TicketNumber <TICKET_NUMBER> \
  --Server <OTRS_SERVER> --Ssl \
  --UserLogin <AGENT> --Password <PASSWORD> \
  --Subject "<SUBJECT>" --Body "<BODY>" --State "<STATE>"
```

| Option | Required | Description |
| --- | --- | --- |
| `--Operation` | No | `TicketCreate` (default) or `TicketUpdate`. |
| `--Url` | One connection form | Full URL of the GenericTicketConnector. |
| `--Server` | One connection form | OTRS server address. The script builds the URL. |
| `--Ssl` | No | Use HTTPS with `--Server`. |
| `--NameSpace` | No | SOAP namespace, default `http://www.otrs.org/TicketConnector/`. |
| `--UserLogin` | Yes | OTRS agent user. |
| `--Password` | Yes | OTRS agent password. |
| `--CustomerUser` | Yes for create | Customer user name. |
| `--Queue` | Yes for create | Queue name. |
| `--Owner` | No | Ticket owner; defaults to the agent user. |
| `--Title` | No | Ticket title; defaults to `New ticket`. |
| `--Subject` | No | Article subject; defaults to the title or `Update`. |
| `--Body` | No | Article body. |
| `--ContentType` | No | Article content type, default `text/plain; charset=utf8`. |
| `--Type` | No | Ticket type. |
| `--Priority` | No | Ticket priority; default `3 normal` for create. |
| `--State` | No | Ticket state; default `new` for create. |
| `--PendingTime` | No | Pending time in minutes. |
| `--Service` | No | Service name; required with `--SLA`. |
| `--SLA` | No | SLA name. |
| `--TimeUnit` | No | Time unit, default `0`. |
| `--DynamicField` | No | `field=value` pair; repeatable. |
| `--StoreID` | No | Pandora FMS module identifier where the ticket number is stored. |
| `--PandoraConf` | With `--StoreID` | Path to `pandora_server.conf`. |
| `--TicketID` | For update | Ticket identifier. |
| `--TicketNumber` | For update | Ticket number. |

### Create the alert command and action

Create an alert command in **Alerts → Commands** with the connection data and the fields supplied by the alert. For creation, include the customer and the queue and map the title, body, type, priority and state to the alert macros. For recovery, use `--Operation TicketUpdate`, `--TicketNumber` from the stored value and the closing state.

## Verify

Create a test ticket:

```bash
pandora_otrs_ticket --Server <OTRS_SERVER> --Ssl \
  --UserLogin <AGENT> --Password '<PASSWORD>' \
  --CustomerUser <CUSTOMER> --Queue <QUEUE> \
  --Title "Pandora FMS test" --Body "Manual test from Pandora FMS"
```

A successful run prints the ticket number returned by OTRS. Check the ticket in the OTRS agent interface.

Update the ticket:

```bash
pandora_otrs_ticket --Operation TicketUpdate \
  --TicketNumber <TICKET_NUMBER> \
  --Server <OTRS_SERVER> --Ssl \
  --UserLogin <AGENT> --Password '<PASSWORD>' \
  --Subject "Pandora FMS recovery" --Body "The alert has recovered" --State "closed successful"
```

## Understand the integration

- **Create versus update.** Without `--Operation`, the script creates a ticket. `--Operation TicketUpdate` requires `--TicketID` or `--TicketNumber`.
- **Ticket correlation.** `--StoreID` writes the returned ticket number to the `Custom ID` field of the Pandora FMS module. The recovery action can read that value and pass it as `--TicketNumber`.
- **Dynamic fields.** Repeat `--DynamicField <field>=<value>` for each field; the field must exist in OTRS.
- **SOAP namespace.** If the OTRS web service uses a different namespace, set `--NameSpace`.
- **No retries.** A failed SOAP call returns an error; the alert action must decide whether to retry.

## Troubleshoot

- **`Can't locate SOAP/Lite.pm`** — install the Perl SOAP::Lite module.
- **HTTP 401 or SOAP fault about authentication** — the agent user or password is wrong, or the user cannot access the queue.
- **SOAP fault about the customer or queue** — the customer user or queue name does not exist or is not valid for the ticket type.
- **`--StoreID` does not update the module** — check the `pandora_server.conf` path, the database credentials and the module identifier.
- **The ticket is created but the update fails** — the ticket number is wrong, or the target state is not reachable from the current state.
- **The web service returns 404** — the URL built from `--Server` does not match the OTRS installation path. Use `--Url` with the full GenericTicketConnector URL.
- **Unknown dynamic field** — the field name does not exist in OTRS or is not available for the ticket type.

## Reference

### Operations

| Operation | Required identifiers | Main fields |
| --- | --- | --- |
| `TicketCreate` | Customer user, queue | Title, subject, body, type, priority, state, service, SLA, dynamic fields |
| `TicketUpdate` | `--TicketID` or `--TicketNumber` | Subject, body, state, priority, queue, owner, dynamic fields |

### Web service

| Element | Value |
| --- | --- |
| Connector | OTRS `GenericTicketConnector` |
| Default namespace | `http://www.otrs.org/TicketConnector/` |
| Default URL with `--Server` | `http://<server>/otrs/nph-genericinterface.pl/Webservice/GenericTicketConnector` |
| URL with `--Server --Ssl` | `https://<server>/otrs/nph-genericinterface.pl/Webservice/GenericTicketConnector` |
| Package web service definition | `GenericTicketConnector.yml` |

### Addon identity

| Field | Value |
| --- | --- |
| Marketplace identifier | `pandorafms.otrs` |
| Marketplace name | OTRS integration |
| Package | `Pandora_OTRS.zip` |
| Type | Integration, alert command |
| Executable | `pandora_otrs_ticket` |
| License | Free download |
