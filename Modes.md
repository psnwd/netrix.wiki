# Modes

A **mode** decides which traffic goes through the proxy. The server is the destination; the mode is the net you cast around your apps.

## At a glance

| Mode | Proxies | Skips by | Needs | Best for |
|---|---|---|---|---|
| **Process** | Chosen programs, or everything except chosen programs | Program (regular expression on its path) | NetFilter driver | One app, a game launcher, a browser profile |
| **TUN** | The whole PC, IPv4 and IPv6 | IP address or range (CIDR) | WinTUN adapter | "Just make everything work", apps that ignore proxy settings |
| **Share** | Other devices on your network | — | [Npcap](https://npcap.com) | Phone, console or a second PC using this machine as a gateway |
| **Web** | Apps that honour the Windows system proxy | Windows proxy bypass list | Nothing extra | A quick, low-impact session |

The number in the mode list (`[1]`, `[3]`, …) is the internal mode type, not a priority.

## Process mode

Process mode intercepts traffic per program. It is the right choice when you want Discord through the proxy but not your backup tool, or the other way round.

### Rules

- **Handle**: programs to proxy. Entries are regular expressions matched against the full program path.
- **Bypass**: programs to leave alone. Bypass wins over Handle.
- **Global Bypass Apps** is a ready-made mode: Handle is `.*` and Bypass lists common apps to skip.

Examples:

```text
chrome.exe                  # any Chrome process
\\Steam\\steamapps\\        # anything under that folder
(?i)firefox\.exe$           # case-insensitive, end of path
```

The **Select** button adds every program in a folder; **Scan** lists the `.exe` files first.

### Process mode settings

**Settings > Process Mode** controls the driver:

| Option | Meaning |
|---|---|
| Handle TCP / UDP / ICMP | Which protocols are captured. UDP is needed for games and QUIC. |
| Handle DNS (DNS hijacking) | Redirect DNS queries to the address below. |
| DNS | The resolver used for hijacked lookups, default `1.1.1.1:53`. |
| Handle handled process's DNS | Also capture DNS from child processes of a handled program. |
| Handle DNS through proxy | Send DNS through the proxy instead of resolving locally. |
| Handle child process | Apply the rules to processes started by a handled program. |
| ICMP delay (ms) | Artificial delay for captured ICMP, useful for some games. |

### Limits

- TUN mode cannot skip by program: Windows routes by address only. If you need per-program control, use Process mode.
- A program that opens a raw socket or uses its own driver can escape a process-level redirect. TUN mode is the stronger net.

## TUN mode

TUN mode creates a virtual network adapter and becomes the default route. Every IP packet from the machine goes through it unless it matches a bypass rule.

### Rules

- **Handle**: IP ranges to send through the tunnel. Most TUN modes use `0.0.0.0/0`.
- **Bypass**: IP ranges to leave alone. A ready-made **Bypass LAN** mode skips `10.0.0.0/8`, `172.16.0.0/16` and `192.168.0.0/16`.
- **Settings > WinTUN > Global Bypass IPs** adds ranges that every TUN mode skips.

```text
0.0.0.0/0          # everything
192.168.0.0/16     # bypass the local network
203.0.113.7/32     # bypass one host
```

### IPv6

IPv6 is proxied by default (`ProxyIPv6` in `data\settings.json`, under `TUNTAP`). If the server has no working IPv6 path, Netrix detects it at start and rejects IPv6 connections, so apps fall back to IPv4 immediately instead of hanging. To keep IPv6 out of the tunnel entirely, set `ProxyIPv6` to `false`.

### DNS in TUN mode

The tunnel adapter gets a DNS server, which is what Windows needs before it reports the connection as working. See [DNS](DNS) for the resolver options and the fallback behaviour.

### Hotspot sharing

**Settings > WinTUN > Share over Wi-Fi hotspot** starts the Windows mobile hotspot from the tunnel. Windows does not offer a WinTUN adapter in the hotspot interface list, so Netrix writes the tunnel as the hotspot's public interface and starts tethering itself. On Stop it stops the hotspot it started and restores the previous interface.

This is different from Share mode: the hotspot is a Windows feature, while Share mode captures traffic with Npcap.

## Share mode

Share mode lets other devices use this PC as a proxy. It needs [Npcap](https://npcap.com); the traffic is captured and forwarded by `pcap2socks`.

- The **Argument** field is passed to `pcap2socks`. The default is `--preset uu`; presets and flags are documented by that project. Values from the UI are quoted before they reach the command line.
- The status bar counts the traffic the forwarder handles, so devices on a shared hotspot show up in **Used**.
- Share mode and the kill switch cannot be combined: forwarded traffic comes from a system service, which a per-program firewall rule cannot distinguish.

## Web mode

Web mode sets the Windows system proxy (HTTP/HTTPS) and restores the previous values when you stop — even if the app crashed and was restarted later. Only apps that read the system proxy use it; many games and some browsers with their own proxy settings do not.

- **Bypass** is the Windows `ProxyOverride` list, semicolon-separated. The shipped mode uses `<local>`.
- It requires no driver, so it is the lightest mode and the easiest to recover from.

## Which mode should I use?

1. **You want everything through the proxy, with the least fuss** → TUN, **Bypass LAN**.
2. **You want one program or a short list** → Process mode.
3. **A console or phone should use this PC** → Share mode, or TUN with **Share over Wi-Fi hotspot**.
4. **The app reads the Windows proxy and you do not want a driver** → Web mode.
5. **A game needs UDP and its launcher ignores proxy settings** → TUN mode, possibly with the gaming MTU preset. See [Gaming](Gaming).

## Mode files

Modes live in `mode\` and its subfolders. **Mode > Reload Modes** re-reads the folder without restarting the app. Putting a file named `disabled` in a subfolder hides that whole folder.

### JSON modes

A JSON mode starts with a type discriminator:

```json
{
  "type": "TunMode",
  "remark": { "en": "My tunnel" },
  "handle": [ "0.0.0.0/0" ],
  "bypass": [ "192.168.0.0/16" ]
}
```

| `type` | Class | Fields |
|---|---|---|
| `ProcessMode` | Redirector | `handle`, `bypass`, `filterTCP`, `filterUDP`, `filterICMP`, `filterDNS`, `filterParent`, `dnsHost`, `dnsProxy`, `handleOnlyDNS`, `icmpDelay`, `filterIntranet`, `filterLoopback` |
| `TunMode` | TunMode | `handle`, `bypass` |
| `ShareMode` | ShareMode | `argument` |
| `WebMode` | WebMode | `bypass` |

`remark` is a language map; Netrix picks the current language and falls back to `en`.

### Text modes

Text modes are the compact legacy format. The first line is metadata:

```text
# Name, 2
192.168.0.0/16
```

The second field is the mode kind:

| Number | Kind | Lines mean |
|---|---|---|
| `0` | Process | Programs to handle; a line starting with `!` is a bypass entry. |
| `1` | TUN | IP ranges to handle. |
| `2` | TUN | IP ranges to bypass; `0.0.0.0/0` is added to Handle automatically. |
| `6` | Share | The `pcap2socks` argument. |

Additional syntax:

- `// comment` and blank lines are ignored.
- `#include <other.h>` includes another text mode from `mode\`; `.h` becomes `.txt`. Process modes merge the included Handle and Bypass lists.

Treat the shipped text modes as templates. The mode editor creates JSON files under `mode\Custom\`, which is the format to use for your own modes; copying a text mode's rules into a JSON mode avoids mixing formats.

## Related pages

- [Skipping Apps and IPs](Skipping-Apps-and-IPs)
- [DNS](DNS)
- [Gaming](Gaming)
- [Troubleshooting](Troubleshooting)
