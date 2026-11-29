# Files and Backup

Netrix is portable: everything it needs and everything it remembers lives in the folder you extracted it to. Nothing is written to the registry except the startup entry, the drivers, and optional firewall rules.

## Folder layout

| Path | Contents | Safe to delete? |
|---|---|---|
| `Netrix.exe` | The application. | No |
| `bin\` | Helper programs, drivers and their config: `wintun.dll`, `nfdriver.sys`, `nfapi.dll`, `tun2socks.bin`, `aiodns.bin`, `pcap2socks.exe`, `stun.txt`, `aiodns.conf`. | No |
| `data\` | Settings, servers, subscriptions, profiles and the ad-block cache. | Only to reset |
| `mode\` | Mode files and your custom modes. | Only to reset |
| `i18n\` | Translations. | No (UI strings) |
| `logging\` | Logs. Cleared at every start. | Yes, while Netrix is closed |
| `storage\` / release assets | Files copied into a release at build time. | No |

Process mode adds `bin\` to `PATH` for its child processes, which is why the helper programs are found by name.

## Inside data\

| File | Contents |
|---|---|
| `settings.json` | The single source of truth: servers, subscriptions, profiles, every setting. |
| `settings.json.bak` | The previous good copy. Loaded automatically if `settings.json` cannot be parsed. |
| `last.json` | The generated config handed to the VMess/VLESS/Trojan core for the current session. |
| `route.txt` | Generated route commands for the current TUN session. |
| `adblock\domains.txt` | The merged block list. |
| `adblock\hosts.backup` | A backup of the Windows hosts file before Netrix wrote its block. |
| `adblock\cache\` | Per-source downloads and the cache index. |

`settings.json` is human-readable JSON. It also contains passwords, private keys and subscription tokens in clear text. Treat the folder like a browser profile:

- Do not put it in a public repository or a shared cloud folder.
- Redact it before attaching it to a bug report.
- Restrict access to your Windows account.

## Backing up

1. Stop the tunnel.
2. Copy `data\` and `mode\` somewhere safe.

That is enough. `bin\`, `i18n\` and the executable come with the release. If you customized modes, keep `mode\Custom\` in particular.

## Restoring

1. Exit Netrix.
2. Replace `data\` and `mode\` with your backup.
3. Start Netrix as administrator.

If only `settings.json` is damaged, delete it and rename `settings.json.bak` to `settings.json`. If both are damaged, Netrix starts with defaults and an empty server list.

## Moving to a new PC

1. Copy the whole extracted folder, or install fresh and copy `data\` and `mode\`.
2. On first start, Process mode reinstalls its driver and TUN mode creates its adapter for that machine.
3. Firewall rules are recreated; a kill switch is not carried over.

The TUN adapter address (`10.0.236.10` by default) is a setting, not a machine identity. Change it if it clashes with the new LAN.

## Resetting

| Goal | Do this |
|---|---|
| Keep servers, reset one tab | Change that tab in Settings and Save. |
| Reset all settings but keep the server list | Exit, copy `settings.json`, delete `data\`, start once, then merge the `Server` array back by hand. |
| Start completely fresh | Exit, rename `data\` to `data.old\`, start Netrix. |
| Remove a custom mode | Delete its file in `mode\`, then **Mode > Reload Modes**. |
| Clear the ad-block cache | Delete `data\adblock\cache\`; keep `domains.txt` if you want the current list. |

## Uninstalling

1. Stop the tunnel.
2. **Options > Uninstall NF Service** (Process mode driver).
3. **Options > Remove Netrix Firewall Rules**.
4. Turn off **Run at startup** if it is on.
5. Delete the Netrix folder.

If you used the kill switch, make sure it was disengaged before deleting the folder. Starting the app once with the same folder lifts a stale block; deleting without starting can leave the firewall in Block state. In that case, remove the Netrix firewall rules from Windows Defender Firewall manually.

## Related pages

- [Settings Reference](Settings-Reference)
- [Ad Blocking](Ad-Blocking)
- [Diagnostics and Logs](Diagnostics-and-Logs)
- [Security and Updates](Security-and-Updates)
