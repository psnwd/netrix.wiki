# FAQ

### Is Netrix free?

Yes. It is free software under the GPLv3. There is no paid tier and no account. Apart from the traffic you route through it, the app uses the network for update checks, subscriptions, block lists, server delay tests, STUN, and the checks you start in Diagnostics.

### Does Netrix provide servers or subscriptions?

No. It is a client. You need your own endpoint or a subscription from a provider. The project does not operate servers.

### Which Windows versions are supported?

Windows 10 and Windows 11, x64. Builds older than Windows 10 1809 show an unsupported warning, and Windows on ARM is not supported.

### Does it run on macOS or Linux?

No. The app is WinForms plus Windows drivers, routes and WinTUN.

### Why does it need administrator rights?

Process mode installs a Netfilter driver and service. TUN mode creates a virtual adapter and changes the routing table. Web mode alone would not need elevation, but the app is built around the elevated case.

### Is it portable?

Yes. Extract the archive anywhere writable and run `Netrix.exe`. Settings, servers, modes, translations and logs stay in that folder. The only outside changes are the drivers, the optional startup entry and firewall rules.

### Can I run two copies?

No. A single-instance guard focuses the existing window instead of starting a second copy. Two copies would fight over routes and ports.

### Is it a VPN?

It is a proxy client. Process, TUN, Share and Web modes route traffic through a proxy server. Whether that behaves like a VPN depends on the server and the mode; Netrix itself does not create an encrypted tunnel beyond what the protocol provides.

### Does it hide my IP address?

Destinations see the proxy server's address, not yours. The server operator can still see your traffic metadata. Netrix is not an anonymity system and does not claim to be one.

### Does it work with games?

Yes, usually with TUN mode, because game launchers and anti-cheat services often ignore proxy settings. See [Gaming](Gaming). Some anti-cheat systems dislike virtual adapters; test in a non-competitive mode and check the game's terms.

### Why do ads still play on YouTube?

In-stream YouTube ads are served from the same hosts as the video. Blocking them at DNS or hosts level would block the video. Use Brave Shields or uBlock Origin for those; the built-in blocker covers everything else. See [Ad Blocking](Ad-Blocking).

### Why does TUN mode not skip programs?

Windows routes packets by address, not by the process that created them. Use Process mode for per-program rules. TUN can skip addresses and ranges.

### Why is IPv6 handled separately?

IPv6 is a different address family with its own routes. TUN mode proxies IPv6 by default when the server has a path. If it does not, Netrix rejects IPv6 connections so apps fall back to IPv4 instead of hanging. You can disable IPv6 in the tunnel with the `TUNTAP.ProxyIPv6` key in `data\settings.json`.

### The tunnel is up but a site does not load. What first?

Run **Options > Diagnostics**. It separates DNS, server, ad blocker and HTTPS failures. See [Diagnostics and Logs](Diagnostics-and-Logs).

### Why is there no internet after a crash?

A crash can leave the system proxy, tunnel routes or a kill switch behind. Start Netrix again and let it initialise; it restores them. If needed, use **Options > Remove Netrix Firewall Rules**. See [Troubleshooting](Troubleshooting).

### Where are my settings and logs?

Settings and servers: `data\settings.json`. Modes: `mode\`. Logs: `logging\`, cleared at every start. See [Files and Backup](Files-and-Backup).

### How do I update?

The app checks for updates when it opens (configurable). Updates are signed and verified; a failed apply rolls back. You can also download the archive and replace the program files, keeping `data\`.

### How do I uninstall it?

Stop the tunnel, use **Options > Uninstall NF Service** and **Options > Remove Netrix Firewall Rules**, turn off **Run at startup** if set, then delete the folder. See [Files and Backup](Files-and-Backup).

### Why does my antivirus flag a helper?

Netrix ships native helpers and a kernel driver. Heuristics sometimes flag tools that redirect traffic. Check the file hashes in `Storage/README.md`, download from the official Releases page, and submit a false-positive report to your vendor if you are confident.

### Can I use it behind a corporate proxy or captive portal?

Not directly. Netrix expects to reach the server itself. A captive portal that blocks the server port will prevent a connection even if the tunnel would otherwise work.

### Does it support UDP?

Yes: TUN and Process modes can relay UDP through the proxy, and FullCone NAT helps when the server supports it. If NAT shows `NoUDP`, the server is not relaying UDP. See [Status Bar](Status-Bar).

### Is Netrix the same as Netch?

It is a fork. Netrix 2.0 moved to .NET 10, rebuilt the helpers from source, renamed the project, and added Web mode, IPv6 in TUN, DNS caching, the ad blocker, gaming tools, signed updates, tests and new documentation. Netch is credited in the README and `NOTICE.txt`.

### How can I help?

Read [CONTRIBUTING.md](https://github.com/psnwd/netrix/blob/main/CONTRIBUTING.md), build the project, and open small pull requests. Bug reports with a diagnostics report and a redacted log are the most useful non-code contribution.

## Related pages

- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
- [Security and Updates](Security-and-Updates)
