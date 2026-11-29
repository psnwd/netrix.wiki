# Getting Started

This page takes you from a fresh download to a working tunnel.

## Requirements

| Item | Requirement |
|---|---|
| Windows | Windows 10 or Windows 11, **x64**. Windows on ARM is not supported. |
| Runtime | Nothing to install: the release is self-contained (.NET 10 is bundled). |
| Rights | **Administrator.** Process and TUN modes install a driver/service and change routes. |
| Disk | Room for the extracted archive plus `data\`, `logging\` and `mode\` folders. |
| Network | A proxy server you are allowed to use. Netrix does not provide servers or subscriptions. |
| Share mode | [Npcap](https://npcap.com) installed. |
| TUN mode | `bin\wintun.dll` must exist — it is included in the release. |

> Netrix is a client. You need your own Shadowsocks, VMess, VLESS, Trojan, SSH, SOCKS5 or WireGuard endpoint, or a subscription from a provider.

## 1. Download and extract

Download `Netrix.7z` from [Releases](https://github.com/psnwd/netrix/releases) and unpack it into a folder you can write to, for example `C:\Tools\Netrix`.

Extract the **whole** archive. `Netrix.exe` is a single file, but the helper programs, drivers and translations live in `bin\`, `i18n\`, `mode\` and `storage` assets next to it. If `bin\` is missing or empty the app shows *"Please extract all files then run the program!"* and exits.

## 2. Run as administrator

Right-click `Netrix.exe` → **Run as administrator**. Accept the UAC prompt.

Process mode uses the NetFilter driver (`nfdriver.sys` / `nfapi.dll`) and TUN mode creates a WinTUN adapter and rewrites the routing table. Neither can work without elevation. Web mode alone would work unelevated, but the app is built around the elevated case.

The first start may show a Windows Firewall prompt for the local proxy. Allow it on private networks if you plan to share the proxy with other devices.

## 3. Add a server

There are three ways:

### By hand
Open the **Server** menu (or the add button) and fill in the form for your protocol. See [Servers](Servers) for the fields each protocol needs.

### From a share link
Copy one or more links to the clipboard:

```
ss://...
vmess://...
vless://...
trojan://...
ssh://...
wireguard://...
```

Then choose **Server > Import Servers From Clipboard**. Every recognised link becomes a server; unknown text is ignored.

### From a subscription
Choose **Subscription > Manage Subscriptions**, add the URL and a remark, then **Subscription > Update Servers**. Subscriptions can also refresh automatically when Netrix opens — see [Profiles and Subscriptions](Profiles-and-Subscriptions).

Once a server is selected, the number next to it is its **delay in milliseconds**. A dash or a negative value means the test did not get an answer.

## 4. Pick a mode

| Mode | Use it when |
|---|---|
| **TUN** | You want the whole PC, including apps that ignore proxy settings. Start with **Bypass LAN**. |
| **Process** | You only want chosen programs proxied, or everything except chosen programs. |
| **Share** | You want phones, consoles or other PCs on your network to use the proxy. |
| **Web** | You only need apps that honour the Windows system proxy. |

New to this? Pick **Bypass LAN** (TUN). It sends everything through the proxy except local network addresses.

See [Modes](Modes) for the trade-offs and rule syntax.

## 5. Press Start

The main button changes from **Start** to **Stop**. The status line reports each step (*Starting server*, *Starting TUN*, …). If a step fails, the app stops what it already started and shows the reason.

When the tunnel is up:

- The status bar shows the tunnel state, NAT type, and speed or usage.
- The tray icon appears. Closing the window can either minimise to the tray or exit, depending on **Settings > Others > Exit when closed**.
- Your normal browsing should now leave through the server.

## First-run checklist

- [ ] I extracted the archive completely and `bin\` is populated.
- [ ] I started Netrix as administrator.
- [ ] At least one server shows a sensible delay.
- [ ] I chose a mode (TUN **Bypass LAN** is a good default).
- [ ] The status bar shows a working tunnel and a NAT result.
- [ ] **Options > Diagnostics** passes DNS, server connection and HTTPS.

## If nothing works

1. Run **Options > Diagnostics** (or `Netrix.exe --diagnostics`). It tells you whether DNS, the server, or the HTTPS path is broken. See [Diagnostics and Logs](Diagnostics-and-Logs).
2. Read `logging\application.log`. Attach it to a bug report after removing server addresses and passwords.
3. Check [Troubleshooting](Troubleshooting).

## Updating

Netrix checks for updates when it opens (configurable in **Settings > Others**). Updates are signed with the project key and verified before they are applied; a failed update rolls back to the previous files. You can also download the new archive and replace the program files, keeping your `data\` folder.

Back up `data\` before a major update. See [Files and Backup](Files-and-Backup).

## Removing Netrix

1. Stop the tunnel.
2. Optional: **Options > Uninstall NF Service** and **Options > Remove Netrix Firewall Rules**.
3. Delete the Netrix folder. Everything, including settings and servers, is inside it.

If Windows is left without internet after a crash, start Netrix again once: it restores the system proxy and clears stale tunnel routes. See [Troubleshooting](Troubleshooting).
