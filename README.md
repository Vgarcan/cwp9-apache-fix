# fix-cwp-apache-rpaf

A small, idempotent Bash script that detects and fixes the classic Apache startup failure on CWP systems caused by the legacy `mod_rpaf`, and migrates you to `mod_remoteip` safely.

## Table of Contents

- [fix-cwp-apache-rpaf](#fix-cwp-apache-rpaf)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [What problem does it solve?](#what-problem-does-it-solve)
  - [What exactly does it do?](#what-exactly-does-it-do)
  - [How it works (high-level)](#how-it-works-high-level)
  - [Requirements](#requirements)
  - [Supported environments](#supported-environments)
  - [Installation](#installation)
  - [Usage](#usage)
  - [Configuration](#configuration)
  - [Rollback](#rollback)
  - [Troubleshooting](#troubleshooting)
  - [Security \& logging notes](#security--logging-notes)
  - [FAQ](#faq)

## Overview

On some CWP installations (CentOS/Alma/RHEL with Apache under `/usr/local/apache`), Apache fails to start if it tries to load `mod_rpaf` (no longer shipped) instead of the modern `mod_remoteip`. This script disables `mod_rpaf`, enables and configures `mod_remoteip`, validates the configuration, and restarts Apache—safely and repeatably.

## What problem does it solve?

Typical error seen on affected hosts:

```
Cannot load modules/mod_rpaf.so: No such file or directory
```

This prevents Apache from starting and, even when it starts, may log proxy IPs instead of the real client IP. The script automates the migration from `mod_rpaf` to `mod_remoteip` (Apache 2.4+), restoring correct client IP handling behind a proxy (e.g. Nginx).

## What exactly does it do?

* Detects a CWP-style Apache layout (default `/usr/local/apache`).
* Runs `apachectl -t` and, if the failure is specifically due to `mod_rpaf`, applies an **automatic fix**:

  * Disables `rpaf.conf` if present and removes any `LoadModule rpaf_module` lines.
  * Creates a minimal `remoteip.conf` that:

    * Loads `mod_remoteip`
    * Uses `RemoteIPHeader X-Forwarded-For`
    * Trusts common proxy ranges (localhost and RFC1918 by default; you can adjust)
  * Ensures a global `ServerName` to silence FQDN warnings.
* Validates the configuration again and restarts Apache (`systemctl restart httpd`).
* Backs up any changed files with a timestamp suffix.
* If no `mod_rpaf` failure is detected, performs “light hardening” (ensures `rpaf` disabled, `remoteip` present, `ServerName` set) and restarts.

All steps are **idempotent**: running the script multiple times is safe.

## How it works (high-level)

1. **Detection:** Checks the Apache layout and runs `apachectl -t`, scanning output for the `mod_rpaf` load error.
2. **Remediation:** Disables `rpaf`, provisions `remoteip.conf`, and adds a global `ServerName` if missing.
3. **Validation & restart:** Revalidates configuration and restarts Apache. Prints a concise summary.

## Requirements

* Root privileges.
* Apache 2.4+ (for `mod_remoteip`).
* CWP-style installation where Apache lives under `/usr/local/apache` (custom path supported via env var).

## Supported environments

* CentOS / AlmaLinux / RHEL systems managed by **CWP** (CentOS Web Panel / Control Web Panel).

## Installation

Copy the script to the server and make it executable:

```bash
scp fix-cwp-apache-rpaf.sh root@your-server:/root/
ssh root@your-server
chmod +x /root/fix-cwp-apache-rpaf.sh
```

## Usage

Run as **root**:

```bash
sudo /root/fix-cwp-apache-rpaf.sh
```

If Apache is not under `/usr/local/apache`, override the prefix:

```bash
sudo AP_PREFIX=/custom/apache/prefix /root/fix-cwp-apache-rpaf.sh
```

**What you’ll see:** colour-coded INFO/OK/WARN/ERR lines, config test results, restart status, and a short summary including the location of any backups created.

## Configuration

* **`AP_PREFIX`** (env var): Apache prefix directory.
  Default: `/usr/local/apache`

* **Trusted proxies for `mod_remoteip`:**
  After the first run, review `conf.d/remoteip.conf` and adjust `RemoteIPTrustedProxy` entries to match your network/proxy topology (load balancers, reverse proxies, etc.).

* **Upstream proxy headers (Nginx example):**

  ```nginx
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_set_header X-Forwarded-Host $host;
  ```

## Rollback

Every changed file is backed up with a timestamp (e.g., `httpd.conf.YYYYMMDD-HHMMSS.bak`).
To revert, restore the relevant backup and reload/restart Apache:

```bash
cp /usr/local/apache/conf/httpd.conf.20250831-120501.bak /usr/local/apache/conf/httpd.conf
apachectl -t && systemctl restart httpd
```

## Troubleshooting

* **Config test still fails:**
  Check the script’s output and `logs/error_log` under the Apache prefix.
* **`mod_remoteip` not loading:**
  Ensure `mod_remoteip` is available in `modules/` and loaded in `conf.d/remoteip.conf`.
* **Incorrect client IPs in logs:**
  Verify:

  1. Your proxy is sending `X-Forwarded-For`.
  2. `RemoteIPTrustedProxy` covers your proxy or LB addresses.
  3. Your `LogFormat` uses the correct token (e.g., `%a` for client IP as seen by Apache post-RemoteIP).

## Security & logging notes

* Only trust known proxy IPs or networks in `RemoteIPTrustedProxy`. Overly broad trust can allow spoofing of client IPs.
* Review custom log formats: `%a` (client IP after `mod_remoteip`) is usually preferred when behind a proxy.

## FAQ

**Is it safe to run repeatedly?**
Yes. The script is designed to be idempotent.

**Will it change unrelated Apache settings?**
No. It only touches `rpaf`/`remoteip` configuration and a global `ServerName` if missing, creating backups beforehand.

**Does it support non-CWP layouts?**
It can, if you set `AP_PREFIX`, but it is primarily built for CWP-style installations.


