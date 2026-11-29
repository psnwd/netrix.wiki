# Ad Blocking

Netrix includes an optional ad, tracker and malware domain blocker. It is **off by default** and lives under **Options > Ad Blocker...**.

The blocker merges public lists and any list you add, caches the result, and applies it where you choose: inside Netrix DNS, inside the proxy, and optionally in the Windows hosts file.

## Enabling it

1. Open **Options > Ad Blocker...**.
2. Tick **Enable**.
3. Tick the sources you want. **StevenBlack Unified** and **AdAway** are on by default.
4. Choose where the list should apply — the default is **This PC through Netrix DNS**.
5. Press **Save**, then start or restart the tunnel.

The first update downloads the lists. Progress and per-source results are shown in the dialog.

## Block list sources

The dialog ships with these sources:

| Source | Default | Notes |
|---|---|---|
| StevenBlack Unified | on | Broad ads and trackers, hosts format. |
| AdAway | on | Mobile-oriented hosts list. |
| hagezi Light | off | Smaller hagezi list. |
| hagezi Pro | off | Larger hagezi list. |
| hagezi DoH | off | Refuses well-known DNS-over-HTTPS endpoints so a device cannot bypass the blocker with its own resolver. |
| 1Hosts Lite | off | Compact hosts list. |
| Badd-Boyz Hosts | off | Malware and scam domains. |
| KADhosts | off | Ad and tracker domains. |
| hostsVN | off | Vietnamese ads and trackers. |

You can add your own URL. The parser accepts hosts files (`0.0.0.0 domain`), plain one-domain-per-line lists, and AdGuard-style rules.

Merging StevenBlack and AdAway produces roughly 82,000 domains. That is fine for DNS blocking and too large for the hosts file, which is why the scopes have different limits.

## Where the list applies

| Layer | Covers | Limit |
|---|---|---|
| **This PC through Netrix DNS** (default) | Every app whose DNS lookups go through the tunnel. A blocked name is answered with `NXDOMAIN`. The list is a map lookup and a query walks its own labels, so 200,000 domains cost the same as one. | None. |
| **Traffic through this proxy** | Apps that use the local proxy, plus DoH/QUIC clients caught by TLS and HTTP sniffing. Entries are written into the v2ray config and matched at start. | Skipped above 25,000 domains while DNS blocking is on, because the config would be huge and DNS already covers the same names. |
| **This PC (Windows hosts file)** | Even apps that skip the tunnel. | Capped at 5,000 domains. A larger list is not written, and a block left by an earlier run is removed. |

The hosts file is intentionally conservative. Windows consults it for every lookup, and a very large file makes the whole machine feel like it has no network: a DNS cache flush can take tens of seconds and each fresh lookup hundreds of milliseconds.

### Which scope should I use?

- **Default (DNS):** best coverage for the least cost. Use it.
- **Add the proxy scope** if some apps use DNS-over-HTTPS or QUIC and never ask Netrix DNS. The hagezi DoH list helps here too.
- **Hosts file** only when you need blocking for apps that bypass the tunnel entirely, and only with a small custom list. Do not point it at an 80,000-domain public list.

## Never block

**Never block** is an allow list. A domain typed there wins over every source, for example a store checkout, a login redirect or a telemetry endpoint a game needs. Save re-merges the cached lists, so the exception applies immediately.

Matching is suffix-aware: allowing `example.com` also allows `pagead2.example.com`. That is deliberate, because blocking matches suffixes too.

## Updates

- **Update list now** downloads, applies and reloads the running DNS service. No tunnel restart is needed.
- Sources are fetched with `ETag` / `If-Modified-Since`. An unchanged list answers `304` and is not downloaded again.
- A failed download falls back to the cached copy instead of silently shrinking the list.
- **Auto update** refreshes every N hours, or daily at a time you choose (default 03:00).
- **Update when Netrix opens** checks at launch. The first refresh waits for the tunnel to settle.
- Failed sources retry with backoff (5 minutes up to 2 hours) and reset after a success.
- Each source row shows its rule count, last success and last error.

## Statistics

**Ad Blocker > Statistics...** shows counters the DNS service keeps in memory:

- lookups answered and refused,
- the names refused most often,
- the latest queries,
- a reset button.

The counters reset when the DNS service stops.

## Data files

| Path | Contents |
|---|---|
| `data\adblock\domains.txt` | The merged list that is applied. |
| `data\adblock\hosts.backup` | A backup of the Windows hosts file before Netrix wrote its block. |
| `data\adblock\cache\` | Per-source cached downloads and the cache index. |

The hosts file block is wrapped in markers:

```text
# >>> Netrix Ad Blocker >>>
0.0.0.0 ads.example.com
# <<< Netrix Ad Blocker <<<
```

Removing the block leaves the rest of your hosts file alone.

## What it cannot do

**YouTube in-stream ads are out of reach.** They are served from the same hosts as the video (`googlevideo.com`). Blocking those hosts would block the video too. Use Brave Shields (Aggressive) or uBlock Origin on Firefox for in-stream ads; Netrix covers the rest of the system.

Other limits:

- A hosts file has no wildcards. An entry blocks that exact name only.
- An app with its own encrypted resolver (DoH/DoT to a provider not on the DoH list) can avoid DNS blocking. The proxy scope and the hagezi DoH list are the countermeasures.
- The blocker filters names, not URLs. Ads served from the same host as content cannot be separated at this layer.

## Troubleshooting

| Symptom | Check |
|---|---|
| A site or checkout broke | Add the domain to **Never block**, save, retry. |
| Nothing is blocked | Is **Enable** ticked? Is the DNS scope selected? Did the update succeed? Check the status line. |
| The machine feels slow after enabling the hosts scope | The list is too large. Turn the hosts scope off; DNS blocking covers the same names. |
| A device bypasses the blocker | Enable the hagezi DoH source and the proxy scope, or give the device Netrix DNS explicitly. |
| List is empty after an update | A failed download keeps the cache. Check the per-source error and the log. |

## Related pages

- [DNS](DNS)
- [Settings Reference](Settings-Reference)
- [Files and Backup](Files-and-Backup)
- [Troubleshooting](Troubleshooting)
