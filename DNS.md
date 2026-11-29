# DNS

DNS is where most "the tunnel is up but nothing loads" problems live. Netrix runs its own resolver (AioDNS) so it can control lookups instead of hoping the ISP resolver survives the tunnel.

## How DNS flows

| Mode | What happens |
|---|---|
| **TUN** | The tunnel adapter is given Netrix DNS as its resolver. Queries reach AioDNS on `127.0.0.1:53`, which forwards them upstream through the tunnel. |
| **Process** | With **Handle DNS (DNS hijacking)** on, captured programs' DNS is redirected to the configured DNS host. With **Handle DNS through proxy**, lookups go through the proxy rather than resolving locally. |
| **Web** | DNS is whatever Windows uses. The system proxy does not carry DNS. |
| **Share** | Forwarded devices use the resolver Netrix gives them; their own DNS configuration still matters. |

AioDNS keeps a response cache, and the app also caches server-hostname lookups for 60 seconds so a dynamic-DNS server can move without requiring a restart.

## AioDNS settings

Open **Settings > AioDNS**.

| Setting | Meaning |
|---|---|
| **China DNS** | Resolver for names in the bundled China rule list. Default `tcp://223.5.5.5:53`. |
| **Other DNS** | Resolver for everything else. Default `tcp://1.1.1.1:53`. |
| **Listen Port** | Local port of the DNS service, default `53`. Change it only if the port is taken. |
| **Strict** | When the tunnel cannot carry DNS, fail the lookup (`SERVFAIL`) instead of asking the physical adapter's resolver. |

### Address formats

```text
tcp://1.1.1.1:53              # plain DNS over TCP, through the tunnel
udp://1.1.1.1:53              # plain DNS over UDP
tls://1.1.1.1:853             # DNS over TLS (encrypted)
tls://dns.google:853
tls://dns.quad9.net:853
```

Port `853` is the standard for DNS-over-TLS. A plain `tcp://` or `udp://` server is sent unencrypted, even through the tunnel.

### Why two resolvers?

The split lets domestic names resolve close to home while everything else uses a global resolver. If you do not need the split, set both fields to the same encrypted resolver:

```text
China DNS:  tls://1.1.1.1:853
Other DNS:  tls://1.1.1.1:853
```

## Fallback and leak behaviour

Both configured upstreams normally travel through the tunnel. If the tunnel cannot carry traffic, every lookup would time out and the machine would lose DNS entirely.

- With **Strict off** (default), AioDNS falls back to the resolvers of the physical adapter and then its gateway. Lookups keep working. These fallback answers are **not** filtered by the ad blocker and belong to your ISP or local network — that is the privacy trade-off.
- With **Strict on**, the fallback list is empty: a broken tunnel means failed lookups. This avoids leaking queries to the ISP at the cost of losing DNS while the tunnel is unhealthy.

Fallback answers can also differ by region, so a split-horizon name may resolve differently during a tunnel outage.

## Ad blocking and DNS

When **Options > Ad Blocker > This PC through Netrix DNS** is on, AioDNS answers `NXDOMAIN` for blocked names. The merged block list is a map lookup, so even a list with hundreds of thousands of entries costs the same as one query. This is the default and recommended ad-blocking layer.

See [Ad Blocking](Ad-Blocking) for the three scopes and their limits.

## Choosing a resolver

| Goal | Suggestion |
|---|---|
| Encrypted DNS with a global anycast resolver | `tls://1.1.1.1:853` or `tls://dns.google:853` |
| Block malware at the resolver too | `tls://dns.quad9.net:853` |
| Avoid the China split entirely | Set both fields to the same resolver |
| Keep DNS inside a corporate network | Use the corporate resolver over `tcp://` or `tls://` |
| Maximum privacy, tunnel may break | Turn **Strict** on and accept failed lookups during an outage |

## Troubleshooting

| Symptom | Check |
|---|---|
| Names do not resolve, server connects | **Options > Diagnostics > DNS lookup** and **Server connection**. If DNS fails and the server passes, the resolver is the problem. |
| DNS works, HTTPS fails | The server path or TLS is the problem, not DNS. |
| Only one app cannot resolve | That app may use its own DNS-over-HTTPS resolver. The hagezi DoH list can refuse the well-known DoH endpoints. |
| Local names stopped resolving | The tunnel resolver does not know your LAN's DNS suffix. Use a local resolver or a bypass rule. |
| DNS lookups are slow after a crash | Restart Netrix so it restores the adapter DNS, then try **Options > Clean DNS Cache**. |

## Related pages

- [Ad Blocking](Ad-Blocking)
- [Diagnostics and Logs](Diagnostics-and-Logs)
- [Settings Reference](Settings-Reference)
- [Troubleshooting](Troubleshooting)
