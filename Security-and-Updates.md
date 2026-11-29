# Security and Updates

Netrix runs as administrator, loads a kernel driver, and rewrites proxy and route settings. Treat it like any other privileged network tool.

## The privilege model

| Component | Runs as | Why |
|---|---|---|
| `Netrix.exe` | The user, elevated | Creates adapters, changes routes, writes the hosts file, manages firewall rules. |
| NetFilter driver (`nfdriver.sys`, `nfapi.dll`, `Redirector.bin`) | Kernel / service | Captures per-process traffic for Process mode. |
| `tun2socks.bin` + `wintun.dll` | Elevated helper | Moves packets between the WinTUN adapter and the local SOCKS5 proxy. |
| `pcap2socks.exe` | Elevated helper | Captures and forwards traffic for Share mode. |
| `aiodns.bin` | Elevated helper | Local DNS service on port 53. |

Only run Netrix from a folder you trust. It adds its own `bin\` folder to `PATH`, runs helpers from there, and creates firewall rules for programs in the install folder. A writable install folder is therefore part of the trust boundary — do not install into a world-writable directory.

## Local proxy exposure

By default the local proxy listens on `127.0.0.1`. **Settings > General > Allow other Devices to connect** changes this to `0.0.0.0`.

- There is no additional authentication in front of the local proxy. Anyone who can reach the port can use your server.
- Only enable it on a trusted network.
- Prefer the Wi-Fi hotspot option or Share mode, which you can stop quickly.
- Windows Firewall may prompt the first time; allow it only for the network profile you intend.

## Credentials at rest

Server passwords, WireGuard private keys and subscription tokens are stored in `data\settings.json` as readable JSON. Netrix does not encrypt this file.

- Protect the folder with your Windows account permissions.
- Do not sync it to a public or shared location.
- Redact addresses, usernames, passwords and tokens before posting a log or settings file.
- A subscription URL often contains a token. Treat it as a password.

## Updates

Netrix updates in place from a release archive:

1. The app checks the release feed (if enabled).
2. It downloads the asset matched by name.
3. It verifies the archive against an **ECDSA P-256 signature** with the project's public key, which is compiled into the app. It also checks the file hash.
4. It writes a marker, replaces the files, and keeps the old ones as `*.old`.
5. On the next start, if the marker is still present because the new version died before showing its window, the `*.old` files are restored.
6. If applying the update fails, every `.old` file is restored.

The signature matters: a hash published next to the download only proves the file matches that release, not who made it. An unsigned or badly signed archive is refused.

The private key lives only in the CI secret `UPDATE_SIGNING_KEY`. `sign.ps1 -Verify` checks an archive against the public key embedded in the app.

### Manual updates

You can always download the archive yourself and replace the program files, keeping `data\`. A manual archive bypasses the in-app signature check, so verify the source and the published checksum.

## Firewall and kill switch

The kill switch (see [Gaming](Gaming#kill-switch)) changes the outbound default action to Block and allows Netrix's programs. It is opt-in and cannot be combined with hotspot sharing.

If Netrix dies while the kill switch is engaged, the next launch lifts the block before doing anything else. If you delete the folder without starting it again, remove the Netrix firewall rules from Windows Defender Firewall manually.

## What Netrix does not do

- It does not provide anonymity. The server operator can see your traffic metadata, and the destination sees the server's address.
- It does not bypass a captive portal, a firewall that blocks the server port, or a network that blocks VPN-like traffic.
- It does not validate that a subscription is trustworthy. A subscription can point at any server; it is code-adjacent configuration, not a security boundary.
- It does not sandbox helper processes beyond the Windows job object used to clean them up.

## Reporting a vulnerability

Do **not** open a public issue, discussion or pull request for a security problem.

1. Open the [Security tab](https://github.com/psnwd/netrix/security).
2. Choose **Advisories** → **Report a vulnerability**.
3. Include the Netrix version, Windows version, mode, protocol, reproduction steps, expected impact, and the relevant log lines with secrets removed.

If private reporting is unavailable, open a short issue asking for a private channel and include no details.

### Scope

In scope: the Netrix application, its native helpers, the update mechanism, configuration handling, and privilege boundaries around admin rights, drivers and local proxy ports.

Out of scope: vulnerabilities in third-party components (v2ray/Xray, WinTUN, pcap2socks, aiodns, Npcap, the .NET runtime). Report those upstream, and tell the project when Netrix's use of them makes the issue exploitable.

Only the latest release receives fixes. Response times are best effort; there is no bug bounty.

## Related pages

- [Gaming](Gaming)
- [Diagnostics and Logs](Diagnostics-and-Logs)
- [Files and Backup](Files-and-Backup)
- [Building from Source](Building-from-Source)
