# SyslogWatch

Syslog server for Mac, Windows and Linux — 1.4.0

This is a copy of the guide published at https://meshwatch.app/docs/syslogwatch/?utm_source=github, where it is also available in 日本語, 한국어 and 简体中文.

> **In this version**
>
> - **Any port from 1 to 65535**, including the standard **514**. On Linux, enable the `AmbientCapabilities` line in the service unit — see section 4, *Firewall*.
> - **Receive syslog over TLS** on port 6514, with a self-signed certificate you can copy to senders.
> - **Forward** messages to up to 5 other servers; **silent-device alerts**; **thresholds** on rules ("N times within a period"); **webhooks** (JSON, Slack-compatible, Teams). These are Enterprise features.
> - **Server mode, and Linux without a keyring:** the SMTP password is now kept when SyslogWatch restarts. After updating, enter it once more in Settings and save.
> - **Free plan:** rules beyond three are kept, not deleted, and marked as not running.
>
> [Full release notes](https://meshwatch.app/release-notes/?utm_source=github#syslogwatch-1-4-0)

## 1. Install

Pick the build for the machine you are installing on. Every file below is the current release; older versions are listed on the [release notes](https://meshwatch.app/release-notes/?utm_source=github) page.

- [macOS · Apple silicon](https://meshwatch.app/syslogwatch/downloads/SyslogWatch-1.4.0-macos-arm64.dmg) SyslogWatch-1.4.0-macos-arm64.dmg
- [macOS · Intel](https://meshwatch.app/syslogwatch/downloads/SyslogWatch-1.4.0-macos-x64.dmg) SyslogWatch-1.4.0-macos-x64.dmg
- [Windows installer](https://meshwatch.app/syslogwatch/downloads/SyslogWatch-1.4.0-windows-x64-setup.exe) SyslogWatch-1.4.0-windows-x64-setup.exe
- [Windows portable](https://meshwatch.app/syslogwatch/downloads/SyslogWatch-1.4.0-windows-x64-portable.exe) SyslogWatch-1.4.0-windows-x64-portable.exe
- [Windows portable ZIP](https://meshwatch.app/syslogwatch/downloads/SyslogWatch-1.4.0-win.zip) SyslogWatch-1.4.0-win.zip
- [Linux · Debian/Ubuntu](https://meshwatch.app/syslogwatch/downloads/SyslogWatch-1.4.0-linux-amd64.deb) SyslogWatch-1.4.0-linux-amd64.deb
- [Linux · AppImage](https://meshwatch.app/syslogwatch/downloads/SyslogWatch-1.4.0-linux-x86_64.AppImage) SyslogWatch-1.4.0-linux-x86_64.AppImage
- [Linux · tar.gz](https://meshwatch.app/syslogwatch/downloads/SyslogWatch-1.4.0-linux-x64.tar.gz) SyslogWatch-1.4.0-linux-x64.tar.gz

**Verify what you downloaded.** The published checksums are at [SyslogWatch-SHA256SUMS.txt](https://meshwatch.app/syslogwatch/downloads/SyslogWatch-SHA256SUMS.txt)

On macOS or Linux:

```
shasum -a 256 SyslogWatch-1.4.0-macos-arm64.dmg
```

On Windows:

```
Get-FileHash -Algorithm SHA256 SyslogWatch-1.4.0-windows-x64-setup.exe
```

The macOS build is notarised by Apple, so it opens without a warning. **The Windows installer is Authenticode-signed and timestamped.** The certificate is new, so SmartScreen may still show a warning until it has built reputation — if it does, choose *More info → Run anyway* ([what the screen means and how to check the publisher](https://meshwatch.app/docs/windows-smartscreen/?utm_source=github)).

## 2. First run

1. SyslogWatch listens on **UDP and TCP port 1514** by default, which does not require elevated OS privileges; allow the port through your firewall if your system blocks incoming traffic. Over TCP it accepts both newline-delimited messages and RFC 6587 octet-counted framing (the default of syslog-ng’s `syslog()` driver); the framing is decided once per connection, from the first message.
2. On the equipment you want logs from — router, switch, NAS, firewall, server — set the syslog destination to this computer’s local IP address and port 1514.
3. Messages appear as they arrive. If nothing arrives, the firewall is the usual reason; see Troubleshooting.
4. The port can be changed in *Settings → Receiving Server*. Ports below 1024 need elevated access.

Every install starts with a 30-day trial of the paid edition. Nothing is asked for up front — no card, no account, no email address.

## 3. Administration

### Summary view

From 1.3.11 SyslogWatch opens on a Summary view; the toolbar switches between *Summary* and *Live log* and remembers your choice. The summary is grouped into tiles — the UDP and TCP listeners; messages in the last hour and the last 24 hours, with how many were warnings or errors; hosts seen and hosts that have gone silent; rules fired; storage used against its limit; anomaly detection (Enterprise) and the Central link — and three tables: *Recent findings*, *Needs attention* and *Noisiest hosts* for the last hour. Click a tile such as *≥ error*, *Warning* or *Silent* to filter all three tables; click it again, or the × on the filter chip, to clear. Informational tiles (totals, hosts seen, rules fired) are not clickable. Zero is shown in grey, not red. Until the first message arrives the summary shows the same first-run guidance as the Live log. Clicking a host row opens the Live log searched for that host; a search link switches to the Live log too, and an archive search opens the History view. The server-mode console shows the same Summary. The rules-fired count starts from zero when the app starts.

### Encoding

RFC 5424 asks for UTF-8, but many devices and Windows event-log forwarders send the local code page instead. *Automatic* reads each message as UTF-8 when it is valid and falls back otherwise, which is right for nearly everyone. Pick a specific encoding only when a device sends valid-looking UTF-8 that is actually something else. Detection is not done for you on purpose — we tried it, it guessed wrong, and a wrongly decoded log is worse than an obviously undecoded one.

### Alert rules

Rules match on severity, host and text. Free runs up to 3 enabled rules — more can be kept, and are marked as not running. Enterprise has no rule limit and adds email delivery, forwarding, thresholds, silent-device alerts and webhooks.

### Thresholds on rules

In *Settings*, open *Advanced rule builder* and fill in *Matches needed* and *Within (seconds)*. The rule then fires only when it has matched that many times within the period — five failed logins in a minute, not one — and then starts counting again. Tick *Count each device separately* to count per device. Leave *Matches needed* empty to fire on every match. *Test against recent logs* shows how many recent messages match and how often the rule would have fired with the threshold. Enterprise.

### Quiet devices

Alert rules react to a message that arrives; a quiet-device watch reacts to the messages that do not. Under *Settings → Quiet devices*, press *Add watch*, list device names or addresses separated by commas, and enter the number of minutes without a message. A plain name such as `core-fw1` is expected to send, so it is reported even if it has never sent anything; a pattern such as `sw-*` covers the devices SyslogWatch has heard from. Tick *Sound*, *Email* or *Webhook* for how you want to be told. You get one alert when a device goes quiet and one when it sends again, and the Summary lists the devices that are quiet now. Nothing is reported until the full period has passed after SyslogWatch starts. Enterprise; on the Free plan, watches you entered earlier are kept but do not run.

### Webhooks

Webhooks post alerts to another system over HTTP — a chat channel, a ticket system or an automation tool. Under *Settings → Webhooks*, add up to 5 addresses and choose a format for each: *JSON* sends the rule, severity, device, message and time as fields; *Chat text* sends one text message in the form Slack-compatible incoming webhooks accept; *Teams card* sends an Adaptive Card. A rule posts when it has the webhook action; a quiet-device watch posts when its *Webhook* box is ticked. The address is kept like a password: once saved it is not shown again, only its host name. A rule’s cooldown, hourly cap and digest window apply to webhooks as well. *Send test* posts a test message. A post that fails with a network error, a timeout or a 5xx or 429 answer is tried once more; a post that still fails, or is refused with another error, is shown here and on the Summary. Enterprise; on the Free plan, saved webhooks are kept but nothing is posted.

### Forwarding

Forwarding sends a copy of what SyslogWatch receives to another syslog server — a SIEM, a second collector or a head-office server. SyslogWatch keeps its own copy either way. Under *Settings → Forwarding*, add up to 5 destinations with an address, a port and UDP or TCP. *Keep the device name* rewrites the header so the other server sees the device that sent the message instead of this computer; *As received* leaves the header as it arrived. *Every message* forwards everything; *Only messages a rule forwards* sends just the messages matched by an alert rule that has the Forward action. Over TCP, up to 10,000 messages wait while the destination cannot be reached; beyond that the oldest are dropped and counted. Changes take effect when you press *Save*. Enterprise; on the Free plan, saved destinations are kept but nothing is sent to them.

### Syslog over TLS

Under *Settings → Receiving server*, tick *Also receive over TLS (encrypted TCP)*. Senders that support syslog over TLS connect to the TLS port; 6514 is the usual one. UDP and TCP on the listening port keep working. Leave both file fields empty and SyslogWatch creates its own certificate: after saving, use *Copy certificate* and give it to each sender as the trusted (CA) certificate. To use a certificate from your organisation, enter the paths of the certificate and private key files (PEM) on the computer SyslogWatch runs on. TLS 1.2 or newer is required; client certificates are not checked. Open the TLS port on your firewall as well. Available in every edition, Free included.

### Retention

Messages are written to disk on this computer and are not deleted to enforce a plan. From 1.3.12, retention (days and a size limit) can be set in every edition, Free included; the default is to keep everything. *Settings → Log Retention* shows where the logs are, how much space they take, the oldest day, an estimate of a year’s growth and the free space on that disk. Upgrading never deletes logs on its own: a retention value left by an earlier version is on hold until an administrator chooses *Apply these limits* or *Clear them*. If you used retention before, press *Apply these limits* once after upgrading.

### Language

*Settings → Language*. English and Japanese. The encoding names and severity lists are translated too. Received log lines are never translated — what a device sent is what you see.

### Start-up signals

From 1.3.11, three times over the life of an installation — on first start, after 60 seconds, and when the first message is stored — SyslogWatch sends one small request to meshwatch.app. It carries only the product name, version, whether it runs in server mode and the operating-system family: no identifier, account or log data, and the site keeps daily totals only. Turn it off with *Settings → Start-up signals → Send anonymous start-up signals*. The policy switches that lock the update check off (`MESHWATCH_DISABLE_UPDATE_CHECK=1` or a `no-update-check` file in the data folder) turn the signals off as well; in server mode the start-up summary in the journal says `signals on` or `off` and why. The daily version check itself (*Help → Check for Updates Automatically*) now follows your system proxy settings and certificate store on the desktop. See the [Privacy Policy](https://meshwatch.app/privacy?utm_source=github).

### Where your data lives

Everything SyslogWatch records stays on the computer it runs on. None of it is sent to us, to an analytics company or to an advertising network. Back up that computer and you have backed up SyslogWatch.

### Licence keys

The key arrives by email after purchase. Paste it into the app and it is checked on this computer against the public key built into the app, so **SyslogWatch never contacts a licensing server** — it works on a network with no internet access. When the 30-day trial ends, or an Enterprise key expires, SyslogWatch keeps running on Free: it keeps receiving and storing every message, with up to 3 alert rules.

### Licence agreement

From version 1.3.10, SyslogWatch shows the [MeshWatch Software Licence Agreement](https://meshwatch.app/eula/?utm_source=github) before first use: a window with the agreement, a box *I have read and agree to the licence agreement*, and *I agree* / *Quit*. Nothing is created until you agree — *Quit* leaves no data behind. Your acceptance is saved in the app’s data folder, so it is asked once, and again only if the agreement changes. From 1.3.11 the Windows installer shows the agreement and records your acceptance, so the first start does not ask again; the portable Windows builds ask on first start. The macOS disk image no longer shows the agreement — the app asks on first start. Read it again any time under *Help → Licence agreement*, at [meshwatch.app/eula](https://meshwatch.app/eula/?utm_source=github), or on Linux in `/opt/SyslogWatch/EULA.txt`.

**Headless.** The systemd unit installed next to `syslogwatch-headless` starts it with `--accept-eula`, so installing or enabling the unit means you accept the agreement. Started by hand without the flag, it receives nothing yet and the web UI shows the agreement first; to accept from the command line, run `/opt/SyslogWatch/syslogwatch-headless --accept-eula`. The acceptance is recorded in `eula.json` in the data folder.

## 4. Firewall

- **Windows** — Allow SyslogWatch through Defender Firewall on your private network when it asks. If the prompt was dismissed: Windows Security → Firewall & network protection → Allow an app through firewall.
- **Linux (Ubuntu/Debian)** — sudo ufw allow 1514/udp && sudo ufw allow 1514/tcp
- **Linux (Fedora/RHEL)** — sudo firewall-cmd --add-port=1514/udp --add-port=1514/tcp --permanent && sudo firewall-cmd --reload
- **macOS** — Allow incoming connections when macOS asks, or System Settings → Network → Firewall → Options.

## 5. Run on a server without a desktop (server mode)

The desktop app needs a graphical session. On a Linux server without one it does not start and prints `Missing X server or $DISPLAY`. For that case the Linux `.deb` and `.tar.gz` also include a **server mode** (headless): the same receiver, rules, alerts and licence, with the same screen served to your browser instead of a window — over HTTPS, behind a username and password. From 1.3.10 the console uses accounts; the one-time token link of 1.3.8 and 1.3.9 is gone (see [upgrading](#upgrading-from-138-or-139-token-sign-in) below). The AppImage does not include it.

### Try it in the foreground

Install the `.deb` — the package manager pulls in the libraries it needs — then start the wrapper installed next to the app. Nothing is received until the [licence agreement](#licence-agreement) is accepted, so pass `--accept-eula`:

```
sudo apt install ./SyslogWatch-*-linux-amd64.deb
```

```
/opt/SyslogWatch/syslogwatch-headless --accept-eula
```

It prints the console address, the certificate fingerprint and whether an account exists yet:

```
console  https://syslog01:8514/
         https://192.168.1.20:8514/
certificate  self-signed (~/.config/SyslogWatch/tls/cert.pem)
         SHA-256 3A:1F:...:C4
accounts NONE YET — create the first administrator: ...
```

Send a test message from the same machine to see it arrive once you are signed in: `logger -n 127.0.0.1 -P 1514 -d "hello from $(hostname)"`.

With the `.tar.gz` from the [download page](https://meshwatch.app/syslogwatch/?utm_source=github#downloads), the wrapper, the unit file and `README-headless.txt` are in the unpacked folder. Install the libraries listed in `README-headless.txt` yourself — the wrapper names any that are missing — and note that the unit file expects the app in `/opt/SyslogWatch`.

### Create the first administrator

Nobody can sign in until an administrator exists, and for safety the first one can only be created **from the server itself** — otherwise anyone on the network could claim it before you. Either open `https://localhost:8514/` in a browser on the server, or tunnel to it from your PC and open the same address there:

```
ssh -L 8514:127.0.0.1:8514 user@server
```

Or create it on the command line (it asks for the password twice and does not show it; at least 12 characters). For a service, run it as the service user with the service’s data folder:

```
sudo -u syslogwatch SYSLOGWATCH_DATA_DIR=/var/lib/syslogwatch/SyslogWatch /opt/SyslogWatch/syslogwatch-headless --create-admin admin
```

### Open the console from your own computer

The console listens on all interfaces, so `https://<server>:8514/` opens from any browser on your network. Open TCP 8514 in the server’s firewall if it has one (RHEL: `firewall-cmd --add-port=8514/tcp --permanent`, then `--reload`):

```
sudo ufw allow 8514/tcp
```

The certificate is self-signed, so the browser warns that it does not know it. Open the certificate details, check that its SHA-256 fingerprint is the one printed at start (the sign-in page shows it too), then continue and sign in with the administrator account. A plain `http://` address on the same port is redirected to `https://`. To keep the console on one address, add `--ui-host <address>`; `syslogwatch-headless --show-url` prints the address and the fingerprint again.

### Accounts and roles

**Administrator**: everything — settings, alert rules, the licence, accounts. **Viewer**: sees the logs, searches and exports reports, but cannot change anything — the server refuses it and the screen says so. Add people in the console under *Accounts* (top right), or on the server, as the service user with the same data folder as above:

```
syslogwatch-headless --add-user alice --role viewer
syslogwatch-headless --list-users
syslogwatch-headless --reset-password alice
```

`--reset-password` is for a forgotten password; it signs that person out everywhere. Sessions end after 12 hours without activity, on *Sign out*, and when the service restarts. Ten failed sign-ins a minute from one address, or five in a row for one account, lock further attempts for a while. Passwords are stored only as scrypt hashes (`users.json`, mode 0600).

### Run it as a service

A systemd unit is installed next to the wrapper; it starts the service with `--accept-eula`, so installing and enabling it means you accept the agreement. Create a service user, copy the unit and start it:

```
sudo useradd --system --home /var/lib/syslogwatch --create-home --shell /usr/sbin/nologin syslogwatch
sudo cp /opt/SyslogWatch/syslogwatch-headless.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now syslogwatch-headless
```

The console address and the certificate fingerprint are printed in the journal: `sudo journalctl -u syslogwatch-headless`. Create the first administrator as the service user (command above), then sign in from your PC. The default port 1514 needs no privilege. If you change it to 514 in Settings, uncomment the `AmbientCapabilities=CAP_NET_BIND_SERVICE` line in `/etc/systemd/system/syslogwatch-headless.service`, then run `sudo systemctl daemon-reload && sudo systemctl restart syslogwatch-headless`.

### Behind a corporate proxy

Server mode makes two kinds of outbound request, both to meshwatch.app: the once-a-day check for a newer version and the three [start-up signals](#start-up-signals). Receiving and the console are inbound and need no proxy. From 1.3.11, if the server reaches the Internet only through a proxy, uncomment the two `Environment=` lines in `/etc/systemd/system/syslogwatch-headless.service` and put in your proxy:

```
Environment=HTTPS_PROXY=http://proxy.example.com:3128
Environment=NO_PROXY=localhost,127.0.0.1
```

Then run `sudo systemctl daemon-reload && sudo systemctl restart syslogwatch-headless`. Nothing changes while the lines stay commented. To stop both requests altogether, add `Environment=MESHWATCH_DISABLE_UPDATE_CHECK=1` to the unit or create a `no-update-check` file in the data folder.

### HTTPS

The self-signed certificate lives in `<data folder>/tls` (`cert.pem`, `key.pem`, mode 0600). It is valid for 825 days and is replaced automatically 30 days before it expires — the log then says the fingerprint is new. Your own certificate: `--cert /path/fullchain.pem --key /path/privkey.pem` (the service user must be able to read both); the fingerprint shown is then that certificate’s. `--insecure-http` serves plain HTTP — use it only behind an HTTPS reverse proxy (nginx, Caddy) on the same machine, together with `--ui-host 127.0.0.1`. Requests that arrive through a proxy never count as “this machine”, so create the first administrator with `--create-admin`.

### Upgrading from 1.3.8 or 1.3.9 (token sign-in)

1.3.8 and 1.3.9 opened the screen with a one-time token (`ui-token` in the data folder). That token no longer opens anything; the console now uses accounts, and the journal says so on the first start. Create the first administrator as above and sign in with it — settings, data and the licence are kept. Your existing unit file in `/etc/systemd/system` still says `--ui-host 127.0.0.1`, so the console stays on that machine until you remove the option (the new unit file no longer has it, and it adds `--accept-eula`). If you put an HTTPS reverse proxy in front as 1.3.8 and 1.3.9 suggested, either point it at `https://127.0.0.1:8514` — the console now speaks HTTPS itself — or add `--insecure-http` to keep plain HTTP behind the proxy.

### Where the data lives

As a service: `/var/lib/syslogwatch/SyslogWatch` — settings, logs, the licence, the accounts (`users.json`) and the certificate (`tls/`). Run by hand, server mode uses the same folder as the desktop app for that user (`~/.config/SyslogWatch`), so a licence activated in one is active in the other. The service runs as its own user, so enter the licence key once in its console.

A server has no keyring, so the licence key, SMTP password and Central token are stored as files readable only by the service user (mode 0600). Settings says so.

The full notes are in `README-headless.txt` next to the wrapper; `syslogwatch-headless --help` lists the options.

## 6. Connect to MeshWatch Central

Optional. Central gathers alerts from several products into one inbox and correlates them by device. Only severity, host name and a one-line summary are sent to Central. Log contents never leave this computer.

1. In Central, open *Agents*, choose **SyslogWatch**, type any label you like — it is just a name to tell installations apart — and press *Issue token*. **The token is shown once.**
2. **Pick SyslogWatch in that dropdown.** A token belongs to the product it was issued for, and Central files every report under that product rather than under the application that sent it. A SyslogWatch installation given another product’s token connects and reports successfully, and its data appears under the other product while the SyslogWatch view stays empty — with no error at either end.
3. In SyslogWatch, open the MeshWatch Central settings and enter Central’s address as `http://<central-server>:8443` and the token. Use the server’s address, not `localhost`, unless Central runs on this same machine.
4. Press *Test connection*. When it succeeds, SyslogWatch saves the address and token and switches the connection on by itself; the button at the bottom becomes *Done*, which closes the dialog.

Alerts raised from then on appear in Central. Past alerts are not backfilled. The full walkthrough is in the [MeshWatch Central guide](https://meshwatch.app/docs/central/?utm_source=github).

## 7. Troubleshooting

### Nothing is arriving

The firewall is the usual reason — see section 4. After that, check that the device is pointed at this computer’s current local IP address; a DHCP lease can move it.

### Test connection to Central fails

*bad-token* means the token is wrong or was revoked — issue a new one. *unreachable* means the address is wrong or a firewall is in the way; port 8443 must be open on the Central server. Note it is `http://`, not `https://`, unless you put a reverse proxy in front of Central. *wrong-product* means the token was issued for a different product; the message names which one. Issue a token for SyslogWatch instead and revoke the other. If the address looks right but Central is still unreachable, check it for a typo: most mistyped addresses are still valid addresses — `127.0.0.01` is read as `127.0.0.1` and `192.168.001.5` as `192.168.1.5` — so the connection quietly goes somewhere else. In the current releases these results are shown as sentences — a token Central refuses is explained as possibly revoked or issued by a different Central — and the code itself appears when you hover over the message.

### Central shows this agent as “connected”, but nothing arrives

That is not a failure. *connected* means the test succeeded and nothing has been sent yet; the row switches to *reporting* on the first real report, because a product sends only when something happens. SyslogWatch switches to *reporting* when the first matching log line arrives. A row still reading *waiting* has never reached Central.

### It prints `Missing X server or $DISPLAY` on a Linux server

That is the desktop app asking for a screen; nothing is wrong with the install. Run it from a desktop session, or on a server without one use the headless mode — see [section 5](#5-run-on-a-server-without-a-desktop-server-mode).

### Problems that affect every product

A blank window after upgrading, Ubuntu 24.04 refusing to start the app, credentials stored as plain text on Linux without a keyring, alert email not being delivered — these are the same on every product and are collected on the [support page](https://meshwatch.app/support?utm_source=github).

### Still stuck

Write to [support@meshwatch.app](mailto:support@meshwatch.app) with the version number and what you expected to happen. First reply within two business days, Monday to Friday.
