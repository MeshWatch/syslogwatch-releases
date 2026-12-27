# SyslogWatch

A syslog server for your network, on macOS, Windows and Linux.

Point a router, firewall, NAS or Linux host at the machine running SyslogWatch and its
messages show up as they arrive — link flaps, failed logins, firmware warnings, VPN drops,
cron failures. Your log data is stored on that machine; no MeshWatch cloud account is
required.

- **Download and product page:** https://meshwatch.app/syslogwatch/?utm_source=github
  (the same installers are attached to the [latest release](https://github.com/MeshWatch/syslogwatch-releases/releases/latest))
- **Live demo (no sign-up):** https://meshwatch.app/demo/syslogwatch/?utm_source=github
- **Installation and administration guide:** [ADMIN-GUIDE.md](ADMIN-GUIDE.md)
- **More MeshWatch products:** https://meshwatch.app/?utm_source=github — SNMP monitoring,
  trap receiving, DNS, certificates, configuration backup and server monitoring
  ([list below](#more-from-meshwatch))

![Live log table](screenshots/live-logs.png)

## What it does

- Receives syslog over UDP and TCP, and parses RFC 3164 and RFC 5424.
- Listens on port 1514 by default, so it starts without administrator rights; any port
  from 1 to 65535, including the standard 514, can be set instead.
- Receives syslog over TLS on port 6514, with a self-signed certificate you can copy to
  your senders.
- Shows messages live, with severity colours and filter-as-you-type.
- Saves every message to disk on your own machine.
- Alert rules match on severity, host, program and message text, then play a sound or
  send email through your own SMTP server, with rate limits.
- Enterprise adds forwarding to up to five other servers, alerts when a device that should
  be sending goes quiet, rule thresholds (N matches within a period) and webhooks for
  Slack-compatible chat, Microsoft Teams or your own JSON endpoint.
- AI anomaly detection (Enterprise) learns what a normal day looks like on your own
  equipment and reports sudden spikes and messages it has never seen before. It runs
  inside the app: no cloud service, no API key, no model to download.
- On a Linux server without a desktop it runs headless, with the same screen in your
  browser.

![Anomaly detection panel](screenshots/anomaly-detection.png)

## Getting it

Builds for macOS (Apple silicon and Intel), Windows (installer, portable EXE, ZIP) and
Linux (DEB, AppImage, tar.gz) are on the product page, with SHA-256 checksums:

https://meshwatch.app/syslogwatch/?utm_source=github#downloads

The same files, with the same checksums, are attached to the
[latest release](https://github.com/MeshWatch/syslogwatch-releases/releases/latest) in this
repository. The macOS builds are notarised by Apple, and the Windows installer and portable
EXE are Authenticode-signed.

**If Windows shows a blue "Windows protected your PC" window:** Windows can show this for a
new installer that has not built up a reputation yet. Click *More info*, make sure the file
came from meshwatch.app or this repository and that a publisher is shown, then click
*Run anyway*. If the window says "Unknown publisher", do not run the file. This page shows
[what the window means and how to check the signature](https://meshwatch.app/docs/windows-smartscreen/?utm_source=github).

There are two editions. Free does not expire: when the trial ends, SyslogWatch keeps
receiving and storing messages on the Free plan. Enterprise is one MeshWatch Suite key
that turns on the Enterprise features in all six MeshWatch desktop products and MeshWatch
Console. The product page lists what each edition includes.

## Quick start

1. Install SyslogWatch and start it.
2. Allow port 1514 (UDP and TCP) through the firewall of the machine it runs on.
3. On each device, set the syslog destination to that machine's address, port 1514.

Messages appear in the table as soon as the first device sends one. The
[installation and administration guide](ADMIN-GUIDE.md) covers settings, firewall rules,
running headless on Linux and troubleshooting. The same guide is on the site in English,
日本語, 한국어 and 简体中文: https://meshwatch.app/docs/syslogwatch/?utm_source=github

## More from MeshWatch

SyslogWatch is one of the MeshWatch products for self-hosted network and server
monitoring. Each one stands on its own, and all of them are at
**https://meshwatch.app/?utm_source=github**

| Product | What it is for |
|---|---|
| [DeviceWatch](https://meshwatch.app/devicewatch/?utm_source=github) | SNMP monitoring of switches, routers, firewalls and servers, with no agents |
| [TrapWatch](https://meshwatch.app/trapwatch/?utm_source=github) | SNMP trap receiver that decodes link changes and reports flapping links and trap storms |
| [TrafficWatch](https://meshwatch.app/trafficwatch/?utm_source=github) | DNS monitor: domain lookups by device, on a network you own |
| [CertWatch](https://meshwatch.app/certwatch/?utm_source=github) | TLS certificate monitor: expiry, trust and hostname mismatches |
| [ConfigWatch](https://meshwatch.app/configwatch/?utm_source=github) | Configuration backup over read-only SSH, with line-level diffs |
| [MeshServerWatch](https://meshwatch.app/meshserverwatch/?utm_source=github) | Windows and Linux server monitoring: CPU, memory, disk and error events |
| [MeshWatch Console](https://meshwatch.app/console/?utm_source=github) | The six desktop monitoring products in one window |
| [MeshWatch Central](https://meshwatch.app/central/?utm_source=github) | One alert inbox for the products you run, on your own server |
| [MeshWatch AI](https://meshwatch.app/meshwatch-ai/?utm_source=github) | Central's engine with an AI Assistant |

## About this repository

SyslogWatch is commercial software from MeshWatch. This repository holds the product
overview, the installation and administration guide, screenshots and the installers of
the current version. The source code is not published here.

- Release notes: https://meshwatch.app/release-notes/?utm_source=github
- Support: https://meshwatch.app/support?utm_source=github
