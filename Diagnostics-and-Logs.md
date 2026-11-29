# Diagnostics and Logs

When the tunnel is up but something does not load, stop guessing and run the checks.

## Options > Diagnostics

The Diagnostics window runs four checks and reports each result with its own duration:

| Check | What it proves |
|---|---|
| **DNS lookup** | Whether names resolve at all, and what the current resolver answers. |
| **Ad blocker (DNS)** | Whether a known ad domain is refused, i.e. whether the block list is active in DNS. |
| **Server connection** | Whether the server hostname resolves and the port accepts a TCP connection. |
| **HTTPS through Netrix** | A real HTTPS request without an explicit proxy argument, so it uses the same DNS and route as your apps. |

Buttons: **Copy** puts the report on the clipboard, **Re-run** repeats the checks. Each check is timed, which makes a slow path obvious.

### Reading the result

| Result | Likely cause |
|---|---|
| DNS fails, server OK | The tunnel is up but its resolver does not answer. Check the [DNS settings](DNS), the server's DNS policy, and whether the tunnel carries UDP/TCP 53. |
| Server fails | The server is down, the port is closed, the hostname is stale, or a firewall blocks it. Try another server. |
| DNS and server pass, HTTPS fails | The proxy path or TLS is broken: wrong credentials, cipher mismatch, a blocked TLS version, or a server that is not actually proxying. |
| Everything passes, one app is broken | That app bypasses the tunnel, uses its own DNS-over-HTTPS, ignores the system proxy, or has its own network stack. |
| Ad blocker check resolves | The block list is not active, the DNS scope is off, or the test domain is in the allow list. |

### From the command line

```powershell
Netrix.exe --diagnostics
```

This runs the same checks without opening a window, prints the report to the console, writes `logging\diagnostics.txt`, and exits with code `0` only when everything answered. Useful for a script, a remote session, or a support request.

## Log files

| File | Contents |
|---|---|
| `logging\application.log` | The main log: start/stop steps and timings, helper output, warnings, exceptions. |
| `logging\<helper>.log` | Per-helper output, for example `tun2socks.log`, `v2ray.log`, `nfapi.log`. |
| `logging\diagnostics.txt` | The last command-line diagnostics report. |

Notes:

- `application.log` is capped at 10 MB and keeps three parts, so an old install cannot grow one unbounded file.
- **The `logging\` folder is cleared every time Netrix starts.** Copy the files you need before restarting.
- The log contains server addresses, ports, usernames and process names. Redact credentials before attaching it to an issue.

### What to include in a bug report

1. Netrix version and Windows version (`Netrix.exe --diagnostics` prints both).
2. Mode in use (Process, TUN, Share, Web) and server protocol.
3. The diagnostics report.
4. The relevant part of `application.log`, with secrets removed.
5. Steps to reproduce and what you expected.

Open an issue at [psnwd/netrix/issues](https://github.com/psnwd/netrix/issues). Security problems go through the [Security tab](https://github.com/psnwd/netrix/security), not a public issue.

## Useful menu commands

| Command | Use |
|---|---|
| **Options > Open Directory** | Opens the Netrix folder. |
| **Options > Show/Hide Console** | Shows the helper console output. |
| **Options > Clean DNS Cache** | Clears the app's DNS cache after a resolver change. |
| **Options > Uninstall NF Service** | Removes the NetFilter service used by Process mode. |
| **Options > Remove Netrix Firewall Rules** | Removes rules Netrix added, including a stuck kill switch. |
| **Help > Check for update** | Manual update check. |

## Related pages

- [Troubleshooting](Troubleshooting)
- [DNS](DNS)
- [Security and Updates](Security-and-Updates)
