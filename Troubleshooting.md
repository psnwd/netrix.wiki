# Troubleshooting

Start with **Options > Diagnostics** (or `Netrix.exe --diagnostics`). It separates DNS, server, ad blocker and HTTPS failures in seconds. See [Diagnostics and Logs](Diagnostics-and-Logs).

## Connections

| Symptom | Likely cause | Fix |
|---|---|---|
| Nothing connects | Server down, wrong credentials, blocked port | Check the server delay. If it is negative, test the endpoint from another client. Read `logging\application.log` for the first error. |
| Tunnel is up but pages do not load | DNS or the proxy path | Run Diagnostics. DNS fails + server OK = resolver problem. DNS OK + HTTPS fails = proxy/TLS problem. |
| One site hangs, others work | IPv6 path missing | Look for "no working IPv6 path" in the log. Try a server with IPv6, or set `ProxyIPv6` to `false` in `data\settings.json`. |
| Everything is slow | Server, route, or MTU | Compare servers in the Gaming window. Try the 1400 MTU preset on mobile/CGNAT links. |
| HTTPS certificate errors | Server TLS or interception | Turn off **TLS AllowInsecure** if it is on and the server has a valid certificate. Do not leave it on "to make it work". |
| Login or checkout broke after enabling the ad blocker | A list blocked a required domain | Add the domain to **Never block**, save, retry. |
| A subscription update removed servers | The update replaces that subscription's group | Check the subscription remark/group. Servers in other groups are untouched. |
| Update check fails | No release, network, or API limit | Download manually from Releases. An update is optional; your `data\` folder is compatible. |

## TUN mode

| Symptom | Fix |
|---|---|
| TUN will not start | Run as administrator. Check `bin\wintun.dll` exists and the release was extracted completely. |
| Adapter created but no traffic | Check the mode's Handle list includes `0.0.0.0/0`, and the bypass list does not contain your destination. |
| Local devices unreachable | Add their ranges to **Bypass** or **Global Bypass IPs**. |
| DNS stops when the tunnel breaks | Expected with **Strict** on. Turn Strict off to allow the physical adapter fallback, or fix the tunnel. |
| IPv6 leaks or hangs | Set `ProxyIPv6` to `false` to keep IPv6 out of the tunnel, or fix the server's IPv6 path. |
| Hotspot does not start | **Share over Wi-Fi hotspot** needs a Wi-Fi adapter and the Windows mobile hotspot feature. Check the log; a stale preferred interface is cleaned on start. |

## Process mode

| Symptom | Fix |
|---|---|
| A program is not proxied | The Handle regex must match its full path. Add `.*name\.exe.*` while testing, then tighten it. |
| Everything is proxied | Check Bypass rules and that the program is not a child of a handled process. **Handle child process** affects this. |
| UDP or a game breaks | Enable **Handle UDP**. Some games need ICMP too. |
| DNS resolves to the wrong region | Use **Handle DNS** with a suitable DNS host, or **Handle DNS through proxy**. |
| NF service errors | **Options > Uninstall NF Service**, then start again so it is reinstalled. Reboot if the driver is stuck. |

## Share mode

| Symptom | Fix |
|---|---|
| Share mode does not start | Install [Npcap](https://npcap.com). Check the **Argument** field is valid for `pcap2socks`. |
| Devices connect but cannot browse | Give them this PC's address as gateway and DNS, or use the hotspot option. Check Windows Firewall allows the forwarded traffic. |
| Kill switch refuses to engage | It cannot be combined with **Share over Wi-Fi hotspot**. Turn one off. |
| Traffic is not counted | Share mode counts what `pcap2socks` forwards. The hotspot value is separate unless combined in Settings. |

## Web mode

| Symptom | Fix |
|---|---|
| Some apps ignore the proxy | They do not read the Windows system proxy. Use TUN or Process mode. |
| System proxy left behind after a crash | Start Netrix again; it restores the previous values. |
| Bypass list does not work | **Bypass** is the Windows `ProxyOverride` list, semicolon-separated, not a regex list. |

## Ports and services

| Symptom | Fix |
|---|---|
| "The port is in use" | Another process owns 2801/2802 or the mode port. Netrix kills its own stale helpers; for a foreign process, close it or change the port in Settings. |
| "The port is reserved by system" | Windows excluded that port. Pick another. |
| Stale helper processes after a crash | Exit Netrix, then check Task Manager for `tun2socks`, `v2ray`, `pcap2socks`, `aiodns`, `Redirector`. Kill them and start again. |

## Network left broken

If the internet is gone after a crash or a forced exit:

1. Start Netrix again and let it initialise. It restores the system proxy, clears stale tunnel routes and lifts a kill switch that was engaged.
2. If needed, use **Options > Remove Netrix Firewall Rules**.
3. If a TUN adapter remains, disable it in `ncpa.cpl` or reboot. A Windows restart always clears it.
4. Last resort: `netsh winsock reset` and reboot. This resets more than Netrix, so try the steps above first.

## Updates

| Symptom | Fix |
|---|---|
| An update broke something | A failed apply restores the previous files automatically. If the new version starts and crashes before its window appears, the next start detects the marker and rolls back. |
| Update is refused | The release is unsigned or signed with the wrong key. Download it manually only if you trust the source. |
| Update prompt is huge | Fixed in 2.1.2: notes open in a resizable, scrollable dialog. |

## Getting help

- Search or open an [issue](https://github.com/psnwd/netrix/issues).
- Attach the diagnostics report and the relevant log lines, with secrets removed.
- Say which mode, protocol and Windows build you use.
- For vulnerabilities, use the [Security tab](https://github.com/psnwd/netrix/security) instead.

## Related pages

- [Diagnostics and Logs](Diagnostics-and-Logs)
- [DNS](DNS)
- [Modes](Modes)
- [Files and Backup](Files-and-Backup)
