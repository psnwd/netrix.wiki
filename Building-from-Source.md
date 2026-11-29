# Building from Source

Netrix builds on Windows only. The app is .NET 10; the helpers are C++, Go and Rust, and one of them is a cgo shared library.

## Toolchain

| Component | Needed for |
|---|---|
| **.NET 10 SDK** | `Netrix`, tests |
| **Visual Studio 2022** with the C++ toolchain (or MSBuild + v143/v145 tools) | `Redirector`, `RouteHelper` |
| **Go** (1.25 for aiodns and tun2socks; 1.18.10 for v2ray-sn via `GO125` / `GO118`) | `Other/aiodns`, `Other/tun2socks`, `Other/v2ray-sn` |
| **Rust** | helpers built from source in `Other/` |
| **MinGW gcc** (WinLibs or MSYS2) on `PATH` | `aiodns` is a cgo shared library; its build and tests need a C compiler |
| **PowerShell 7** (`pwsh`) recommended | build scripts, especially with `-PlatformToolset v145` |

The build also downloads `GeoLite2-Country.mmdb` from the `Loyalsoldier/geoip` release branch. That file is rolling, not hash-pinned, so a build needs network access once.

## Build

```powershell
.\build.ps1                          # dev build into .\.build\dev, keeps .build\dev\data
.\build.ps1 -Release                 # release layout into .\.build\release
.\build.ps1 -Configuration Debug     # debug
.\build.ps1 -PlatformToolset v145    # only Visual Studio 2026 installed (vcxproj files say v143)
```

`build.ps1` runs:

1. `Other/build.ps1` (Go, C++, Rust helpers) unless `Other\release` already exists.
2. `dotnet publish Netrix` as `win-x64`, self-contained, single file.
3. `msbuild Redirector` and `msbuild RouteHelper`.
4. Assembly of the output folder, including `Storage\` assets.

### Output folders

| Command | Output |
|---|---|
| `.\build.ps1` | `.build\dev\` |
| `.\build.ps1 -Release` | `.build\release\` — what CI packages |
| `-OutputPath <dir>` | A custom folder |

The script preserves an existing `data\` folder in the output, so a rebuild does not wipe your settings.

### Incremental builds

A component is skipped when its output folder already exists:

- `Netrix\bin\<Configuration>`
- `Redirector\bin\<Configuration>`
- `RouteHelper\bin\<Configuration>`
- `Other\release`

If you changed sources in one of those and the build seems to ignore it, run:

```powershell
.\clean.ps1
```

### App only

```powershell
dotnet build Netrix\Netrix.csproj -c Debug -p:Platform=x64
```

This skips the native helpers, so Process/TUN/Share modes will not run, but it is enough for UI work and compiler checks.

## Tests

```powershell
dotnet test Tests\Tests.csproj -p:Platform=x64
```

The MSTest project covers share-link round-trips and mode/setting JSON round-trips. Tests must be deterministic: no network, no sleeps that depend on timing, no administrator rights.

The DNS service has its own Go tests next to its source. They need `CGO_ENABLED=1` and MinGW `gcc` on `PATH`, the same toolchain the build uses:

```powershell
cd Other\aiodns
$env:CGO_ENABLED='1'
go test ./...
```

CI runs these in the *aiodns* job. The native helpers (Redirector, RouteHelper) are not covered by `dotnet test`; exercise them manually and say how in the pull request.

## Continuous integration

`.github/workflows/build.yml` builds, runs the .NET tests, runs the aiodns tests, and caches each source directory keyed by `hashFiles`. `release.yml` reuses the build workflow, takes release notes from `CHANGELOG.md`, signs the archive, and verifies its own signature before publishing.

CodeQL runs on push, pull request and weekly. Dependency review fails a pull request that adds a package of moderate or worse severity.

## Signing a release

`sign.ps1` implements the signature the in-app updater checks (ECDSA P-256, SHA-256, IEEE P1363, base64):

```powershell
# one-time: create a key pair; keep the private key secret
.\sign.ps1 -GenerateKey

# sign an archive; the private key comes from the environment
$env:UPDATE_SIGNING_KEY = '<base64 PKCS#8>'
.\sign.ps1 -File Netrix.7z

# verify against the public key compiled into the app (no private key needed)
.\sign.ps1 -File Netrix.7z -Verify
```

The private key belongs in the `UPDATE_SIGNING_KEY` GitHub secret. Do not commit `update-signing.key`.

## Build troubleshooting

| Problem | Fix |
|---|---|
| `msbuild` not found | Run from a Developer PowerShell, or add MSBuild to `PATH`. |
| `PlatformToolset v143 not found` on VS 2026 | Pass `-PlatformToolset v145`. |
| aiodns build fails with a C compiler error | Install WinLibs or MSYS2 MinGW and put `gcc` on `PATH`. |
| Go helper fails on a missing `GO125` / `GO118` | Set the environment variables to the matching Go installations, or build with a newer Go where supported. |
| GeoLite2 download fails | The build needs `raw.githubusercontent.com`. Retry, or place a `Country.mmdb` manually as the build expects. |
| Analyzer warnings break the build | `CodeAnalysisTreatWarningsAsErrors` and `EnforceCodeStyleInBuild` are on. Fix the warning; do not suppress it casually. |
| `ConfigureAwait` warning | Do not write `ConfigureAwait` by hand — `ConfigureAwait.Fody` weaves it. |

## Project conventions

- Nullable reference types and implicit usings are on. Analyzer and style warnings are errors.
- VSTHRD analyzers are active. `async void` is only for event handlers.
- Every user-visible string goes through `i18N.Translate`; missing keys fall back to English.
- Add a protocol by creating `Netrix/Servers/<Name>/` with a server model, an `IServerUtil` and a form. Reflection finds it; no registration is needed. Add a round-trip test.
- Keep native dependencies in `Other/` and document patches next to their source.
- Update `CHANGELOG.md` under `Unreleased` for user-visible changes.

See [CONTRIBUTING.md](https://github.com/psnwd/netrix/blob/main/CONTRIBUTING.md) and [Architecture](Architecture).

## Related pages

- [Architecture](Architecture)
- [Security and Updates](Security-and-Updates)
- [Files and Backup](Files-and-Backup)
