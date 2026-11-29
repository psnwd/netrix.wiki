# Status Bar

The bottom of the main window is the quickest place to see whether the tunnel is healthy.

## Status text

The left side reports what Netrix is doing: *Waiting for command*, *Starting server*, *Starting TUN*, *Started*, *Stopping*, and the reason for a failure.

When the bar is crowded, the local proxy ports are hidden. Hover the status text to see them in a tooltip.

## Used, download and upload

| Value | Meaning |
|---|---|
| **Used** | Total traffic since Start. |
| **↓ / ↑** | Download and upload, shown separately when **Settings > Others > Show download and upload separately** is on. |
| **Hotspot** | Traffic of devices connected to the Wi-Fi hotspot, shown separately unless **Settings > WinTUN > Combine hotspot usage in the total** is on. |

How traffic is counted depends on the mode:

- **TUN** reads the tunnel adapter, so both directions are visible.
- **Process and Web** count capture events, including upload, so both speeds can be shown.
- **Share** counts what `pcap2socks` forwarded. This is the only reliable count for forwarded devices because their connections are loopback from the PC's point of view.
- **Hotspot** is counted from the virtual access point adapter, because Windows' sharing service forwards that traffic outside the normal path.

A value of exactly 1 KiB or less used to show as `0 B`; units are now chosen from the real value.

## HTTP

`HTTP: 123ms` is the delay of a real web request through the proxy. It is a better "is the path alive" signal than a TCP ping because it includes DNS, the proxy handshake and TLS. A timeout or a blank value points at a path problem, not a local one.

## NAT

`NAT: 1`, `2` or `3` is the NAT type observed through the proxy using the configured STUN server:

| Result | Meaning | Games and calls |
|---|---|---|
| **1** | Open / full cone. | Best. Incoming peer traffic works. |
| **2** | Restricted cone. | Usually fine. |
| **3** | Symmetric. | Hard for peer-to-peer; may need a relay. |
| **NoUDP** | The server does not relay UDP, or the STUN server is blocked. | UDP-based games and voice will struggle. |
| **UnsupportedServer** | The STUN server cannot perform this test. | Pick another STUN server in Settings. |
| **Test failed** | The test did not complete. | Check the tunnel, then retry. |

Click the NAT label to test again. The test uses the STUN server from **Settings > General**. The default `stun.1und1.de` works; `stun.miwifi.com` and `stun.fitauto.ru` are the other known-good choices.

> A `NoUDP` result is about the server, not about Netrix. If every STUN server fails, the proxy endpoint is probably filtering UDP.

## Server delay

The number in the server list is the delay in milliseconds. It is measured with TCP or ICMP depending on **Settings > General > Ping Protocol**. Lower is not always better: jitter and loss matter more for real-time traffic. See [Gaming](Gaming).

## Tray icon

Closing the window keeps Netrix in the tray unless **Settings > Others > Exit when closed** is on. The tray menu has **Show** and **Exit**. The delay test pauses while the window is minimised or in the tray, so an idle Netrix is quiet.

## Related pages

- [Gaming](Gaming)
- [DNS](DNS)
- [Settings Reference](Settings-Reference)
