# Architecture

Netrix is a WinForms app that orchestrates native helpers. The app itself does not implement proxy protocols; it writes configs, starts the right helper, and keeps the UI and lifecycle in sync.

## Components

```text
Netrix.exe (WinForms, .NET 10)              native / external (bin\)
├─ Forms/        UI                         ├─ Redirector.bin + nfapi.dll + nfdriver.sys  process capture (Netfilter)
├─ Controllers/  runtime lifecycle  ──────► ├─ tun2socks.bin + wintun.dll                 TUN mode
├─ Servers/      per-protocol               ├─ pcap2socks / Npcap                         Share mode
├─ Models/       Server, Mode, Setting      ├─ aiodns.bin                                 DNS
├─ Interops/     P/Invoke wrappers          ├─ RouteHelper.bin                            route table
├─ Services/ Utils/                         └─ xray / v2ray-sn / ss / ssr / trojan cores  protocol back-ends
└─ Program.cs
```

| Area | Responsibility |
|---|---|
| `Netrix/Forms/` | Main window, settings, server/mode editors, ad blocker, gaming, help, logs, diagnostics. |
| `Netrix/Controllers/` | `MainController` plus `NFController`, `TUNController`, `PcapController`, `WebController`, `DNSController`, `Guard`, `UpdateChecker`. |
| `Netrix/Servers/` | One folder per protocol: model, `IServerUtil`, edit form, optional controller. |
| `Netrix/Models/` | `Server`, `Mode`, `Setting`, settings sub-objects, profiles, subscriptions. |
| `Netrix/Services/` | Ad blocking, diagnostics, DNS stats, gaming helpers, mode lookup, updates. |
| `Netrix/Interops/` | P/Invoke and native-library wrappers for Redirector, RouteHelper, tun2socks, aiodns. |
| `Redirector/` | C++ Netfilter-based process redirector → `nfapi.dll`, `Redirector.bin`. |
| `RouteHelper/` | C++ route table helper → `RouteHelper.bin`. |
| `Other/` | Third-party helpers built from source: aiodns, pcap2socks, v2ray-sn, tun2socks, wintun. |
| `Storage/` | Assets copied into a release: translations, modes, STUN list, driver, DNS config. |
| `Tests/` | MSTest project for share links and JSON round-trips. |

## Runtime flow

1. **`Program.Main`**
   - Handles arguments (`-forceUpdate`, `--diagnostics`).
   - Sets the working directory, appends `bin\` to `PATH`, creates `mode\Custom`, `data`, `i18n`, `logging`.
   - Recovers an interrupted update and lifts a stale kill switch.
   - Loads `data\settings.json`, then the modes and the UI language.
   - Enforces a single instance (a second launch focuses the first window).
2. **Start**
   - `MainController.StartAsync(server, mode)` resolves the server hostname with retries.
   - The server's `IServerUtil.GetController()` builds an `IServerController` that starts the protocol core and exposes a local SOCKS5 proxy.
   - The mode controller (`NFController`, `TUNController`, `PcapController`, `WebController`) starts against that SOCKS5 endpoint and the mode rules.
   - `DNSController` (aiodns) starts when DNS is needed; `Guard` watches the child processes.
   - Firewall rules and other slow setup run in the background, with their own timings.
3. **Stop**
   - `MainController.StopAsync` reverses the order. Each part stops independently with a 15-second limit, so one stuck helper cannot leave the UI in "Stopping".
   - Route cleanup, the system proxy and the firewall state are restored.

## Extension points

### Adding a protocol

Create `Netrix/Servers/<Name>/` with:

- `*Server` — the model, deriving from `Server`.
- `*Util : IServerUtil` — URI schemes, share-link generation, parsing, validation, controller factory.
- `*Form` — the edit dialog.
- Optional `*Controller : IServerController` — starts and stops the core.

`ServerHelper` discovers every public `IServerUtil` by reflection, and the JSON converter resolves server types through it. No registration list to update. Add a round-trip test to `Tests/ShareLinkTests.cs`.

### Adding a mode

- Add a `Mode` subclass under `Netrix/Models/Modes/`.
- Extend `ModeConverterWithTypeDiscriminator` if the type is new.
- Add an `IModeController` and return it from `ModeService.GetModeControllerByType`.
- Add a sample mode file under `Storage/mode/` if it is useful out of the box.

### Adding a native call

- Declare the API in `Netrix/NativeMethods.txt` for CsWin32, or hand-write the wrapper in `Netrix/Interops/`.
- Keep the native binary in `bin\` and document its provenance in `Storage/README.md`.

## Persistence

| Location | Format | Compatibility rule |
|---|---|---|
| `data\settings.json` | System.Text.Json, polymorphic servers | Must stay backward compatible; unknown old fields are migrated. |
| `data\settings.json.bak` | Same | Loaded if the main file fails. |
| `mode\**` | JSON or the legacy text format | JSON uses a `type` discriminator; text uses `# Name, N`. |
| `i18n\` | Translation files | Missing keys fall back to English. |
| `logging\` | Serilog + helper logs | Cleared at every start; capped at 10 MB × 3. |

JSON options: indented, nulls omitted, relaxed escaping. `ServerConverterWithTypeDiscriminator` resolves server types via `ServerHelper`; `ModeConverterWithTypeDiscriminator` maps `ProcessMode`/`TunMode`/`ShareMode`/`WebMode` to their classes.

## Threading and style

- Nullable reference types and implicit usings are on.
- VSTHRD analyzers are active; `async void` only for event handlers.
- `ConfigureAwait.Fody` weaves awaits — do not write `ConfigureAwait` by hand.
- Analyzer and style warnings are build errors.
- `MainController` serializes start/stop with an `AsyncSemaphore`; stop steps are individually timed out.
- Long-running setup (firewall enumeration, update checks, DNS) is moved off the UI thread and logged with durations.

## Native provenance

`Storage/README.md` records where each shipped binary comes from and its SHA-256:

- aiodns, Redirector/nfapi, RouteHelper, tun2socks, pcap2socks, v2ray-sn are built from source in this repository or vendored.
- `wintun.dll` and `GeoLite2-Country.mmdb` are downloaded at build time.
- `nfdriver.sys` is a signed prebuilt Netfilter SDK driver; `Redirector` (nfapi) is tied to it.

## Related pages

- [Building from Source](Building-from-Source)
- [Security and Updates](Security-and-Updates)
- [Files and Backup](Files-and-Backup)
