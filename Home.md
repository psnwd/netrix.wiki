# Netrix

**A proxy client for Windows.** Send one app, the whole PC, or other devices through a proxy server.

Netrix is a fork of [Netch](https://github.com/NetchX/Netch) rebuilt on .NET 10. It runs as a normal desktop app, needs administrator rights for its drivers and routes, and keeps all of its settings in a `data\` folder next to `Netrix.exe`.

| | |
|---|---|
| **Version** | 2.1.4 |
| **Platform** | Windows 10 / 11, x64 |
| **Runtime** | .NET 10 |
| **License** | GPLv3 |
| **Download** | [Latest release](https://github.com/psnwd/netrix/releases) |

## Quick start

1. **Download** `Netrix.7z` from [Releases](https://github.com/psnwd/netrix/releases) and unpack it anywhere. Extract every file: the app refuses to start without `bin\`.
2. **Run `Netrix.exe` as administrator.** TUN and Process modes install drivers and change routes.
3. **Add a server:** use the *Server* menu, paste a share link and choose *Import Servers From Clipboard*, or add a subscription under *Subscription*.
4. **Pick a mode.** If you are unsure, choose a TUN mode such as **Bypass LAN**.
5. **Press Start.** The number next to each server is its delay in ms; lower is faster.

> New to Netrix? Open **Help > Documentation** inside the app. Every control has a tooltip.

![Netrix modes help](https://raw.githubusercontent.com/psnwd/netrix/main/.assets/screenshot-modes.png)

## What Netrix can do

- **Four ways to route traffic:** a single program (Process), the whole PC (TUN), other devices on the network (Share), or apps that honour the Windows system proxy (Web).
- **Eight server protocols:** Shadowsocks, ShadowsocksR, SOCKS5, SSH, Trojan, VMess, VLESS and WireGuard.
- **A built-in DNS service** with caching, DNS-over-TLS, and a fallback that keeps name resolution alive when the tunnel cannot carry it.
- **An ad blocker** that merges public lists and applies them through DNS, the local proxy, or the Windows hosts file.
- **Gaming tools:** path quality (round trip, jitter, loss), MTU presets, a watchdog, a kill switch and auto-start profiles.
- **Signed updates** with rollback if applying an update fails.

## Wiki map

### Using Netrix
- [Getting Started](Getting-Started) — install, first server, first connection
- [Servers](Servers) — protocols, share links, subscriptions
- [Modes](Modes) — Process, TUN, Share and Web explained
- [Skipping Apps and IPs](Skipping-Apps-and-IPs) — bypass rules that work
- [Profiles and Subscriptions](Profiles-and-Subscriptions) — one-click setups and auto-updating server lists

### Features
- [DNS](DNS) — resolver, DNS-over-TLS, fallback and Strict mode
- [Ad Blocking](Ad-Blocking) — lists, scopes, limits and updates
- [Gaming](Gaming) — path quality, watchdog, kill switch, auto profile
- [Status Bar](Status-Bar) — NAT type, speed, hotspot usage
- [Diagnostics and Logs](Diagnostics-and-Logs) — find out what is broken

### Reference
- [Settings Reference](Settings-Reference) — every tab and option
- [Files and Backup](Files-and-Backup) — what lives where, how to reset safely
- [Troubleshooting](Troubleshooting) — symptom to fix
- [FAQ](FAQ) — short answers to common questions

### Development
- [Building from Source](Building-from-Source) — toolchain, build scripts, tests
- [Architecture](Architecture) — components, runtime flow, extension points
- [Security and Updates](Security-and-Updates) — admin model, signatures, reporting

## Credits

Netrix is based on [Netch](https://github.com/NetchX/Netch), Copyright (c) 2019 AmazingDM and contributors. Third-party components are listed in `Netrix/NOTICE.txt` and `Storage/README.md`. Netrix is licensed under the [GPLv3](https://github.com/psnwd/netrix/blob/main/LICENSE).
