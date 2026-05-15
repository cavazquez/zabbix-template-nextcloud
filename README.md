# zabbix-template-nextcloud

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Validate YAML](https://github.com/cavazquez/zabbix-template-nextcloud/actions/workflows/validate-yaml.yml/badge.svg?branch=main)](https://github.com/cavazquez/zabbix-template-nextcloud/actions/workflows/validate-yaml.yml)

Generic **Zabbix** template to monitor any **Nextcloud** instance via the OCS **ServerInfo** API ([serverinfo](https://github.com/nextcloud/serverinfo) app).

No hardcoded URLs, credentials, or thresholds — everything is configured with **per-host macros** when you link the template.

## Tech stack

| | Technology | Version / notes |
|---|------------|-----------------|
| 📊 | **Zabbix** | **6.4 LTS → 7.x** — same YAML layout as [official HTTP templates](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/apache_http) (`graphs` at export root, not inside `templates`) |
| ☁️ | **Nextcloud** | Any supported release with the **Monitoring** app (`serverinfo`) |
| 🔌 | **OCS API** | `v2.php` → `/apps/serverinfo/api/v1/info` |
| 🔑 | **NC-Token** | Header auth ([official serverinfo method](https://github.com/nextcloud/serverinfo)) |
| 🌐 | **HTTP Agent** | Single poll + dependent items |
| 📋 | **JSONPath** | Preprocessing on master item response |
| 🐘 | **PHP** | Version, limits, extensions (from API) |
| ⚡ | **Zend OPcache** | Hit rate, memory, scripts *(optional)* |
| 🗄️ | **APCu** | Hits, misses, entries *(optional)* |
| 🚀 | **PHP-FPM** | Queue, workers, slow requests *(optional)* |
| 🗃️ | **Database** | MySQL, MariaDB, PostgreSQL, SQLite *(via API)* |
| 🌍 | **Web server** | Apache, nginx, Caddy, etc. *(reported string)* |

## Zabbix compatibility (6.4 LTS and 7.x)

**The placement of `graphs` does not change between Zabbix 6.4 and 7.x.** Official exports (e.g. “Apache by HTTP”) keep `graphs` as a **top-level** key next to `templates` under `zabbix_export`, not nested inside the template — both [6.4](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/apache_http?at=refs%2Fheads%2Frelease%2F6.4) and [7.0](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/apache_http?at=refs%2Fheads%2Frelease%2F7.0) branches use that layout.

This template follows the same pattern, so one file imports on **6.4 LTS** and on **7.0 / 7.2 / 7.4** without format differences.

The export header uses `version: '6.4'` for maximum compatibility; newer servers accept it and may normalize objects on import.

## Tags (Application group)

All items (and the template) use a single tag so they appear together in **Monitoring → Latest data** under the same filter as your OS metrics, e.g. **Application → Nextcloud** (same idea as `Application: Memory`, `Application: Filesystem /`, etc. on Linux templates).

| Tag name | Value |
|----------|--------|
| `Application` | `Nextcloud` |

Triggers still use `scope` (availability, performance, …) for problem classification.

## How it works

1. One **HTTP agent** item (`nextcloud.serverinfo.get`) calls the API each interval (default **5m**).
2. **~55 dependent items** extract metrics with **JSONPath** from that JSON payload.
3. Optional stacks (OPcache, APCu, FPM) use `DISCARD_VALUE` when absent — the template keeps working.

Standard endpoint (macros fill in the rest):

```text
{URL}/ocs/v2.php/apps/serverinfo/api/v1/info?{query}
```

## Requirements

| Component | Version |
|-----------|---------|
| 📊 Zabbix | **6.4** or newer |
| ☁️ Nextcloud | **Monitoring** app (`serverinfo`) enabled |
| 🔑 Access | **NC-Token** (set on Nextcloud via `occ`) |

## Authentication

Only the **`NC-Token`** header is used (no HTTP Basic in this template).

On your Nextcloud server:

```bash
occ config:app:set serverinfo token --value your-long-random-secret
```

Use the same value in Zabbix macro `{$NEXTCLOUD.TOKEN}`.

```bash
curl -sS \
  -H 'OCS-APIRequest: true' \
  -H 'NC-Token: your-long-random-secret' \
  'https://cloud.example.com/ocs/v2.php/apps/serverinfo/api/v1/info?format=json&skipApps=true&skipUpdate=true' \
  | jq '.ocs.meta'
```

Expected: `"status": "ok"`, `"statuscode": 200`.

## Quick start

1. 🔑 `occ config:app:set serverinfo token --value <secret>`
2. 📥 **Data collection → Templates → Import** → `templates/template_nextcloud_http.yaml`
3. 🖥️ Link **Nextcloud by HTTP** to a host.
4. ⚙️ `{$NEXTCLOUD.URL}` + `{$NEXTCLOUD.TOKEN}`
5. ⏱️ Wait for **Get serverinfo** (default **5m**).

## Macros (per host)

| Macro | Required | Description | Example |
|-------|----------|-------------|---------|
| `{$NEXTCLOUD.URL}` | ✅ | Base URL with `https://` or `http://`, no trailing `/` | `https://cloud.example.com` |
| `{$NEXTCLOUD.TOKEN}` | ✅ | Same value as `serverinfo` app token | *(secret macro)* |
| `{$NEXTCLOUD.API.QUERY}` | ❌ | Query string | `format=json&skipApps=true&skipUpdate=true` |
| `{$NEXTCLOUD.CPU.LOAD.MAX}` | ❌ | Per-core load threshold | `1` |
| `{$NEXTCLOUD.DISK.FREE.MIN}` | ❌ | Min free disk (bytes) | `5368709120` (5 GiB) |
| `{$NEXTCLOUD.MEM.UTIL.MAX}` | ❌ | Max memory usage (%) | `90` |
| `{$NEXTCLOUD.OPCACHE.HITRATE.MIN}` | ❌ | Min OPcache hit rate (%) | `95` |

## ✅ Test before import

```bash
curl -sS \
  -H 'OCS-APIRequest: true' \
  -H 'NC-Token: YOUR_TOKEN' \
  'https://cloud.example.com/ocs/v2.php/apps/serverinfo/api/v1/info?format=json&skipApps=true&skipUpdate=true' \
  | jq '.ocs.meta'
```

Expected response:

```json
{ "status": "ok", "statuscode": 200, "message": "OK" }
```

> 🌐 Opening the URL in a browser **without** `format=json` shows **XML**; Zabbix always requests **JSON**. The logical structure is the same under `ocs.data`.

## 📈 Metrics included

| Area | Details |
|------|---------|
| 🖥️ **System** | Version, debug, free disk, CPU load (1/5/15 min), core count, memory, swap |
| 💾 **Storage** | Users (enabled/disabled), files, storages, appdata |
| 🔗 **Shares** | Total, user, group, link, mail, passwordless links |
| 👥 **Active users** | 5 min → 1 year *(depends on serverinfo version)* |
| 🌍 **Server** | Web server string, 🐘 PHP, 🗃️ database |
| ⚡ **OPcache / APCu / FPM** | Collected when exposed by the API |

## 🚨 Triggers (tunable via macros)

| Trigger | Main macro |
|---------|------------|
| No API data for 30 min | — |
| Debug mode enabled | — |
| Low disk space | `{$NEXTCLOUD.DISK.FREE.MIN}` |
| High memory utilization | `{$NEXTCLOUD.MEM.UTIL.MAX}` |
| High CPU load | `{$NEXTCLOUD.CPU.LOAD.MAX}` × `cpunum` |
| Low OPcache hit rate | `{$NEXTCLOUD.OPCACHE.HITRATE.MIN}` |
| PHP-FPM listen queue / max children | — |

CPU alerting is **hardware-aware**: `load_1m > {$NEXTCLOUD.CPU.LOAD.MAX} × cores` — same logic on a 2-core VPS or a 64-core server.

## ☁️ Multiple Nextcloud instances

Create **one Zabbix host per instance** and link the same template with different `{$NEXTCLOUD.URL}` and `{$NEXTCLOUD.TOKEN}` values. No need to fork the template.

## 📝 Notes

- Default `{$NEXTCLOUD.API.QUERY}` includes `skipApps=true` and `skipUpdate=true` to avoid external app-store/update calls.
- System memory and swap are reported in **bytes** (serverinfo converts from internal MB).
- File/storage counters refresh in the background (~**3 hours**).
- **restricted_mode** in serverinfo may hide some system metrics.
- Missing OPcache/APCu/FPM items simply have no data — no template errors.

## Troubleshooting

### `Invalid tag ... unexpected tag "graphs"`

In Zabbix **6.4** (and LTS), template **graphs** belong under `zabbix_export.graphs`, not nested inside `templates`. The import file follows the same layout as [official Zabbix templates](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates) (HTTP templates use root-level `graphs:`). Re-download the YAML if you still see this error from an older copy.

## CI

GitHub Actions comprueba que [`templates/template_nextcloud_http.yaml`](templates/template_nextcloud_http.yaml) sea **YAML válido** (sintaxis). No valida el import en un servidor Zabbix real.

## 📄 License

Apache License 2.0 — see [LICENSE](LICENSE).
