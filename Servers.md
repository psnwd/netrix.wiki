# Servers

A server is the endpoint Netrix sends traffic to. Netrix ships the client cores; it does not provide servers or subscriptions.

## Supported protocols

| Protocol | Type name | Share-link scheme | Notes |
|---|---|---|---|
| Shadowsocks | `SS` | `ss://`, `ssd://` | AEAD and 2022 ciphers supported; optional SIP003 plugin. |
| ShadowsocksR | `ShadowsocksR` | `ssr://` | Protocol and obfs settings are part of the link. |
| SOCKS5 | `Socks5` | — | Add by hand. Optional username and password. |
| SSH | `SSH` | `ssh://` | Password or private key; optional host public key. |
| Trojan | `Trojan` | `trojan://` | TLS; optional camouflage host. |
| VMess | `VMess` | `vmess://` | v2rayN-style JSON link or the newer URI form. |
| VLESS | `VLESS` | `vless://` | TLS/Reality transport options as supported by the bundled core. |
| WireGuard | `WireGuard` | `wireguard://` | Local address, peer public key, private key, optional preshared key, MTU. |

The type name is what appears in `data\settings.json` and in the server list prefix, for example `[SS][NONE] My server`.

## Adding a server

### By hand

Open **Server** in the menu bar, or the add button next to the server list, and choose the protocol. The form only shows fields that protocol uses. Give the server a **remark** — the remark is what quick-start profiles store, so a stable name is worth the effort.

### From the clipboard

Copy one or more share links, then choose **Server > Import Servers From Clipboard**. Netrix parses each line, adds every link it recognises, and ignores everything else. This is the fastest way to move servers from another client.

The supported schemes are the ones in the table above. SOCKS5 has no standard share link, so add it by hand.

### From a subscription

Use **Subscription > Manage Subscriptions** to store a URL, then **Subscription > Update Servers** to fetch it. The response may be a plain list of share links or a base64-encoded list, which is what most providers return. See [Profiles and Subscriptions](Profiles-and-Subscriptions).

## Managing the list

- **Groups.** The `Group` field is free text and is shown in the server list. It is a label, not a filter; use it to keep providers or regions apart.
- **Remark.** Shown in the list and stored by profiles. If you rename a server, existing profiles that referenced the old name stop matching.
- **Edit / clone / delete.** Use the buttons next to the list. Cloning is useful for testing a second port or cipher without retyping everything.
- **Reordering.** The selected server is remembered between runs.

## Delay test

Netrix tests the selected server and, while the window is open, the rest of the list:

- Three probes run at once; the first answer wins.
- **TCPing** (default) connects to the server port. **ICMPing** sends a ping. Switch under **Settings > General > Ping Protocol**. ICMP can be blocked or deprioritised, so TCP is usually the better signal.
- **Detection Tick** sets how often the list is re-tested (default 10 s). **Delay test after start** sets a separate interval after the tunnel starts; `-1` disables it.
- Testing pauses while the window is minimised or in the tray, so an idle Netrix does not keep probing.

A negative or missing number means no answer. It does not always mean the server is dead: a firewall may drop the probe while still allowing real traffic.

## Which server should I pick?

- Lowest delay is a good start, but it is not the whole story. Jitter and loss matter for games and calls — see [Gaming](Gaming).
- If a server has no IPv6 path, TUN mode with IPv6 enabled detects this and rejects IPv6 connections so apps fall back to IPv4 quickly instead of hanging.
- If NAT shows `NoUDP`, the server may not relay UDP. That breaks some games and voice chat even when browsing works.

## Security notes

- Server credentials are stored in `data\settings.json` in readable JSON. The folder is as sensitive as your browser profile: do not sync it to a public location, and redact it before sharing logs or bug reports.
- A share link contains the password. Treat links and subscription URLs like passwords.
- **Settings > V2Ray > TLS AllowInsecure** disables certificate verification. It is there for broken test servers; leave it off for anything real.
- Only run servers you are authorised to use.

## Related pages

- [Modes](Modes) — what to do with the server once it is added
- [Profiles and Subscriptions](Profiles-and-Subscriptions)
- [Troubleshooting](Troubleshooting)
