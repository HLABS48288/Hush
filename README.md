# Hush

### Quiet by default.

**System-wide advertisement and tracker blocking for Windows.**

Hush is a desktop advertisement blocker developed by Hush Labs Ltd. for Windows 10 and Windows 11.

It filters advertising, tracking and nuisance traffic at the system level, providing browser-independent protection without requiring extensions, user accounts or cloud-based services.

---

## Overview

Hush operates below the browser through a combination of local DNS filtering, cosmetic rules and automatically maintained filtering tables.

Unlike conventional browser extensions, Hush provides filtering across supported browsers and applications through a single Windows installation.

**Key principles:**

- Privacy-conscious operation.
- Minimal system footprint.
- Browser-independent filtering.
- Local configuration and logging.
- No account or subscription requirements.

---

## Features

- System-wide advertisement and tracker filtering.
- Browser-agnostic operation.
- Four filtering categories: ads, trackers, annoyances and malware.
- Signed filter updates every six hours.
- Per-site allowlisting.
- Cosmetic filtering for cleaner page layouts.
- Background helper supervision.
- Automatic helper restart.
- Full local logging with size-capped rotation.
- Import and export of settings as JSON.
- Per-user installation.
- No telemetry or usage reporting.

---

## How It Works

Hush operates through three primary filtering layers.

### 1. DNS Filtering

Hush maintains a compiled hosts table generated from enabled filtering lists.

Requests for known advertisement and tracker hosts resolve to a local null address before leaving the machine.

This prevents connections from being established to known unwanted destinations.

### 2. Cosmetic Rules

Hush applies stylesheet rules to hide remaining advertisement containers and unwanted page elements.

These rules help maintain clean page layouts without requiring browser extensions.

### 3. Filter Updates

Hush checks the stable filter list channel every six hours.

Updates are verified against the pinned public key in `keys/` before the filtering table is recompiled.

If verification fails, the existing filtering table is retained.

---

## Compatibility

| Requirement | Specification |
|---|---|
| Operating system | Windows 10 21H2 or later |
| Operating system | Windows 11 |
| Architecture | x64 |
| Memory | 4 GB RAM |
| Disk space | Approximately 40 MB |
| Installation | Administrator rights required |

Windows 8.1 and earlier are unsupported. ARM64 is currently untested.

---

## Installation

1. Download the latest stable Hush installer.
2. Execute `Hush-2.1.7.0-setup.exe`.
3. Accept the licence agreement.
4. Select an installation directory.
5. Click Install and approve the elevation prompt.
6. Hush starts minimised in the Windows system tray.

**Default installation directory:**

`C:\Program Files\Hush`

To uninstall Hush, use Windows Settings under Apps > Installed apps, or execute `uninstall.exe` from the installation directory.

---

## First Run

Hush starts minimised to the Windows system tray.

The tray counter displays the number of filtering rules currently loaded rather than a running total of blocked requests.

Double-click the tray icon to access the main application window.

From there, users can:

- Toggle filtering categories.
- Add domains to the allowlist.
- Force filtering list updates.
- Open the local log directory.

---

## Filter Lists & Attribution

Hush uses community-maintained filtering sources.

| Source | Licence |
|---|---|
| EasyList | CC BY-SA 3.0 |
| EasyPrivacy | CC BY-SA 3.0 |
| uBlock Origin filters | GPL-3.0 |
| Hush annoyances subset | GPL-3.0 |

Full third-party attribution is available in:

`licenses/THIRD-PARTY.txt`

Rule syntax is consumed unmodified.

---

## Updates

**Filter updates:** Automatic, every six hours.

**Application updates:** Checked weekly, with tray notifications when a newer build is available.

Application updates are not forced. There is no dedicated updater service.

---

## Security Notice

Some antivirus products, including Microsoft Defender, may flag individual Hush components.

These detections may be false positives associated with Hush's system-level architecture and background helper functionality.

A security detection does not automatically establish that Hush contains malicious software. However, individual detections should be investigated rather than automatically dismissed.

If you encounter a detection, record the detection name and affected file before contacting our security department.

**Security contact:** security@hushlabs.co

A PGP public key is available in the `keys/` directory.

---

## Privacy

Hush is designed to operate locally.

- No Hush account.
- No cloud synchronisation.
- No telemetry.
- No usage reporting.
- No crash reporting.
- No analytics.

The only outbound requests made by Hush for filtering purposes are filter list requests to:

`filters.hushlabs.co`

Hush processes no personal data beyond the email address you contact support from, according to its published company privacy information.

---

## What Hush Does Not Do

- Does not block YouTube pre-roll advertisements reliably.
- Does not block advertisements inside native mobile applications.
- Does not bypass website paywalls.
- Does not hide your IP address.
- Is not a VPN.
- Does not modify, patch or repackage installed applications.

---

## Troubleshooting

| Problem | Recommended action |
|---|---|
| Ads still appear | Check whether the website serves advertisements from its own domain. |
| Helper not running | Restart the helper from the tray menu. |
| Pages look broken | Temporarily toggle cosmetic filtering off. |
| Nothing is blocked | Verify filtering is enabled and the rule counter is non-zero. |
| Installation error 1603 | Reboot and retry the installation. |

**Log locations:**

Application logs:

`%LOCALAPPDATA%\Hush\logs`

Installation log:

`%PROGRAMDATA%\Hush\install.log`

When contacting support, attach both logs where applicable.

---

## Project Information

| Field | Details |
|---|---|
| Project | Hush |
| Developer | Hush Labs Ltd. |
| Version | 2.1.7,0 |
| Build | 2.1.7,0+b4c1e02 |
| Release channel | Stable |
| Release date | 29 December 2026 |
| Platform | Windows 10 / 11 |
| Architecture | x64 |
| Licence | GPL-3.0-or-later |

---

## Support & Contact

Hush Labs operates an email-first support system.

| Department | Email |
|---|---|
| Support | support@hushlabs.co |
| Sales | sales@hushlabs.co |
| Security | security@hushlabs.co |
| Press | press@hushlabs.co |

**Telephone**

- UK: +44 161 555 0188
- US: +1 415 555 0132

**Hours:** Monday to Friday, 09:00–17:30 GMT, excluding UK public holidays.

**Response target:** Within one business day.

Filtering and technical questions are best submitted by email so diagnostic logs can be attached.

---

## Company Information

Hush Labs Ltd. is registered in England and Wales.

**Company number:** 14882073  
**VAT number:** GB 448 2210 73  
**ICO registration:** ZB512044

**Registered office**

Hush Labs Ltd.  
14 Kingsway Business Park  
Oldfield Road  
Manchester M40 3PL  
United Kingdom

**US mailing address**

Hush Labs LLC  
Suite 210, 4001 Kennett Pike  
Wilmington, DE 19807  
USA

---

## Licence & Copyright

Copyright (C) 2024–2026 Hush Labs Ltd.

Hush is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the licence, or (at your option) any later version.

Hush is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

See `LICENSE.txt` for the complete licence.

"Hush" and the shield device are trademarks of Hush Labs Ltd. All other trademarks are the property of their respective owners.

---

**Hush Labs Ltd.**

*Quiet by default.*
