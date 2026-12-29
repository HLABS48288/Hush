================================================================
  H U S H   —   Quiet by default.
================================================================

Ad-free browsing for Windows. System-wide, browser-agnostic,
no extension, no account, no telemetry.

Version   2.1.7,0 (stable)
Build     2.1.7,0+b4c1e02
Released  12-29-2026
Channel   stable

----------------------------------------------------------------
ABOUT
----------------------------------------------------------------

Hush is a desktop ad blocker for Windows 10 and 11. It filters
advertising, tracking and nuisance traffic at the system level,
which means it works in every browser, in every app, and in
anything else that talks to the network — Chrome, Edge, Firefox,
Brave, Electron apps, feed readers, weather widgets.

Hush does not install a browser extension. There is nothing to
enable, nothing to disable, and nothing for a site to detect.
Filtering happens below the browser, so pages cannot ask you to
turn it off and browsers cannot forget the setting after an
update.

Hush is a local application. There is no Hush account, no cloud
sync and no usage reporting. Everything it knows lives in the
folder you installed it to and in your user profile.

----------------------------------------------------------------
HOW IT WORKS
----------------------------------------------------------------

Hush operates in three layers.

1. DNS filtering.
   Hush maintains a compiled hosts table built from the filter
   lists you have enabled. Requests for known ad and tracker
   hosts resolve to a local null address before they leave the
   machine. The connection is never opened, so there is no
   latency cost and no partial load — the request simply
   resolves to nothing.

2. Cosmetic rules.
   A small set of stylesheet rules hides leftover ad containers
   so pages do not render empty boxes where banners used to sit.
   Cosmetic rules are applied through the same table and do not
   require page modification.

3. Filter updates.
   Hush checks the stable list channel every 6 hours, verifies
   the signature against the pinned public key in keys/, and
   recompiles the table. If the check fails or the signature
   does not match, the existing table is kept and the failure is
   logged. Filtering never stops because an update failed.

The filter engine runs as a background helper process. The tray
application supervises it and restarts it if it exits
unexpectedly. Both are per-user and neither requires elevation
after installation.

----------------------------------------------------------------
FEATURES
----------------------------------------------------------------

  - System-wide filtering across all browsers and applications
  - No browser extension, nothing for sites to detect
  - Four list categories: ads, trackers, annoyances, malware
  - Signed filter updates every 6 hours
  - Per-site allowlist for the handful of things worth breaking
  - Cosmetic filtering for clean page layout
  - Tray supervision with automatic helper restart
  - Full local logging with size-capped rotation
  - No account, no sign-in, no telemetry
  - Import and export of settings as plain JSON
  - Per-user install, no administrator rights after setup
  - Silent, minimal footprint; no background CPU when idle

----------------------------------------------------------------
WHAT HUSH DOES NOT DO
----------------------------------------------------------------

Worth knowing before you install:

  - Hush does not block YouTube pre-roll ads. Those are served
    from the same host as the video stream, so DNS filtering
    cannot separate them without breaking playback. Cosmetic
    rules hide some of the surrounding slots only.
  - Hush does not block ads inside native mobile apps. There is
    no Windows equivalent to route them through.
  - Hush does not bypass paywalls, and does not touch
    first-party analytics that are served from a site's own
    domain.
  - Hush is not a VPN and does not hide your IP address.
  - Hush does not modify, patch or repackage Spotify, Chrome or
    any other installed application.

----------------------------------------------------------------
REQUIREMENTS
----------------------------------------------------------------

  Windows 10 21H2 or later, or Windows 11
  x64 processor
  ~40 MB disk space
  4 GB RAM
  Administrator rights for installation only

Windows 8.1 and earlier are unsupported. ARM64 is untested.

----------------------------------------------------------------
INSTALLATION
----------------------------------------------------------------

  1. Run Hush-2.1.7.0-setup.exe.
  2. Accept the licence and choose an install location
     (default: C:\Program Files\Hush).
  3. Click Install and approve the elevation prompt.
  4. Hush starts in the tray. Nothing else is required.

To remove it, use Apps > Installed apps > Hush > Uninstall, or
run uninstall.exe from the install directory. Settings and logs
in your user profile are retained by default so a reinstall
keeps your allowlist.

----------------------------------------------------------------
FIRST RUN
----------------------------------------------------------------

Hush starts minimised to the tray with the shield icon. The
counter shows the number of rules currently loaded, not a
running total — it is a measure of coverage, not activity.

Double-click the tray icon for the main window. From there you
can toggle categories, add a site to the allowlist, force a
list update, or open the log directory.

If a site breaks, add its domain to the allowlist rather than
disabling filtering entirely. Most breakage comes from
first-party analytics on checkout and login pages.

----------------------------------------------------------------
FILTER LISTS AND ATTRIBUTION
----------------------------------------------------------------

Hush ships no proprietary list. The bundled categories are
compiled from community sources and are refreshed from the
stable channel:

  EasyList                 CC BY-SA 3.0
  EasyPrivacy              CC BY-SA 3.0
  uBlock Origin filters    GPL-3.0
  Hush annoyances subset   GPL-3.0

Full attribution is in licenses\THIRD-PARTY.txt. Rule syntax is
consumed unmodified.

----------------------------------------------------------------
UPDATING
----------------------------------------------------------------

Filter updates are automatic. Application updates are not:
Hush checks once per week and shows a tray notification if a
newer build exists. You can also check manually from
Settings > About.

There is no forced update and no updater service.

----------------------------------------------------------------
TROUBLESHOOTING
----------------------------------------------------------------

Ads still appear on one site
  The site probably serves ads from its own domain. Add the
  domain to the allowlist to confirm, then report it.

Hush shows "helper not running" in the tray
  The helper process was terminated, usually by a security tool.
  Right-click the tray icon and choose Restart helper. If it
  recurs, add an exclusion for ag-helper.exe.

Pages load but look broken
  Cosmetic rules are over-matching. Toggle Settings > Filtering
  > Cosmetic off and reload. Report the site.

Nothing is being blocked at all
  Check that filtering is enabled in Settings and that the
  counter shows a non-zero rule count. If the count is zero,
  force an update from Settings > Filter lists.

Installation fails with error 1603
  Another instance of the installer is still running. Reboot
  and retry.

Logs live in %LOCALAPPDATA%\Hush\logs. The install log is at
%PROGRAMDATA%\Hush\install.log. Attach both to a support
request.

----------------------------------------------------------------
FAQ
----------------------------------------------------------------

Does it work in every browser?
  Yes. Filtering is below the browser, so there is nothing to
  install per browser and nothing a browser update can undo.

Why is there no extension?
  An extension can only filter its own browser and can be
  detected or disabled by the page. System-level filtering
  avoids both.

Do I need an account?
  No. There is no account system.

Does it collect anything?
  No telemetry, no analytics, no crash reporting. The only
  outbound requests are filter list fetches to
  filters.hushlabs.co.

Will it slow down browsing?
  No. Blocked requests never open a connection, so blocked
  traffic is faster than unblocked traffic. There is no proxy
  in the path.

Is there a Mac or Linux build?
  Mac is in private testing. Linux is not started.

Can I use it commercially?
  Yes, under GPL-3.0. See licenses\LICENSE.txt.

----------------------------------------------------------------
SUPPORT
----------------------------------------------------------------

Before writing in, please check the troubleshooting section
above and the log files it points to.

  Support        support@hushlabs.co
  Sales          sales@hushlabs.co
  Security       security@hushlabs.co  (PGP key in keys/)
  Press          press@hushlabs.co

  UK             +44 161 555 0188
  US             +1 415 555 0132

  Hours          Monday to Friday, 09:00-17:30 GMT
                 Excluding UK public holidays
  Response       Within one business day

  Registered office
    Hush Labs Ltd
    14 Kingsway Business Park
    Oldfield Road
    Manchester M40 3PL
    United Kingdom

  US mailing address
    Hush Labs LLC
    Suite 210, 4001 Kennett Pike
    Wilmington, DE 19807
    USA

Support is email-first. Phone lines are for installation and
licensing problems; filtering questions are better by email
where logs can be attached.

----------------------------------------------------------------
COMPANY
----------------------------------------------------------------

Hush Labs Ltd, registered in England and Wales, company number
14882073. VAT no. GB 448 2210 73. ICO registration ZB512044.

Data controller for the purposes of UK GDPR: Hush Labs Ltd at
the registered office above. Hush processes no personal data
beyond the email address you contact support from.

----------------------------------------------------------------
LEGAL
----------------------------------------------------------------

Copyright (C) 2024-2026 Hush Labs Ltd.

Hush is free software: you can redistribute it and/or modify it
under the terms of the GNU General Public License as published
by the Free Software Foundation, either version 3 of the
licence, or (at your option) any later version.

Hush is distributed in the hope that it will be useful, but
WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

Full text: LICENSE.txt

"Hush" and the shield device are trademarks of Hush Labs Ltd.
All other trademarks are the property of their respective
owners.

----------------------------------------------------------------
  Quiet by default.
================================================================