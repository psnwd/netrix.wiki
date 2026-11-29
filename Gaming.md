# Gaming

**Options > Gaming...** is the window for playing through the tunnel. It measures the path, picks a server, and switches on the helpers that matter when a game is running.

## Path quality

The path test sends 10–12 probes through the route currently in use and reports:

| Metric | Meaning | What good looks like |
|---|---|---|
| **Round trip** | Average time to the server and back, in ms. | Low and stable. |
| **Jitter** | Mean difference between consecutive samples. | Under ~10 ms for shooters and voice. |
| **Loss** | Share of probes that never answered. | 0%. Even 1–2% is felt. |

Games feel jitter and loss before they feel the average. A 40 ms route with 1 ms jitter is usually better than a 25 ms route that swings by 30 ms.

A sparkline shows the last twenty measurements. A flat high line is a busy but stable route; a spiky line is an unstable one.

## Servers

The server table lists every server with:

- **Country**, looked up in the bundled GeoLite2 database.
- **Delay**, the same number as the main window.
- **Sparkline** of recent measurements.
- **Use best**, which selects the server with the lowest known delay in the main window.

The country lookup is local; no request leaves the machine to label a server.

## TUN MTU

**MTU** is the tunnel adapter's maximum packet size. The default is 1500. The gaming preset sets **1400**, which keeps game UDP from fragmenting on mobile, PPPoE and CGNAT links.

- Range: 1280–1500.
- Saving applies the value to a running tunnel.
- If games stutter or disconnect but web traffic is fine, try 1400. If a game refuses large packets, try 1380.

## Watchdog

Off by default. While the tunnel runs, the watchdog checks every N seconds (default 30, range 10–600) that:

1. the server hostname still resolves, and
2. the server still accepts a connection.

After two consecutive failures it restarts the tunnel, and the window state follows. After three restarts in a row it backs off for five minutes instead of looping.

Use it on links that drop often, such as mobile tethering. Leave it off on a stable connection; a restart interrupts every open connection.

## Kill switch

Off by default. While engaged, the Windows firewall's outbound default action becomes **Block**, and only Netrix's own programs are allowed. Traffic that would escape around a dead tunnel is dropped instead of leaking your real address.

Important consequences:

- It also blocks programs a mode deliberately lets bypass the tunnel.
- It **cannot** be combined with **Share over Wi-Fi hotspot**. Forwarded device traffic is sent by a system service, and a per-program rule cannot tell it apart from everything else.
- The previous firewall state is restored on Stop, on exit and at the next start.
- If the process dies while engaged, the next launch lifts the block before doing anything else.
- The window reports **engaged**, **unavailable** or **failed**.

Use it when a leak matters more than a bypassed app, for example while travelling. Do not use it if you rely on split tunnelling.

## Auto profile

Off by default. A rule starts a quick-start profile when a game starts and stops it when the game exits:

```text
cs2.exe=Gaming
escapefromtarkov.exe=Tarkov
```

- The left side is a process name; the right side is the name of a quick-start profile from the main window.
- Rules are one per line.
- The profile starts when the process appears and stops when it exits — even if the start was still in progress.
- Profiles are matched by name. Renaming a profile breaks the rule; renaming a server can break the profile itself.

Create profiles in the main window first. See [Profiles and Subscriptions](Profiles-and-Subscriptions).

## A sensible gaming setup

1. Use **TUN** mode. Most game launchers and anti-cheat services ignore proxy settings.
2. Add the game's region to a route mode if you need to reach a specific matchmaking region, or use a TUN bypass list for everything else.
3. Set **TUN MTU** to 1400 if you are on mobile, CGNAT or PPPoE.
4. Run the path test at different times of day. Pick a server with low jitter, not just low average.
5. Turn on **Watchdog** only if your link is unreliable.
6. Turn on **Kill switch** only if you accept that bypassed apps stop working.
7. Use **Auto profile** if you switch between a work setup and a gaming setup.

## Anti-cheat and TUN

Some anti-cheat systems dislike virtual adapters or third-party network drivers. Test in a non-competitive mode first, and check the game's terms. Netrix does not hide the fact that a tunnel is in use, and it does not bypass anti-cheat.

## Related pages

- [Modes](Modes)
- [Skipping Apps and IPs](Skipping-Apps-and-IPs)
- [DNS](DNS)
- [Troubleshooting](Troubleshooting)
