# Tor and Psiphon

## Tor

Release builds include Tor (arti). A build from source needs `cargo build --release --features tor`.

| Mode | Flag | Path | Exit |
| --- | --- | --- | --- |
| Tor inside the tunnel | `--tor` | you, WARP, Tor, internet | Tor |
| The tunnel through Tor | `--tor-reverse` | you, Tor, WARP, internet | WARP |
| Tor alone | `--tor-only` | you, Tor, internet | Tor |

With `--tor`, the proxy on `127.0.0.1:1819` keeps the WARP exit and a second one on `127.0.0.1:1820` (`--tor-bind`) comes out of Tor. Every transport can carry it.

```sh
aether --masque --tor
curl -x socks5h://127.0.0.1:1820 https://check.torproject.org/api/ip
```

Tor carries TCP only and WARP's WireGuard endpoints answer on UDP only, so `--tor-reverse` runs MASQUE over HTTP/2 (for gool, its MASQUE hop) and refuses `--wg` and `--gool-classic`.

Host names are passed to Tor, so `.onion` addresses work and nothing goes to the local resolver. UDP is not carried. `--tor-http` also serves Tor as an HTTP CONNECT proxy.

### Bridges

`--tor-reverse` and `--tor-only` have to reach Tor directly. When plain Tor gets nowhere, Aether fetches bridges from bridgedb for the country it appears to be in and tries obfs4, then webtunnel, then snowflake. A bridge counts only once a stream has opened through it, and the one that works is remembered. Running relays from onionoo are used as plain bridges too (`--tor-relays`).

The pluggable transports ship in the `pt/` folder of the release archive. Aether also looks on `PATH`, in the system folders and in Tor Browser's.

```sh
aether --tor-only \
  --tor-bridge "obfs4 192.0.2.55:38114 FINGERPRINT cert=... iat-mode=0" \
  --tor-pt /usr/bin/lyrebird
```

| Flag | Default | Sets |
| --- | --- | --- |
| `--tor-bridge <line>` | fetched | a bridge line; repeat for more |
| `--tor-bridge-file <path>` | | bridge lines from a file, as in torrc |
| `--tor-bridges` | | go to bridges at once |
| `--no-tor-bridges` | | never use bridges |
| `--tor-pt [name=]<path>` | found | a transport binary; obfs4 when no name is given |
| `--tor-pt-dir <path>` | `pt/` | another folder to search |
| `--tor-relays <what>` | `auto` | onionoo relays as bridges: `auto`, `only`, `off` or a count |
| `--tor-relay-ports <set>` | `web` | relay ports: `web` (80 and 443) or `any` |
| `--tor-dir <path>` | `<config>-tor` | directory cache and state |

`AETHER_TOR_COUNTRY`, `AETHER_TOR_DIRECT_SECS`, `AETHER_TOR_STALL_SECS`, `AETHER_TOR_BRIDGE_SECS`, `AETHER_TOR_CHECK` and `AETHER_TOR_LOG` tune the rest; see [Environment variables](Environment-variables).

## Psiphon

Psiphon runs as `psiphon-tunnel-core`, which ships in the `pt/` folder of the release archive.

| Mode | Flag | Path |
| --- | --- | --- |
| Psiphon inside the tunnel | `--psiphon` | you, WARP, Psiphon, internet, served on `127.0.0.1:1821` |
| The tunnel through Psiphon | `--psiphon-reverse` | you, Psiphon, WARP, internet |
| Psiphon alone | `--psiphon-only` | you, Psiphon, internet |

Like `--tor-reverse`, `--psiphon-reverse` runs MASQUE over HTTP/2 and refuses `--wg` and `--gool-classic`. Only one of the two can carry the tunnel.

| Flag | Default | Sets |
| --- | --- | --- |
| `--psiphon-region <cc>` | any | the exit country, e.g. `DE` |
| `--psiphon-mode <shape>` | `auto` | `cdn` for fronted meek only, `direct` for no fronting |
| `--psiphon-bind <addr>` | `127.0.0.1:1821` | the Psiphon proxy |
| `--psiphon-http <addr>` | off | also an HTTP CONNECT proxy |
| `--psiphon-cdn-ips <list>` | built in | fronting edges to try |
| `--psiphon-cdn-sni <list>` | | server names for those edges |
| `--psiphon-cdn-sets <list>` | all | which built-in edge lists to try |
| `--psiphon-config <path>` | | a JSON config laid over the built-in one |
| `--psiphon-server-entries <path>` | | server entries to start with |
| `--psiphon-dir <path>` | `<config>-psiphon` | data folder |
| `--psiphon-bin <path>` | beside aether, `pt/`, then `PATH` | the binary |
| `--native-lib-dir <dir>` | | Android `nativeLibraryDir` for `libpsiphon.so` and `liblyrebird.so` |
