# Advanced Log Parser

*Article last updated: 2026-12-22.*

## What it does

Advanced Log Parser monitors log files from Pandora FMS. On each run it scans a directory, selects files by name and lines or multi-line entries by content with regular expressions, and prints the matching lines as Pandora FMS `log_module` entries on standard output.

The plugin reads each log file incrementally. It keeps an index per log file and per source type, so a run captures only the lines or entries written since the previous run instead of the whole file. Captured text is encoded in Base64, which keeps the generated XML valid whatever the contents of the log.

The plugin runs as a Pandora FMS agent plugin (`module_plugin`), and it can also be run by hand. It creates no agent of its own: the log modules it emits belong to the agent that executes it.

## Prepare

### Compatibility

| Systems where it has been tested | Rocky 9; Windows 11 with the Pandora FMS agent for Windows |
| --- | --- |
| Systems where it works | Any Linux system supported by Pandora FMS |

### Requirements

- Read access to the scanned directory and to the log files inside it.
- Read and write access to the index directory. By default the plugin uses the temporary directory of the operating system: `/tmp` on most Linux systems, or the path in `TMPDIR` when that variable is set.
- The user that runs the plugin must have those permissions, because the agent runs the plugin as its own user.

### Install

The plugin is distributed as a single binary. Two deployment paths are available.

**Manual upload** — copy the binary to the plugins directory of the Pandora FMS agent and make it executable. On Linux the plugins directory of the agent is `/etc/pandora/plugins`, and on Windows it is `%ProgramFiles%\pandora_agent\util`.

**Collections** — deploy the same binary to many agents at once from the Pandora FMS console. This route requires:

- Remote configuration enabled on the agent, which is only available with the Tentacle transfer mode.
- The `unzip` command on the agent. Each collection is transferred as a ZIP file and the agent extracts it locally.

Create the collection in **Configuration → Collections**, add the binary to it, and assign the collection to each agent from the **Collection** tab of the agent. The agent extracts the collection under a directory named after the collection short name, so the binary does not end up in the plugins directory:

| Platform | Path of the binary in the agent |
| --- | --- |
| Linux | `/etc/pandora/collections/<short-name>/pandora_logparser` |
| Windows | `%ProgramFiles%\pandora_agent\collections\<short-name>\pandora_logparser.exe` |

On Linux `/etc/pandora/collections` is the same directory as `/usr/share/pandora_agent/collections`.

Because the path carries the short name, the `module_plugin` line must use the full path:

```
module_plugin /etc/pandora/collections/<short-name>/pandora_logparser --dir /var/log/myapp --name-regex '.+\.log' --idx-dir /var/tmp/pandora-logparser
```

The console keeps each collection in sync with an MD5 hash: when the collection changes in the console, the agent replaces its copy and discards any local modification. With remote configuration enabled the agent also overwrites its local `pandora_agent.conf` with the configuration stored in the console, so register the module from the console rather than editing the file on the agent.

## Configure

### Register the plugin in the agent

Add a `module_plugin` block to the agent configuration file. The agent runs the plugin at its own interval and attaches the emitted log modules to itself:

```
module_begin
module_plugin /etc/pandora/plugins/pandora_logparser --dir /var/log/myapp --name-regex '.+\.log' --content-regex '(?i)error|critical' --source-type app_errors --idx-dir /var/tmp/pandora-logparser
module_end
```

The block needs no `module_name`: the plugin generates its own modules and the agent appends them unchanged, so a name there would not name anything you see in the console. The agent only uses it in its own log messages, and derives one when the directive is absent.

The first execution produces no data: the plugin records each matching file at its current end. Later executions capture only the new matching lines.

Always quote options that contain `*`, `?`, `|` or other shell metacharacters, for example `'.+\.log'` or `'(?i)error'`, so that the shell does not expand them. That is Linux shell quoting; the Windows agent runs the command through `cmd.exe`, where the rules are different. See [Windows: non-ASCII values and shell metacharacters](#windows-non-ascii-values-and-shell-metacharacters).

### Indexes and the source type

Each log file has one index per source type. The `--source-type` value is part of the identity of that index, which has three consequences:

- Two modules that read the same log file must use different `--source-type` values. If they share it, they share the index and only the module that runs first sees the new lines.
- Changing the `--source-type` of an existing module makes that module start again at the end of the file. Everything written since the last run of the previous source type is skipped.
- The `source` field of the generated log modules carries the `--source-type` value verbatim, so it also identifies the data origin in Pandora FMS.

Do not reuse a `--source-type` value for a different log file and filter combination unless you intend to share the read position.

### Several modules over the same files

Define one `module_plugin` block per filter and give each block its own `--source-type`:

```
# Module for errors
module_begin
module_plugin /etc/pandora/plugins/pandora_logparser --dir /var/log/myapp --name-regex '.+\.log' --content-regex '(?i)error' --source-type app_errors --idx-dir /var/tmp/pandora-logparser
module_end

# Module for warnings
module_begin
module_plugin /etc/pandora/plugins/pandora_logparser --dir /var/log/myapp --name-regex '.+\.log' --content-regex '(?i)warn' --source-type app_warnings --idx-dir /var/tmp/pandora-logparser
module_end
```

### Configuration file

Use `--config <path>` to read the options from a UTF-8 file instead of, or in addition to, the command line:

```
dir = /var/log/myapp
name_regex = .+\.log
content_regex = (?i)error
source_type = app_errors
idx_dir = /var/tmp/pandora-logparser
```

File format:

- One `key = value` per line. The valid keys are `dir`, `name_regex`, `content_regex`, `content_regex_base64`, `entry_start_regex`, `entry_start_regex_base64`, `entry_end_regex`, `entry_end_regex_base64`, `source_type`, `idx_dir`, `max_line_bytes` and `max_entry_bytes`.
- Whitespace around `=` is ignored and the value is trimmed. A pattern that must begin or end with a space uses the escape `\x20`.
- `#` starts a comment only at the beginning of a line, so a value may contain `#`. Blank lines are ignored.
- A UTF-8 BOM and CR/LF line endings are accepted.
- The file may be partial: a key that is not present keeps its built-in default.
- An unknown key, a duplicate key, an empty value, or a line without `=` is an error, and the run stops. The key `config` is rejected because recursion is not supported.
- The configuration file must not exceed 4 MiB.

Precedence:

- An option set explicitly on the command line wins per key over the value in the configuration file. An explicit `--name-regex '.*'` is still an explicit choice.
- The content, entry start and entry end patterns are each resolved as an independent group. When the command line provides `--content-regex` or `--content-regex-base64`, the `content_regex` and `content_regex_base64` keys of the file are ignored entirely. The same rule applies to `--entry-start-regex`/`--entry-start-regex-base64` and to `--entry-end-regex`/`--entry-end-regex-base64`.
- Two pattern sources inside the same layer are an error: two command-line options for the same pattern, or both keys of the same pattern in the file (for example `content_regex` and `content_regex_base64`).
- With no source at all, the content pattern defaults to `.*` and the entry start and end patterns remain unset, so there is no delimiter on that side. At least one option source must provide `dir`.

### Multi-line entries

By default the plugin treats every physical line as a separate entry. To capture and filter multi-line entries such as XML documents or stack traces, configure an entry start pattern, an entry end pattern, or both.

| Start pattern | End pattern | Entry boundaries |
| --- | --- | --- |
| Unset | Unset | Line-by-line mode: every line is an entry, as in previous versions. |
| Set | Unset | An entry starts on a line that matches the start pattern and ends on the line before the next line that matches the start pattern. |
| Set | Set | An entry starts on a line that matches the start pattern and ends on the first line that matches the end pattern, which is included in the entry. |
| Unset | Set | An entry starts on the first line after the previous closing line and ends on the first line that matches the end pattern, which is included in the entry. |

Pattern resolution:

- The content, entry start and entry end patterns are independent groups and follow the same precedence rules described in [Configuration file](#configuration-file).
- Each pattern accepts a command-line option, a Base64 command-line option or its corresponding configuration file keys. Two sources in the same layer for the same pattern are an error.
- Base64 accepts the standard and URL-safe alphabets, padded or unpadded. The decoded value must be valid UTF-8 and must not be empty after removing a leading BOM and trailing CR/LF bytes. The decoded pattern is never printed in error messages.

How entries are filtered and encoded:

- The lines of an entry are joined with real `\n` characters, and the content pattern is applied to the complete entry instead of each individual line.
- After the content filter matches, internal newlines of the entry are encoded as the literal `{{\n}}` before Base64 encoding. The Pandora FMS server has decoded this marker since #20254 and Log Viewer displays these multi-line entries. An entry with a single line has no internal newline and is emitted unchanged, without the marker.
- Lines outside an entry, such as text before the first start line, are ignored.

Pending entries and edge cases:

- An entry that has not been closed is not emitted. The index does not advance past its first line, so the next run continues reading and completing it.
- With a start pattern and no end pattern, the last entry of a file is retained until a new start line appears. Configure an end pattern as well when the log has a reliable terminator.
- If a new start line appears while an entry is still open, the previous entry is closed on the line before the new start and emitted if it matches. The plugin writes a single summary warning per file and run.
- An entry larger than `--max-entry-bytes` is discarded with a warning and consumed through its closing line. The plugin then continues with the next entry.
- Existing installations that do not configure entry start or end patterns keep the same output. Existing index files are reused without migration.

Example with an XML log that contains stack trace lines:

```xml
<event>
  <level>ERROR</level>
  <message>Connection refused</message>
  <stack>main.go:42</stack>
</event>
<event>
  <level>INFO</level>
  <message>Started</message>
</event>
```

With the following configuration, every `<event>` element is one entry and only entries whose level is `ERROR` are emitted:

```
dir = /var/log/myapp
name_regex = .+\.log
entry_start_regex = ^<event>
entry_end_regex = ^</event>$
content_regex = (?i)<level>ERROR</level>
source_type = app_errors
idx_dir = /var/tmp/pandora-logparser
```

The same options on the command line:

```bash
pandora_logparser --dir /var/log/myapp --name-regex '.+\.log' --entry-start-regex '^<event>' --entry-end-regex '^</event>$' --content-regex '(?i)<level>ERROR</level>' --source-type app_errors --idx-dir /var/tmp/pandora-logparser
```

For the matching entry, the text decoded from `data` looks like this before it is Base64 encoded:

```
<event>{{\n}}  <level>ERROR</level>{{\n}}  <message>Connection refused</message>{{\n}}  <stack>main.go:42</stack>{{\n}}</event>
```

A stack trace log is delimited in the same way, for example with `entry_start_regex = ^[0-9]{4}-[0-9]{2}-[0-9]{2}[ T]` and `entry_end_regex = ^$` when a blank line terminates each entry.

### Windows: non-ASCII values and shell metacharacters

The plugin has no encoding problem of its own. On Windows, Go reads the command line through the wide-character API and converts it to UTF-8, and the plugin reads log files and configuration files as UTF-8. The corruption happens before the plugin starts.

The Windows agent runs every `module_plugin` as `cmd.exe /c "<command>"` and converts the command line from UTF-8 to the ANSI code page of the system. Non-ASCII text does not survive that conversion, so the plugin never receives the text you wrote.

The two failure modes are not equally visible:

| Value | Symptom |
| --- | --- |
| `dir` | The path does not exist after the conversion. The run fails with exit status `1`. |
| `content_regex`, `name_regex`, `entry_start_regex`, `entry_end_regex` | The pattern compiles and never matches. The run succeeds, prints nothing and captures no data. |

The second case is the dangerous one: nothing fails, so a non-ASCII pattern looks correct in the configuration while it quietly captures nothing.

#### Metacharacters of cmd.exe

The command also passes through `cmd.exe`, so its metacharacters stay active. Single quotes are not quoting characters for `cmd.exe`, so they never protect a pattern:

```
module_plugin ... --content-regex '(?i)error|critical' ...
```

```
'critical'' is not recognized as an internal or external command
```

Double quotes inside the pattern do protect it, because they survive the outer quotes the agent adds around the whole command. `%` is the exception, because `cmd.exe` expands it before the plugin starts:

| Pattern contains | Without quotes | With double quotes |
| --- | --- | --- |
| <code>&#124;</code> | fails, exit status `255` | works |
| `&` | fails, exit status `1` | works |
| `<` | fails, exit status `1` | works |
| `>` | **fails silently**, exit status `0` | works |
| `^` | **fails silently**, exit status `0` | works |
| a lone `%` | works | works |
| `%NAME%` | **fails silently** | **fails silently** |

A silent failure is the dangerous case: the run reports success, the plugin receives a truncated pattern, and it then captures lines the pattern you wrote would never match. `^` is the sharpest example, because it is the anchor at the start of patterns such as `^ERROR`: unprotected, the anchor disappears and the pattern matches anywhere in the line.

The two `%` rows are consistent: `cmd.exe` only expands a name between two percent signs, and double quotes do not prevent that expansion.

Only the configuration file and Base64 avoid every case above. Use one of them whenever a pattern contains any of these characters.

#### Passing non-ASCII values

Only the first of these routes works for a path.

**Configuration file (`--config`)** — the only route for a non-ASCII `dir`. The command line carries only the path to the file, which must be ASCII, and the values inside the file are read as UTF-8 from disk, so they never travel through the code page conversion:

```
dir = C:\registros_日本語_Ошибка
content_regex = (?i)error|critical
source_type = app_errors
```

```
module_plugin "%ProgramFiles%\pandora_agent\util\pandora_logparser.exe" --config "C:\ProgramData\PandoraFMS\logparser.conf"
```

**Base64 (`--content-regex-base64`, `--entry-start-regex-base64`, `--entry-end-regex-base64`)** — for the content and entry delimiter patterns. Base64 is ASCII and carries no shell metacharacter, so it avoids both the code page and `cmd.exe`. Generate the value from the UTF-8 bytes of the pattern:

```bash
printf '%s' 'Ошибка' | base64
```

That command prints `0J7RiNC40LHQutCw`. On Windows, use PowerShell:

```powershell
[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes('Ошибка'))
```

**Unicode escapes (`\x{...}`)** — keeps the command line ASCII without a configuration file. The Go regular expression engine resolves them, so they are valid in `--content-regex`, `--name-regex`, `--entry-start-regex` and `--entry-end-regex`:

```
--content-regex '\x{041E}\x{0428}\x{0418}\x{0411}\x{041A}\x{0410}'
```

An escape works inside a regular expression only. There is no escape syntax for a path: `\x{...}` in `--dir` is the name of a literal directory.

#### What does not work

- Non-ASCII text on the command line. The agent converts it before the plugin starts, so `--dir` fails with exit status `1` and `--content-regex` or an entry regex fails silently.
- Writing the values in the ANSI code page inside `pandora_agent.conf`. The agent reads the command line as UTF-8 and converts it to ANSI, so ANSI bytes are already corrupted before that conversion.
- Single quotes around a pattern that contains any of the metacharacters above. `cmd.exe` does not treat single quotes as quoting, so the pattern is split and the run fails.
- A pattern containing `%NAME%`. `cmd.exe` expands it before the plugin starts and double quotes do not prevent it, so no command-line form works. Use the configuration file.

## Verify

Confirm the plugin works before wiring it into the agent. The example uses a fresh directory.

1. Create the log file and run the plugin once:

```bash
touch /var/log/myapp/app.log
pandora_logparser --dir /var/log/myapp --name-regex '.+\.log' --content-regex '(?i)error' --source-type app_errors --idx-dir /var/tmp/pandora-logparser
```

The first run prints nothing and exits with status `0`: it has recorded the file at its current end.

2. Append a matching line:

```bash
printf 'ERROR: disk full\n' >> /var/log/myapp/app.log
```

3. Run the plugin again:

```bash
pandora_logparser --dir /var/log/myapp --name-regex '.+\.log' --content-regex '(?i)error' --source-type app_errors --idx-dir /var/tmp/pandora-logparser
```

It now prints one `log_module` entry:

```xml
<log_module>
  <source><![CDATA[app_errors]]></source>
  <data>&#34;RVJST1I6IGRpc2sgZnVsbA==&#34;</data>
  <encoding>base64</encoding>
</log_module>
```

4. Decode the value of `data` to confirm the captured text:

```bash
printf 'RVJST1I6IGRpc2sgZnVsbA==' | base64 -d
```

```
ERROR: disk full
```

A third run with no new lines prints nothing and exits with status `0`. Files with no new matching lines produce no entry, and a run in which nothing matches writes nothing to standard output at all.

## Understand the results

### Incremental reading

The plugin keeps one index per log file and source type in `--idx-dir`. The index records the byte offset where reading stopped.

When the plugin encounters a log file for the first time it records the file at its current end and captures nothing, so historical content is never dumped. On later runs it reads from the recorded offset and processes only the new lines.

Removing or losing an index makes that log file start again at end-of-file: the next run records the file at its current end and skips the lines already written.

The scan is not recursive. Only the files directly inside `--dir` are considered, and subdirectories are ignored.

### Rotation and truncation

The plugin detects when a log file has been replaced or truncated:

- If the file was renamed and a new file was created under the same name, the plugin detects the new file and reads it from the beginning.
- If the file is smaller than the saved position, the plugin restarts the read from the beginning.

### Index maintenance

On every run the plugin removes indexes whose log file no longer exists, which prevents the index directory from growing with entries for deleted logs. It never touches index files that it does not own.

### Matching model

- By default, matching is applied to each physical line of the log. When entry start or end patterns are configured, lines are grouped into entries and the content pattern is matched against the complete entry, with its lines joined by newlines. See [Multi-line entries](#multi-line-entries).
- Matching is case-sensitive. A pattern that should ignore case needs an explicit `(?i)`, as in `(?i)error`.
- Without entry delimiters, a multi-line entry such as a stack trace is captured as separate line fragments and cannot be matched as a whole. Configure `--entry-start-regex` and `--entry-end-regex` to capture it as one entry.
- The text is treated as UTF-8. UTF-16 and platform code pages are not decoded, so a UTF-8 pattern does not match a log file written in another encoding.
- A leading UTF-8 BOM in a log file is removed before matching, so `^` anchors still apply to the first line.

### Output

For every scanned file that has new matching lines or entries, the plugin emits one `log_module` entry:

| Field | Content |
| --- | --- |
| `source` | The value of `--source-type`, verbatim. It identifies the data origin in Pandora FMS. |
| `data` | The matched text, encoded in Base64, between double quotes. In multi-line mode, internal newlines of an entry are encoded as the literal `{{\n}}` before Base64; single-line entries carry no marker. The XML serializer writes each quote as `&#34;`. |
| `encoding` | Always `base64`. |

The plugin creates no numeric or status module: log modules are its only output.

## Operate and troubleshoot

### Run the plugin manually

The plugin takes every option on the command line:

```
pandora_logparser --dir <path> [options]
pandora_logparser --config <path> [options]
```

Capture all new lines from `.log` files:

```bash
pandora_logparser --dir /var/log/myapp --name-regex '.+\.log' --idx-dir /var/tmp/pandora-logparser
```

Filter only the lines that match a pattern:

```bash
pandora_logparser --dir /var/log/myapp --name-regex '.+\.log' --content-regex '(?i)error' --source-type app_errors --idx-dir /var/tmp/pandora-logparser
```

Filter by file name and content with a custom index directory:

```bash
pandora_logparser --dir /opt/app/logs --name-regex 'access.*\.log' --content-regex '^50[023]' --source-type http_errors --idx-dir /var/tmp/pandora-logparser
```

Capture and filter complete multi-line XML entries:

```bash
pandora_logparser --dir /var/log/myapp --name-regex '.+\.log' --entry-start-regex '^<event>' --entry-end-regex '^</event>$' --content-regex '(?i)<level>ERROR</level>' --source-type app_errors --idx-dir /var/tmp/pandora-logparser
```

Read every option from a configuration file:

```bash
pandora_logparser --config /etc/pandora/logparser.conf
```

### Diagnostics and exit status

The plugin has no verbose or debug option. Standard output carries only the generated XML, and every diagnostic goes to standard error, so redirecting the two streams separately keeps the data clean.

Warnings are issued when an index cannot be resolved or created, when an index cannot be loaded, when orphan cleanup fails, when a line is skipped for exceeding `--max-line-bytes`, when an entry is discarded for exceeding `--max-entry-bytes`, and when a new entry start line closes an entry that was still open (one summary warning per file and run). Errors are issued when a directory or a log file cannot be read, when a log module cannot be built, and when an index cannot be saved.

The exit status is `0` for a successful run or for `--help`, and `1` for invalid input or for a processing error.

### Limits

- A line longer than `--max-line-bytes` is skipped with a warning and the file keeps working. The default is `1048576` bytes.
- An entry larger than `--max-entry-bytes` is discarded with a warning and consumed through its closing line, and processing continues with the next entry. By default `--max-entry-bytes` equals `--max-line-bytes` (`1048576` bytes).
- An entry that is not closed is not emitted and is retried on the next run. With only a start pattern, the last entry of a file waits for a new start line; configure an end pattern when the log has a reliable terminator.
- A file that does not end with a newline keeps its trailing partial line unread until the terminator arrives. A line that is never terminated is never emitted.
- The plugin validates at most the 64 KiB immediately before the saved offset. An in-place rewrite that leaves the file identity, the size and those bytes unchanged is not detected.
- Only UTF-8 is decoded.
- The plugin is not recursive and ignores subdirectories.

### Troubleshooting

| Symptom | Likely cause | Check |
| --- | --- | --- |
| No output on the first run | Expected behaviour: the index records each file at its end. | Append a matching line and run the plugin again. |
| A module never produces data | Another module uses the same `--source-type` over the same file, or the source type was changed and the index restarted at end-of-file. | Give each module its own `--source-type`; see [Indexes and the source type](#indexes-and-the-source-type). |
| A pattern that worked elsewhere matches nothing | Matching is case-sensitive, or the log file is not UTF-8. | Add `(?i)` if case must be ignored; confirm the file encoding. |
| A non-ASCII pattern matches nothing on Windows | The agent converted the command line to the ANSI code page before the plugin started. | Put the value in the configuration file, or use `--content-regex-base64`, `--entry-start-regex-base64` or `--entry-end-regex-base64`; see [Windows: non-ASCII values and shell metacharacters](#windows-non-ascii-values-and-shell-metacharacters). |
| A module whose pattern has an alternation never runs on Windows | `cmd.exe` splits the command at the bare pipe. | Move the pattern to the configuration file or pass it in Base64. |
| A line is missing from the output | The line exceeds `--max-line-bytes`, or it was still unterminated when the plugin ran. | Check the warning on standard error; raise `--max-line-bytes` if needed. |
| A multi-line entry is missing or incomplete | The entry was not closed when the plugin ran, or it exceeded `--max-entry-bytes` and was discarded. | Check the warnings on standard error; configure an end pattern with `entry_end_regex` if the log has a reliable terminator, or raise `--max-entry-bytes`. |
| `error: --dir is required unless the config file provides dir` | Neither the command line nor the configuration file provides a directory. | Pass `--dir`, or add `dir` to the configuration file. |
| A very long pattern is rejected or truncated on Windows | The Windows command line has a length limit and Base64 inflates the pattern. | Put the pattern in the configuration file. |

## Reference

### Command-line options

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `--dir <path>` | Yes, unless the configuration file provides `dir` | — | Directory to scan for log files. The scan is not recursive. |
| `--config <path>` | No | — | Read the parameters from a UTF-8 configuration file. |
| `--name-regex <regex>` | No | `.*` | Regular expression to filter file names. |
| `--content-regex <regex>` | No | `.*` | Regular expression to filter log lines. Conflicts with `--content-regex-base64`. |
| `--content-regex-base64 <value>` | No | — | Base64 value that decodes to the content regular expression. Conflicts with `--content-regex`. |
| `--entry-start-regex <regex>` | No | — | Regular expression that starts a multi-line entry. When unset, no start delimiter is used. Conflicts with `--entry-start-regex-base64`. |
| `--entry-start-regex-base64 <value>` | No | — | Base64 value that decodes to the entry start regular expression. Conflicts with `--entry-start-regex`. |
| `--entry-end-regex <regex>` | No | — | Regular expression that ends a multi-line entry; the matching line is included. When unset, no end delimiter is used. Conflicts with `--entry-end-regex-base64`. |
| `--entry-end-regex-base64 <value>` | No | — | Base64 value that decodes to the entry end regular expression. Conflicts with `--entry-end-regex`. |
| `--source-type <name>` | No | `syslog` | Value of the `source` field of the generated log modules and part of the index identity. An empty value falls back to `syslog`. |
| `--idx-dir <dir>` | No | Temporary directory of the operating system | Directory where the index files are stored. It is created if it does not exist. |
| `--max-line-bytes <n>` | No | `1048576` | Maximum accepted log line size in bytes. Must be a positive integer. |
| `--max-entry-bytes <n>` | No | Same as `--max-line-bytes` (`1048576`) | Maximum accepted size of a multi-line entry in bytes. Must be a positive integer. |
| `-h`, `--help` | No | — | Print the help and exit with status `0`. |

### Configuration file keys

| Key | Default | Description |
| --- | --- | --- |
| `dir` | — | Directory to scan. Equivalent to `--dir`. |
| `name_regex` | `.*` | Equivalent to `--name-regex`. |
| `content_regex` | `.*` | Equivalent to `--content-regex`. |
| `content_regex_base64` | — | Equivalent to `--content-regex-base64`. |
| `entry_start_regex` | — | Equivalent to `--entry-start-regex`. |
| `entry_start_regex_base64` | — | Equivalent to `--entry-start-regex-base64`. |
| `entry_end_regex` | — | Equivalent to `--entry-end-regex`. |
| `entry_end_regex_base64` | — | Equivalent to `--entry-end-regex-base64`. |
| `source_type` | `syslog` | Equivalent to `--source-type`. |
| `idx_dir` | Temporary directory of the operating system | Equivalent to `--idx-dir`. |
| `max_line_bytes` | `1048576` | Equivalent to `--max-line-bytes`. It must be a valid integer. |
| `max_entry_bytes` | Same as `max_line_bytes` (`1048576`) | Equivalent to `--max-entry-bytes`. It must be a valid integer. |

`content_regex` and `content_regex_base64` cannot both be present in the same file. Neither can `entry_start_regex` and `entry_start_regex_base64`, or `entry_end_regex` and `entry_end_regex_base64`.

### Regular expression syntax

Patterns accept the common regular expression constructions, including `(?i)` for case-insensitive matching, POSIX classes such as `[[:digit:]]`, hexadecimal escapes such as `\x20`, and Unicode escapes such as `\x{041E}`. Lookaround is not supported: a pattern such as `a(?=b)` is rejected.

Examples for the file name filter:

```
.+\.log              → only files with the .log extension
access.*\.log        → files that start with "access" and end in ".log"
(app|sys)\.log       → files named "app.log" or "sys.log"
```

Examples for the content filter:

```
(?i)error                → lines containing "error", ignoring case
(?i)error|critical|fail  → lines containing error, critical or fail
^ERROR                   → lines that start with ERROR
[0-9]{3}\s               → lines with a three-digit code followed by a space
```

Examples for the entry delimiter patterns:

```
^<event>          → lines that start an XML <event> element
^</event>$        → lines that close it
^\d{4}-\d{2}-\d{2} → lines that start with a date, such as a stack trace header
^\s*$             → blank lines, such as a stack trace terminator
```

`--content-regex-base64`, `--entry-start-regex-base64` and `--entry-end-regex-base64` accept the standard and URL-safe Base64 alphabets, padded or unpadded, and must decode to valid UTF-8 and a non-empty value after a leading BOM and trailing CR/LF bytes are removed. A decoded pattern is not printed in error messages. To pass non-ASCII values through the Windows agent, see [Windows: non-ASCII values and shell metacharacters](#windows-non-ascii-values-and-shell-metacharacters).
