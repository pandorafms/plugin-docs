# Pandora Kerberos Web

*Article last updated: 2026-12-22.*

## What it does

The Pandora Kerberos Web plugin performs HTTP and HTTPS checks against URLs
protected with Kerberos authentication (SPNEGO/Negotiate). Each execution
obtains Kerberos credentials, requests the target URL and returns one value to
the Pandora FMS plugin module: availability, response time, HTTP status code or
response body.

It is a standard **server plugin**. The Pandora FMS server executes it for each
plugin module, and every module returns one value that Pandora FMS stores as the
module data. The same plugin can feed several modules and agents; each module
has its own URL and Kerberos configuration.

The plugin does not create agents or modules automatically. Registration
provides three ready-to-use module components for availability, response time
and HTTP status.

## Prepare

### Compatibility

| Scope | State | Evidence |
| --- | --- | --- |
| `curl` built with GSS-API, Kerberos and SPNEGO support | `Required` | The plugin executes `curl --negotiate -u :`; verified with curl 8.12.1 |
| `kinit` command available on the host that runs the plugin | `Required` when a keytab is used | The plugin runs `kinit -kt <keytab> <principal>` |
| Kerberos credentials for the protected service | `Required` | Supplied through a keytab and principal, an existing credentials cache, or the credential cache inherited from the environment |
| A `krb5.conf` configuration, or system Kerberos defaults, and network access to the KDC and target URL | `Required` | Kerberos authentication and HTTP requests need both the KDC and the target endpoint |
| A Pandora FMS server with PluginServer enabled | `Required` | The addon is a standard server plugin |
| Pandora FMS 8.0NG.806 on Rocky Linux 10.2 x86-64 with curl 8.12.1, MIT Kerberos and Apache `mod_auth_gssapi` 1.6.5 | `Tested` | Package registration, manual checks, PluginServer execution and parallel checks were verified against a Kerberos-protected endpoint |
| Other Pandora FMS versions, operating systems, architectures, curl builds and Kerberos implementations | `Not validated` | No validation record exists for those combinations |

### Requirements

1. **`curl`** installed and available in `PATH`, built with GSS-API, Kerberos
   and SPNEGO support.
2. **`kinit`** installed and available in `PATH` when a keytab is used.
3. **Kerberos credentials** for the monitored service:
   - a keytab file and the Kerberos principal associated with it, or
   - an existing credentials cache, or
   - a credential cache already present in the environment of the user that
     runs the plugin.
4. **A Kerberos configuration** that resolves the realm and KDC, either the
   system default or a path supplied with the plugin option.
5. **Network access** from the Pandora FMS server to the KDC and to the target
   URL, plus a DNS name and service principal that match the URL host. Use the
   URL host name that matches the service principal, such as
   `https://<TARGET_HOST>/<PROTECTED_PATH>`.
6. **Pandora FMS permissions** to register plugins and create plugin modules.
7. Use **absolute paths** for keytab, credentials cache and Kerberos
   configuration files: the plugin server runs from `/tmp`.

### Install the addon

The distributed package is `pandorafms.kerberos_plugin.pspz2`. It contains the
executable `pandorafms.kerberos` and the plugin definition with 13 macros and
three module components.

Upload the package in the Pandora FMS console:

1. Open **Servers → Plugins → Register Plugin**.
2. Select the `.pspz2` package and click **Upload file**.

![Register plugin upload form](../assets/images/plugins/kerberos/plugin-registration.png)

The console extracts and registers the executable, the plugin, its macros and
its module components automatically.

## Configure

### Register the plugin

After uploading the package, check the registered definition:

1. Open **Servers → Plugins**. The list shows **Pandora Kerberos Web** as a
   **Standard** plugin, with the installed `pandorafms.kerberos` command.

   ![Registered plugin in the plugin list](../assets/images/plugins/kerberos/plugin-list.png)

2. Open the plugin definition. It shows the name **Pandora Kerberos Web**, the
   packaged version and a **Max. timeout** of 20 seconds. The parameter string
   passes every macro to the executable:

   ```text
   --url _field1_ --principal _field2_ --keytab _field3_ --ccache _field4_ --output _field5_ --expected-status _field6_ --check-string _field7_ --timeout _field8_ --verify-ssl _field9_ --proxy _field10_ --method _field11_ --krb5-config _field12_ --service-name _field13_
   ```

   ![Plugin definition with command, parameter string and macro fields](../assets/images/plugins/kerberos/plugin-definition.png)

The plugin definition includes the 13 macros listed in
[Console macros](#console-macros) and three module components listed in
[Module components](#module-components).

### Create the plugin modules

Create one module per checked URL and check mode:

1. Open the target agent's **Modules** tab and click **Create module**.
2. Select **Plugin module** as the module type and click **Create**.

   ![Create module dialog with Plugin module selected](../assets/images/plugins/kerberos/create-module.png)

3. On the module **Basic** tab, select the **Pandora Kerberos Web** plugin and
   choose the module type:
   - **Generic boolean (`generic_proc`)** for availability (`status` output).
   - **Generic numeric** for response time (`time`) or HTTP status code
     (`http_code`).

   You can also create modules from the pre-defined components
   **Web check Kerberos status**, **Web check Kerberos response time** and
   **Web check Kerberos HTTP status**, which pre-fill the corresponding output
   mode.

   ![Plugin module basic configuration with the Kerberos plugin selected](../assets/images/plugins/kerberos/module-basic.png)

4. Fill the plugin macros. The minimum configuration requires `_field1_`
   (URL) and either `_field2_` with `_field3_` (principal and keytab) or
   `_field4_` (credentials cache).

   ![Module macros: URL, principal, keytab, cache, output and status options](../assets/images/plugins/kerberos/module-macros-1.png)

   ![Module macros: timeout, TLS verification, proxy, method, krb5.conf and service name](../assets/images/plugins/kerberos/module-macros-2.png)

Each module stores its own macro values, so an agent can monitor several
protected URLs or the same URL with different output modes. Leave optional
macros empty when they do not apply; the plugin uses their defaults.

### Credentials and transport

- **Keytab and principal.** When `_field3_` (keytab) is set, `_field2_`
  (principal) is mandatory. Each execution obtains a ticket with `kinit` into an
  isolated temporary credentials cache, so concurrent module executions do not
  share or overwrite tickets. The temporary cache is removed after the check.
- **Existing credentials cache.** Set `_field4_` instead of a keytab. The cache
  is not refreshed by the plugin; refresh it externally before it expires. A
  cache type prefix such as `FILE:`, `DIR:` or `KEYRING:` is preserved; if no
  prefix is given, `FILE:` is assumed.
- **Environment credentials.** If neither keytab nor cache is configured, the
  plugin uses the Kerberos credential cache inherited from the Pandora FMS
  server environment.
- **Mutual exclusion.** Do not configure both keytab and credentials cache in
  the same module; the execution fails with a configuration error.
- **File permissions.** Restrict the keytab file to the user that runs the
  Pandora FMS plugin server (for example `chmod 600`). Treat access to the
  keytab and the plugin macro configuration as access to the Kerberos identity.
- **TLS verification.** `_field9_` is enabled by default (`1`) and validates the
  server certificate and host name. Disable it (`0`) only for controlled test
  environments.
- **URL validation.** The URL must be `http://` or `https://`, include a host,
  and contain no embedded credentials, whitespace or control characters.
- **Redirects.** Only HTTP and HTTPS URLs are accepted. An initial HTTPS URL is
  not redirected to HTTP; an initial HTTP URL may redirect to HTTP or HTTPS.

## Verify

### Manual execution

Run the executable on the Pandora FMS server to verify Kerberos access before
creating or debugging modules. Use placeholders for the target and credential
paths:

```bash
./pandorafms.kerberos --version

./pandorafms.kerberos \
  --url 'https://<TARGET_HOST>/<PROTECTED_PATH>' \
  --principal '<PRINCIPAL>@<REALM>' \
  --keytab '<PATH_TO_KEYTAB>' \
  --krb5-config '<PATH_TO_KRB5_CONF>' \
  --output status
```

- `--version` prints `pandorafms.kerberos 1.0`.
- `--output status` prints `1` when the request succeeds and `0` when it fails.
- `--output time` prints the total request time in seconds with three decimals,
  or `-1` on failure.
- `--output http_code` prints the HTTP status code, or `0` when no HTTP
  response is obtained.
- `--output body` prints the response body, or `ERROR` on failure, including an
  empty body.

Additional options can be tested on the command line:

```bash
./pandorafms.kerberos \
  --url 'https://<TARGET_HOST>/<PROTECTED_PATH>' \
  --ccache 'FILE:<PATH_TO_CCACHE>' \
  --output status \
  --check-string 'OK' \
  --expected-status 200-299 \
  --timeout 10 \
  --verify-ssl 1
```

Diagnostics are written to standard error. Runtime failures exit with status
`0` and print the failure value for the selected output mode, so the module
records that value. Configuration errors exit with status `2` and print no
module value.

### Verify in Pandora FMS

After the plugin modules are created and executed, open the agent main view.
The overview shows the agent status and the module summary:

![Agent main view summary with Kerberos modules](../assets/images/plugins/kerberos/agent-summary.png)

Scroll to the modules table to confirm the values of the three components:

![Agent modules table with data from the Kerberos-protected URL](../assets/images/plugins/kerberos/agent-modules.png)

The expected result is:

- **Availability** (`Web check Kerberos status`): `1`, normal status.
- **HTTP status** (`Web check Kerberos HTTP status`): expected HTTP code, for
  example `200`.
- **Response time** (`Web check Kerberos response time`): response time in
  seconds, for example `0.4 s`.

Use **Force checks** on the agent main view to run the modules immediately, or
wait for the module interval.

## Understand the results

### Output modes

The `--output` option, or macro `_field5_`, selects the value returned by the
plugin:

| Output mode | Success | Failure |
| --- | --- | --- |
| `status` | `1` | `0` |
| `time` | Response time in seconds with three decimals | `-1` |
| `http_code` | HTTP status code | `0` |
| `body` | Response body | `ERROR` |

A check succeeds when all these conditions are met:

1. `kinit` and `curl` complete without errors.
2. An HTTP response is received and its status code is inside
   `--expected-status`.
3. If `--check-string` is set, the case-insensitive regular expression matches
   the response body.

Details per mode:

- **`status`** is intended for boolean (`generic_proc`) modules: `1` is normal
  and `0` is critical.
- **`time`** is a numeric module in seconds. Add thresholds in Pandora FMS if a
  failure sentinel (`-1`) or a slow response should change the module status.
- **`http_code`** returns the real HTTP code whenever `curl` obtains a response,
  even if the code is outside `--expected-status`; the mismatch is reported on
  standard error. If `--check-string` is configured and does not match, the
  value is `0`.
- **`body`** returns the response body only when the check succeeds. At most
  2 MiB of the response body are read; decoding replaces invalid UTF-8
  sequences. An empty body returns `ERROR`.
- **`check-string`** is case-insensitive and applies to all output modes. It
  cannot be combined with `--method HEAD`.

### Kerberos and timeout behavior

- With a keytab, the plugin runs `kinit` and uses an isolated temporary
  credentials cache for the current execution only.
- With a credentials cache, the plugin sets `KRB5CCNAME` for `kinit`-free
  authentication and leaves ticket renewal to the operator.
- `--timeout` (default 10 seconds) is a single budget shared by `kinit` and
  `curl`. The connection timeout is capped at 10 seconds and at the remaining
  budget. Values must be finite and at least `0.1`.
- The plugin definition sets a maximum timeout of 20 seconds. Pandora FMS
  PluginServer also limits execution with its `plugin_timeout` setting; keep
  `--timeout` below the server limit.
- Each execution is independent and removes its temporary files.

## Operate and troubleshoot

### Operate

- For diagnostics, run the executable manually with `--verbose` to write the
  executed commands and diagnostics to standard error. The URL and proxy are
  included in that output; avoid sharing verbose output unnecessarily.
- Use `--curl-bin` and `--kinit-bin` when the required binaries are not in the
  default search path.
- Use `--service-name` when the Kerberos service principal does not use the
  default `HTTP` service name. The URL host must still match the host name of
  the service principal.
- For an HTTP proxy, set `--proxy` (macro `_field10_`).
- Keep **Verify SSL certificate** enabled (`1`) unless the target uses a
  self-signed certificate in a controlled environment.
- Module values are single values. Use multiple modules for multiple URLs or
  output modes; do not try to combine several checks in one module.

### Known limitations

- Macro values are passed on the command line by the standard plugin
  definition. Avoid spaces and shell metacharacters in macro values. In
  particular, use `check-string` expressions that do not require whitespace.
- URLs cannot contain whitespace, control characters or embedded credentials.
- `--method HEAD` cannot be combined with `--output body` or `--check-string`.
- `body` output and `check-string` inspect at most the first 2 MiB of the
  response body.
- Only one HTTP method is selected per module. Request bodies are not sent.
- The plugin does not manage ticket renewal for an existing credentials cache.

### Troubleshooting

| Symptom | Check |
| --- | --- |
| Value `0`, `-1`, `0` or `ERROR` with `kinit failed with exit code ...` on standard error | Check the principal, keytab path and permissions, `krb5.conf`, KDC reachability and system clock/time skew. |
| `kinit executable not found` | Install the Kerberos client tools and make `kinit` available in `PATH`, or set `--kinit-bin`. |
| `curl executable not found` | Install `curl` or set `--curl-bin`. Verify that `curl -V` reports GSS-API, Kerberos and SPNEGO support. |
| HTTP `401` or `403`, or an HTTP status outside the expected range | Kerberos negotiation failed or the service principal does not match the URL host. Confirm the keytab/principal or the credentials cache, the URL host name and `--service-name`. |
| Error contains `curl timed out (exit code 28)` | Raise `--timeout` and ensure the Pandora FMS `plugin_timeout` setting is higher than the module timeout. Check network and proxy connectivity. |
| Error contains `response body did not match check-string` | Verify the regular expression (case-insensitive), the response body and the 2 MiB limit. Remember that `check-string` cannot be used with `HEAD`. |
| Error contains `response body is empty` with `--output body` | The endpoint returned an empty body. Use `status` or `http_code`, or choose a URL with content. |
| Error contains `configuration error:` and the run exits with status 2 | Correct the plugin configuration: keytab requires a principal, keytab and cache are mutually exclusive, the regex must compile, the timeout/expected status/method/TLS values must be valid, or `HEAD` conflicts with body/check-string. |
| TLS certificate error | Validate the certificate chain and host name, or use a trusted certificate. Use `--verify-ssl 0` only in controlled tests. An HTTPS redirect to HTTP is rejected. |
| Module shows an error or no value | The plugin produced no value, usually because of a configuration error or because the server killed it at the timeout. Check the plugin definition, macros and Pandora FMS server log. |

## Reference

### Console macros

These macros are defined by the distributed plugin definition and shown when
creating a plugin module. All macros have `hide = 0`.

| Field | Option | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `_field1_` | `--url` | Yes | — | HTTP or HTTPS URL to check, including scheme and host. |
| `_field2_` | `--principal` | Required with `_field3_` | — | Kerberos principal used by `kinit`, for example `<PRINCIPAL>@<REALM>`. |
| `_field3_` | `--keytab` | No | — | Absolute path to the Kerberos keytab file. Requires `_field2_`; mutually exclusive with `_field4_`. |
| `_field4_` | `--ccache` | No | — | Existing Kerberos credentials cache, for example `FILE:/tmp/krb5cc_pandora`. Mutually exclusive with `_field3_`. |
| `_field5_` | `--output` | No | `status` | Output mode: `status`, `time`, `http_code` or `body`. |
| `_field6_` | `--expected-status` | No | `200-299` | Comma-separated HTTP status codes and ranges considered successful, for example `200-299,204`. |
| `_field7_` | `--check-string` | No | — | Case-insensitive regular expression that the response body must match. |
| `_field8_` | `--timeout` | No | `10` | Total timeout budget in seconds for `kinit` and `curl`; finite value at least `0.1`. |
| `_field9_` | `--verify-ssl` | No | `1` | Verify TLS certificate and host name: `1`/`0`, `true`/`false`, `yes`/`no`. |
| `_field10_` | `--proxy` | No | — | HTTP proxy URL passed to `curl`. |
| `_field11_` | `--method` | No | `GET` | HTTP method: `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `PATCH` or `OPTIONS`. |
| `_field12_` | `--krb5-config` | No | — | Absolute path to a custom `krb5.conf`; sets `KRB5_CONFIG`. |
| `_field13_` | `--service-name` | No | — | Kerberos service name for the SPN when it is not the default `HTTP`. |

### Command-line options

| Option | Default | Description |
| --- | --- | --- |
| `--url` | — (required) | HTTP or HTTPS URL. Rejects whitespace, control characters and embedded credentials. |
| `--principal` | empty | Kerberos principal. Required when `--keytab` is set. |
| `--keytab` | empty | Path to a Kerberos keytab. Requires `--principal`; conflicts with `--ccache`. |
| `--ccache` | empty | Existing credentials cache. A cache type prefix is preserved; otherwise `FILE:` is added. Conflicts with `--keytab`. |
| `--krb5-config` | empty | Path to `krb5.conf`; exported as `KRB5_CONFIG`. |
| `--output` | `status` | Output mode: `status`, `time`, `http_code` or `body`. |
| `--expected-status` | `200-299` | Comma-separated status codes and ranges considered successful. Each range must be positive and start must not exceed end. |
| `--check-string` | empty | Case-insensitive regular expression to match in the response body. |
| `--timeout` | `10` | Finite timeout in seconds, at least `0.1`, shared by `kinit` and `curl`. |
| `--verify-ssl` | `1` | Boolean TLS verification: `1`/`0`, `true`/`false`, `yes`/`no`. |
| `--proxy` | empty | Proxy URL passed to `curl` with `-x`. |
| `--method` | `GET` | HTTP method: `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `PATCH` or `OPTIONS`. |
| `--service-name` | empty | Kerberos service name passed to `curl`; curl defaults to `HTTP`. |
| `--curl-bin` | `curl` | Path or name of the curl executable. |
| `--kinit-bin` | `kinit` | Path or name of the kinit executable. |
| `--verbose` | off | Write executed commands and diagnostics to standard error. |
| `--version` | — | Print `pandorafms.kerberos 1.0`. |

### Module components

Registration creates these components for plugin modules. Each component uses
module type **Plugin module**, interval 300 seconds and max timeout 20 seconds.

| Component | Module type | Output mode | Success value | Failure value |
| --- | --- | --- | --- | --- |
| `Web check Kerberos status` | `generic_proc` | `status` | `1` | `0` |
| `Web check Kerberos response time` | `generic_data` | `time` | Seconds with three decimals | `-1` |
| `Web check Kerberos HTTP status` | `generic_data` | `http_code` | HTTP status code | `0` |

### Package identity

| Field | Value |
| --- | --- |
| Plugin name | Pandora Kerberos Web |
| Plugin definition version | `1.0` |
| Distributed package | `pandorafms.kerberos_plugin.pspz2` |
| Executable | `pandorafms.kerberos` |
| Plugin type | Standard (server plugin) |
| Maximum timeout | 20 seconds |
| Console macros | 13 |
| Module components | 3 |
