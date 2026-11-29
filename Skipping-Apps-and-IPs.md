# Skipping Apps and IPs

Netrix is most useful when it is selective. Bypass rules keep local traffic, games and work apps off the tunnel.

## Skip a program

Use a **Process mode** and add the program to its **Bypass** list.

1. Select the Process mode.
2. Open the mode editor.
3. Add a regular expression to **Bypass**, for example `chrome.exe`.
4. Press **Start**.

The ready-made **Global Bypass Apps** mode does the opposite of a whitelist: it handles `.*` and bypasses a short list of common apps. Edit that list to match your machine.

### Rule syntax

- Entries are regular expressions, matched against the full path of the executable.
- Bypass wins over Handle.
- Plain exe names are the usual choice: `chrome.exe`, `steam.exe`, `qbittorrent.exe`.
- Anchor when the name is a common substring: `(?i)\\firefox\.exe$`.
- Folder-wide rules need escaped backslashes: `\\Steam\\steamapps\\`.

> TUN mode cannot skip by program. Windows routes packets by address, not by the process that created them.

## Skip an IP or range

Use a **TUN mode** and add the address to its **Bypass** list.

```text
192.168.0.0/16
10.0.0.0/8
203.0.113.7/32
```

To skip an address in **every** TUN mode, use **Settings > WinTUN > Global Bypass IPs**. That list is merged into each TUN mode at start.

The shipped **Bypass LAN** mode is the common starting point:

```text
# Bypass LAN, 2
10.0.0.0/8
172.16.0.0/16
192.168.0.0/16
```

## Skip by domain

Domain-level bypass is a DNS decision, not a routing decision:

- **Ad blocker > Never block** only affects the ad blocker. It does not bypass the tunnel.
- To resolve a name locally, use a Process mode with DNS hijacking, or turn off DNS handling for that program.
- In TUN mode, a domain that resolves to a bypassed address follows the address rule. There is no per-domain bypass.

## Common setups

| Goal | Setup |
|---|---|
| Proxy everything, reach the printer and NAS directly | TUN **Bypass LAN** |
| Proxy only a game launcher and its game | Process mode, both exes in Handle |
| Proxy everything except Discord and Steam | Process mode **Global Bypass Apps**, add `discord.exe`, `steam.exe` |
| Send only work traffic through the office proxy | Process mode with the work apps in Handle |
| Use a phone through this PC | Share mode, or TUN with **Share over Wi-Fi hotspot** |

## Things that surprise people

- **Bypass is not a firewall.** A bypassed app can still reach the internet directly. If you need to prevent leaks, use the [kill switch](Gaming#kill-switch), knowing it also blocks bypassed apps.
- **Local addresses need a route.** If you bypass `192.168.0.0/16` but your LAN is on `10.x`, add `10.0.0.0/8`.
- **A domain can resolve to several addresses.** Bypassing one IP does not bypass every address behind a CDN name.
- **IPv6 is separate.** A bypass list that only contains IPv4 ranges does not skip IPv6 traffic. Disable `ProxyIPv6` in `data\settings.json` if the server has no IPv6 path, or add the IPv6 range you need.

## Related pages

- [Modes](Modes)
- [DNS](DNS)
- [Gaming](Gaming)
- [Settings Reference](Settings-Reference)
