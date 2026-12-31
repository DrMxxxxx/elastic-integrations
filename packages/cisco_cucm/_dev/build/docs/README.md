{{ generatedHeader }}

# Cisco Unified Communications Manager Integration for Elastic

## Overview

This integration collects data from Cisco Unified Communications Manager (CUCM, the call control server) and stores it in Elasticsearch. Nine dashboards show failed or poor calls, who changed what and cluster health.

Switch off every input you do not use: Fleet asks for the settings of each enabled input.

- **Logs**: SDL trace, call log and audit log files from a local folder, and remote syslog (UDP and TCP). The syslog inputs are off by default; switch them on once CUCM sends to the Agent and the listen address is set.
- **Metrics**: alerts (RTMT, the Real-Time Monitoring Tool), service status, device inventory and performance counters (PerfMon), over HTTPS.

A preview stream works, but its fields are not yet checked on real data and may change later. `logs-cisco_cucm.cti` stores each CTI Manager record unparsed. `logs-cisco_cucm.calllog_live` is off by default, reads only the call log files in the folder `live/`, and deletes none of them.

Cisco and Cisco Unified Communications Manager are trademarks or registered trademarks of Cisco Systems, Inc. and/or its affiliates. This integration is not affiliated with or endorsed by Cisco.

### Compatibility

- **Elastic**: Elastic Stack and Kibana 9.6.0 or later, on the Basic license. Elastic Cloud Serverless is not tested.
- **Elastic Agent**: 9.6.0 or later, tested with 9.6.0. The streams `sdl`, `calllog`, `audit_app` and `audit_os` tell their files apart by the setting [File identity](#file-identity).
- **CUCM**: version 15.0.1 was tested.
- **File layout**: the input **Logs: SDL trace, call log and audit log files** reads the folder layout below.

### How it works

The metrics input only reads from CUCM. The file input deletes each file after reading.

## What data does this integration collect?

| Data stream | Source | Content |
|---|---|---|
| `logs-cisco_cucm.syslog` | CUCM syslog | CUCM messages, for example a device that unregistered |
| `metrics-cisco_cucm.alert_state` | CUCM metrics, every 5 minutes by default | State of each RTMT alert |
| `logs-cisco_cucm.alert_log` | CUCM metrics, every 30 seconds by default | Each time an alert was raised |
| `metrics-cisco_cucm.system` | CUCM metrics, every 30 seconds by default | Per node: CPU, memory, calls, phones, replication |
| `metrics-cisco_cucm.service` | CUCM metrics, every 60 seconds by default | Status and uptime of each CUCM service |
| `metrics-cisco_cucm.device` | CUCM metrics, every 5 minutes by default | Each device with its registration status, node and IP address. The latest state is in `metrics-cisco_cucm_latest.device` |
| `logs-cisco_cucm.sdl` | SDL trace files | Trace records of CUCM services |
| `logs-cisco_cucm.sip` | SDL trace files, routed | SIP call signalling |
| `logs-cisco_cucm.dna` | SDL trace files, routed | How CUCM routed a dialled number |
| `logs-cisco_cucm.cdr` | SDL trace files, routed | Call Detail and Call Management Records of each call |
| `logs-cisco_cucm.cti` (preview) | SDL trace files, routed | Records of the CTI Manager |
| `logs-cisco_cucm.calllog` | Call log files | One line for each step of call processing |
| `logs-cisco_cucm.calllog_live` (preview, off by default) | Call log files in `live/` | The growing call log, before CUCM closes the file |
| `logs-cisco_cucm.audit_os` | OS audit log files | Linux audit records: logins, credential changes, commands |
| `logs-cisco_cucm.audit_app` | Application audit log files | What users do in CUCM applications |
| `logs-cisco_cucm.file_header` | Head line of SDL, AuditApp and call log files | Data about each file and the service that wrote it |

The data contains user names, IP addresses, phone numbers and device names.

- **`audit_os` stores every audit record unchanged**, including the full process command line (the `PROCTITLE` record, in `cisco_cucm.audit_os.fields` and in `message`). A password typed on a command line is stored too. Restrict read access to `logs-cisco_cucm.audit_os-*`.
- **`device` stores the user logged in to a device** in `cisco_cucm.device.user` (`LoginUserId`). This is personal data.

The package sets a 7-day retention for `device`, `alert_state` and `service` and no access rules; log streams use `logs` and `system` uses `metrics`, the stack's default policies. For another retention, add an ILM policy in a component template, for example `logs-cisco_cucm.cdr@custom` for one stream. Restrict who can read `logs-cisco_cucm.*` and `metrics-cisco_cucm.*` with Kibana roles and spaces.

## What do I need to use this integration?

- **Syslog**: CUCM sends its remote syslog to the Elastic Agent. The listeners have no authentication or TLS, so allow only the CUCM nodes in a firewall.
- **Metrics**: an HTTPS path on port 8443 from the Elastic Agent to the publisher and the fallback subscriber, and a read-only CUCM application user (see step 2 below).
- **Logs**: a folder with the layout below, which the Elastic Agent can read and, except in `live/`, delete from. How the files get there does not matter. One way is [cucm-downloader](https://github.com/DrMxxxxx/cucm-downloader) (Docker image [`drmxxxxx/cucm-downloader`](https://hub.docker.com/r/drmxxxxx/cucm-downloader)), which fetches them from CUCM into this layout.

### File layout

The default paths start at `/data`:

| Stream | Default path |
|---|---|
| `sdl` | `/data/logs/*/*/*/*/**/SDL*` |
| `calllog` | `/data/logs/*/*/CiscoCallManager/*/calllogs_*.txt` |
| `calllog_live` | `/data/live/*/*/CiscoCallManager/calllogs_*~g*.txt` |
| `audit_app` | `/data/logs/*/*/CiscoAuditLogs/*/AuditApp/Audit*.log` |
| `audit_os` | `/data/logs/*/*/CiscoAuditLogs/*/vos/vos-audit.log.*` and `/data/logs/*/*/CiscoAuditLogs/*/vos/vos-audit.log~*` |

### File identity

The setting **File identity** of the file streams says how the Agent tells files apart:

- **Path (cucm-downloader)**, the default. The Agent identifies a file by its path. Safe only if the tool that fills the folder never reuses a path that the Agent has deleted. The cucm-downloader 0.9.0 or later keeps this rule; upgrade older versions before you use Path.
- **Fingerprint (other tools)**. The Agent identifies a file by the hash of its first 1,024 bytes; while a file is shorter, by its raw bytes. Choose it when another tool may reuse a path that it has just read and deleted.

Another tool that fills the folder must keep the layout above and store only complete files.

**Repeated records.** A file can come back under its path with the same content and is read again. `sdl` and `audit_app` build the document ID from the file path, the position in the file and the line, `calllog` from the cluster, the node and the line, so these streams refuse the repeated records. `audit_os` has no document ID and can store a repeated record twice. Changing the setting from Fingerprint to Path also makes the Agent read the files still in the folder again. Changing it from Path to Fingerprint keeps the Agent's state.

## How do I deploy this integration?

### Agent-based deployment

Elastic Managed deployment is not supported.

Install one Elastic Agent per cluster ([Install Elastic Agent](https://www.elastic.co/docs/reference/fleet/install-elastic-agents)). Two Agents with the same metrics settings double the load on CUCM.

### Set up steps in CUCM

1. Set the remote syslog destination of each CUCM node to the Elastic Agent host and listen port.
2. Create a dedicated application user for the metrics input, with no write roles. Put it in two access control groups:
   - **Standard CCM Read Only**, with the roles **Standard CCMADMIN Read Only**, **Standard CCM Admin Users** and **Standard SERVICEABILITY Read Only**.
   - Optional: **AXL Read Only**, with the role **Standard AXL Read Only API Access**. The package does not use AXL today; the group is for later AXL features and is not tested with this package.

   The tested user works for all metrics calls to the publisher, with the first group above. Roles with fewer rights are untested.
3. If CUCM sends RTMT alerts by syslog, set **Alerts via syslog** to on in every policy, if you run several.
4. For the call routing panel, set the service parameter **Digit Analysis Complexity** of the service Cisco CallManager (group **System**, in **System > Service Parameters**) to `TranslationAndAlternatePatternAnalysis`. The default is `StandardAnalysis`.

### Set up steps in Kibana

1. In Fleet, add **Cisco Unified Communications Manager** to an Agent policy.
2. Keep the inputs you need and switch off the others. To receive syslog, switch on **Logs: syslog over UDP** or **Logs: syslog over TCP** and set the listen address.
3. Set these values and save.

| Setting | Default | Set it to |
|---|---|---|
| Cluster name | none | One stable name. It must equal the cluster folder name in the file layout. |
| Publisher URL | none | The HTTPS address of the publisher, for example `https://cucm-pub.example.com`. |
| Fallback URL | empty | The HTTPS address of one subscriber, used when the publisher is down. |
| Username, Password | none | The read-only CUCM user. The password is stored as a secret. |
| SSL configuration | `verification_mode: full` | See below. |
| Time zone of the nodes | `UTC` | The CUCM node time zone, for example `Europe/Berlin`. Use the same value in both call log streams. |
| Paths | The default paths above | Change only if your folder is elsewhere. Keep the paths of the SDL, call log and audit streams apart, otherwise two streams read the same file. |
| File identity | Path (cucm-downloader) | Keep it for the cucm-downloader. Choose Fingerprint (other tools) only for another tool that fills the folder. See [File identity](#file-identity). |
| Listen address, Listen port | `localhost`, `5514` | Use `0.0.0.0` (all interfaces) or the address of the Elastic Agent host, so that CUCM can reach it. Port 5514 is used for UDP and for TCP. CUCM sends to port 514, so forward 514 to the listen port, for example with a port mapping. |
| Alerts via syslog | off | The same value in every CUCM policy, if you run several. Off: RTMT alert lines from syslog are dropped and the alert log is read. On: they arrive by syslog. |

**SSL configuration.** Keep `verification_mode: full` if the CUCM certificate lists the publisher host name. If that check fails, copy the Tomcat CA certificate to the Elastic Agent host in PEM format and set:

```yaml
verification_mode: certificate
certificate_authorities:
  - /etc/ssl/certs/cucm-tomcat-ca.pem
```

Never set `verification_mode: none`.

**Installing user.** The transforms that build the latest views run with the API key of the user who installs or upgrades the package. Use a dedicated technical user, not a personal account, and leave **Keep integration policies up to date** off. The user needs:

- Kibana: `Integrations: All` and `Agent Policies: All`.
- Elasticsearch: `manage_transform`, `read` and `view_index_metadata` on `logs-cisco_cucm.*` and `metrics-cisco_cucm.*`, `read`, `index`, `create_index` and `manage` on `logs-cisco_cucm_latest.*` and `metrics-cisco_cucm_latest.*`, and `delete` on `logs-cisco_cucm_latest.*` and `metrics-cisco_cucm_latest.*`. The transforms delete old documents from these indices ([transform setup](https://www.elastic.co/docs/explore-analyze/transforms/transform-setup)).

If the user loses a privilege or is deleted, the transforms stop.

**Retention of the latest indices.** The `logs-cisco_cucm_latest.*` and `metrics-cisco_cucm_latest.*` indices are plain indices, so no ILM policy applies. Transforms with a retention policy delete their old documents themselves: `alert_state` after 20 minutes, `service` and `system` after 15 minutes, `device` and `digit_analysis` after 7 days. The call list `logs-cisco_cucm_latest.call` has no retention policy, on purpose. To delete old calls, run a [delete by query](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-delete-by-query) as a user with the `delete` privilege, for example for calls older than 90 days:

```
POST logs-cisco_cucm_latest.call/_delete_by_query
{ "query": { "range": { "@timestamp": { "lt": "now-90d" } } } }
```

A call with a call management record but no call detail record has no `@timestamp`, and this query does not delete it.

### Validation

1. Check in Fleet that the Elastic Agent is healthy.
2. In Discover, search for `data_stream.dataset : cisco_cucm.*`. Documents should arrive, and few should have `event.kind: pipeline_error`.
3. Open **[Metrics Cisco CUCM] Cluster**.
4. For the input **Logs: SDL trace, call log and audit log files**, place one closed file in the layout above, and check that it is ingested and deleted.

## Troubleshooting

### Log files

- **No data and no message.** Check the rights of the Elastic Agent on the folder.
- **Times off by whole hours.** Check **Time zone of the nodes**.
- **A file is not read to its end or not deleted.** Check that the file ends with a line feed.
- **`event.kind: pipeline_error`.** Search `error.message` for the tag of the failed step. A path outside the layout gives this error.

### Syslog

- **No messages.** Check the listen address, the listen port, the port mapping and the firewall.
- **No RTMT alert lines.** With **Alerts via syslog** off, they are dropped by design.
- **No `host.name`.** The tag `forwarded` removes it. Remove the tag to keep it.

### CUCM metrics

Each failed poll writes an error event, found with `error.code: *`.

- **`config_error`**: a setting is not valid. No request is sent.
- **`http_error`**: CUCM answered with a 4xx status, for example 401 for a wrong user name or password.
- **`request_error`**: no answer, for example a refused connection, a timeout or a TLS failure.
- **`ast_error`**: CUCM answered with HTTP 200 and a non-zero return code, for example a user without enough roles.
- **`perfmon_*` codes** (system stream), for example `perfmon_rate_limited`.

### Failure store

Where the failure store is not enabled, a document that Elasticsearch refuses is lost, although its file has been deleted. Since Elastic Stack 9.2 the built-in template for `logs-*-*` enables it for the log data streams; tested with 9.6.0 for `logs-cisco_cucm.*`. The metric data streams (`metrics-cisco_cucm.*`) need the setting in step 2. The package cannot switch the failure store on. The steps follow the [failure store documentation](https://www.elastic.co/docs/manage-data/data-store/data-streams/failure-store). The cluster setting for the metric data streams is tested with 9.6.0.

1. Check the state: `GET _data_stream/metrics-cisco_cucm.*`. Each data stream shows `failure_store.enabled`.
2. Enable it for one metric data stream with `PUT _data_stream/<name>/_options` and the body `{"failure_store": {"enabled": true}}`. For all matching streams, set the persistent cluster setting `data_streams.failure_store.enabled`, a list of index patterns. A new value replaces the whole list, so keep the patterns already set and add `metrics-cisco_cucm.*`.
3. Read the refused documents with `GET <data-stream>::failures/_search`. This needs the `read_failure_store` privilege. The failure store keeps documents 30 days by default.

## Performance and scaling

- **PerfMon requests.** CUCM limits PerfMon requests to 50 per minute per server, shared with RTMT. The input sends at most 5 requests per poll, and polls are at least 30 seconds apart (the interval allows 30s to 5m), so at most 10 requests per minute, whatever the number of nodes. In steady state it sends one request per poll, about 2 per minute. The input's rate limit is only a backstop against a program error.
- **Keep all records** and **Preserve original event** make the streams grow.
- **UDP** has no delivery check. Use TCP where losses matter.

## Reference

### Dashboards

The package has nine dashboards: **[Metrics Cisco CUCM] Cluster**, **Node**, **Devices** and **Device**, and **[Logs Cisco CUCM] Alerts**, **Audit**, **Calls**, **Call Detail** and **SIP sequence diagram (preview)**. Eight of them start with a link bar to Cluster, Alerts, Audit, Calls and Devices. **Device** is reached through **Open** on Devices.

### Inputs used

- **Syslog**: UDP and TCP listeners for CUCM syslog, without TLS.
- **Metrics**: a CEL input that reads the publisher over HTTPS.
- **Logs**: a filestream input that reads the folder layout of [File layout](#file-layout).

### Data streams

#### syslog

CUCM syslog messages received over UDP and TCP.

{{ fields "syslog" }}

{{ event "syslog" }}

#### alert_state

{{ fields "alert_state" }}

{{ event "alert_state" }}

#### alert_log

{{ fields "alert_log" }}

{{ event "alert_log" }}

#### system

Per node PerfMon counters.

{{ fields "system" }}

{{ event "system" }}

#### service

{{ fields "service" }}

{{ event "service" }}

#### device

`interval` sets the time between two polls: `5m` by default, from `1m` to `30m`.

{{ fields "device" }}

{{ event "device" }}

#### sdl

{{ fields "sdl" }}

{{ event "sdl" }}

#### sip

SIP call signalling, routed from the SDL trace files.

{{ fields "sip" }}

{{ event "sip" }}

#### dna

Digit Analysis requests, match lines and results, routed from the SDL trace files.

{{ fields "dna" }}

{{ event "dna" }}

#### cdr

Call Detail and Call Management Records, routed from the SDL trace files.

{{ fields "cdr" }}

{{ event "cdr" }}

#### cti

Preview. CTI Manager records, routed from the SDL trace files.

{{ fields "cti" }}

{{ event "cti" }}

#### calllog

One line for each step of call processing.

{{ fields "calllog" }}

{{ event "calllog" }}

#### calllog_live

Preview, off by default. The growing call log files in `live/`. It deletes nothing. Its records are stored as `calllog`, so see the sample event of [calllog](#calllog).

{{ fields "calllog_live" }}

#### audit_os

Linux audit records of CUCM.

{{ fields "audit_os" }}

{{ event "audit_os" }}

#### audit_app

What users do in CUCM applications.

{{ fields "audit_app" }}

{{ event "audit_app" }}

#### file_header

The head line of each SDL trace, AuditApp and call log file.

{{ fields "file_header" }}

{{ event "file_header" }}

### Vendor documentation links

- [Call Reporting and Billing Administration Guide, Release 14](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/callReportingBillingAdmin/14/cucm_b_reporting-billing-administration-guide-14.html): CDR and CMR fields and codec types.
