# Settings Reference

Open **Settings** from the main window. Changes are applied when you press **Save** (or Enter); closing the window without saving discards them.

## General

| Option | Default | What it does |
|---|---|---|
| **Socks5 / HTTP local port** | 2801 / 2802 | Ports of the local proxy. Hover the status text to see them when the bar is crowded. |
| **Allow other Devices to connect** | off | Binds the local proxy to `0.0.0.0` instead of `127.0.0.1`, so other devices can use this PC as a proxy. Only enable it on a trusted network; there is no authentication unless the server itself provides it. |
| **Ping Protocol** | TCPing | How server delay is measured: TCP connect or ICMP echo. |
| **Profile Count** | 4 | Number of quick-start buttons. `0` hides the Profiles box. |
| **Detection Tick (sec)** | 10 | How often the server list is re-tested while the window is open. |
| **Delay test after start (sec)** | `-1` | Separate re-test interval once the tunnel runs. `-1` disables it. |
| **STUN Server** | `stun.1und1.de` | Server used by the NAT type test. Only servers that can answer the test are listed. |
| **Language** | System | UI language. `zh-CN` and English ship with the app; a missing string falls back to English. |

## Process Mode

These options configure the NetFilter driver used by **Process** mode.

| Option | Default | What it does |
|---|---|---|
| **Handle TCP** | on | Capture TCP from handled programs. |
| **Handle UDP** | on | Capture UDP. Needed for games, QUIC and many voice apps. |
| **Handle ICMP** | off | Capture ping. Leave off unless a game needs it. |
| **Handle DNS (DNS hijacking)** | on | Redirect DNS lookups of handled programs to the DNS server below. |
| **DNS** | `1.1.1.1:53` | Resolver used for hijacked lookups. |
| **Handle handled process's DNS** | on | Restrict DNS handling to the chosen programs rather than every program. |
| **Handle DNS through proxy** | on | Send lookups through the proxy instead of resolving locally. |
| **Handle child process** | off | Apply the rules to processes started by a handled program. |
| **ICMP delay (ms)** | 10 | Artificial delay added to captured ICMP. |

## WinTUN

These options configure the virtual adapter used by **TUN** mode.

| Option | Default | What it does |
|---|---|---|
| **Address** | `10.0.236.10` | Address of the virtual adapter. Change only if it clashes with your LAN. |
| **Netmask** | `255.255.255.0` | Netmask of the adapter. |
| **Gateway** | `10.0.236.1` | Gateway of the adapter. Normally the first address in its subnet. |
| **Use custom DNS** | off | Use the DNS below instead of Netrix DNS (AioDNS). |
| **DNS** | `1.1.1.1` | Resolver used when custom DNS is on. |
| **Proxy DNS** | off | Send custom DNS lookups through the proxy. |
| **Global Bypass IPs** | empty | Addresses and ranges that no TUN mode proxies. |
| **Share over Wi-Fi hotspot** | off | Start the Windows mobile hotspot from the tunnel so connected devices use the proxy. |
| **Combine hotspot usage in the total** | off | Add hotspot traffic to **Used** instead of showing a separate `Hotspot:` value. |

### Global Bypass IPs

A list of CIDR ranges merged into every TUN mode. Use it for a printer, a NAS, a corporate VPN or a game's local subnet that must not go through the proxy.

## V2Ray

Options for the bundled VMess/VLESS/Trojan core.

| Option | Default | What it does |
|---|---|---|
| **FullCone Support** | on | Full-cone NAT for UDP, better for games. The server must run Xray-core 1.3.0 or newer. |
| **TLS AllowInsecure** | off | Accept invalid or self-signed certificates. This weakens TLS; leave it off for real servers. |
| **Use Mux** | off | Multiplex many requests over one connection. Faster starts, sometimes lower single-stream throughput. |
| **TCP FastOpen** | off | Send data with the handshake. Needs support at both ends. |
| **KCP** | defaults | mKCP transport tuning: MTU, TTI, uplink/downlink capacity, read/write buffer, congestion control. Leave it alone unless your server tells you otherwise. |

## Others

| Option | Default | What it does |
|---|---|---|
| **Exit when closed** | off | Closing the window quits Netrix. Off keeps it in the tray. |
| **Stop when exited** | off | Stop the tunnel when the app quits. |
| **Start when opened** | off | Start the tunnel automatically with the selected server and mode. |
| **Minimize when started** | off | Hide to the tray after the tunnel starts. |
| **Run at startup** | off | Start Netrix when you sign in to Windows. |
| **Check update when opened** | on | Look for a new version at launch. |
| **Disable Support Warning** | off | Hide the warning shown on an unsupported Windows build or CLR. |
| **Check Beta update** | off | Also offer pre-release versions. |
| **Update Servers when opened** | off | Refresh subscriptions at launch. |
| **Show download and upload separately** | off | Split the status bar total into `↓`/`↑`. The local port text is hidden while it is on; hover the status text to see the ports. |

## AioDNS

See [DNS](DNS) for the full explanation.

| Option | Default | What it does |
|---|---|---|
| **China DNS** | `tcp://223.5.5.5:53` | Resolver for names in the bundled China rule list. |
| **Other DNS** | `tcp://1.1.1.1:53` | Resolver for everything else. |
| **Listen Port** | 53 | Local port of the DNS service. Change only if it is taken. |
| **Strict** | off | Fail lookups instead of falling back to the physical adapter's resolver. |

Formats: `tcp://host:port`, `udp://host:port`, `tls://host:853` (DNS-over-TLS).

## Settings file

Everything on these tabs is stored in `data\settings.json`. Some values are only exposed as JSON, for example:

- `TUNTAP.ProxyIPv6` — include IPv6 in the tunnel (default `true`).
- `V2RayConfig.V2rayNShareLink` — emit v2rayN-style VMess links.
- `ProfileTableColumnCount` — columns in the profile grid.
- `RequestTimeout` — download timeout in ms.

The app validates and migrates several values on load: ad-block intervals are clamped, hagezi URLs are updated, invalid allow-list entries are dropped, and the gaming MTU is clamped to 1280–1500.

## Related pages

- [DNS](DNS)
- [Ad Blocking](Ad-Blocking)
- [Gaming](Gaming)
- [Files and Backup](Files-and-Backup)
