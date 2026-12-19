# Gateways and scanning

Aether has no fixed gateway. It probes Cloudflare's ranges and uses a candidate only after real data has gone through it. Without a Zero Trust team, the gateways known to serve WARP are tried first, on every MASQUE port.

## Scan modes

| Mode | Flag | Behaviour |
| --- | --- | --- |
| turbo | `--turbo` | stops at the first candidate that answers |
| balanced | `--balanced` | default; collects a few and keeps the fastest |
| thorough | `--thorough` | sweeps whole ranges |
| verified | `--verified` | dials only gateways measured to answer CONNECT-IP; on gool and mim it keeps the two hops in separate ranges |
| ironclad | `--ironclad` | opens a full tunnel and makes an HTTP request per candidate |

`--scan <mode>` takes the name instead.

## IP version

`-4` (default), `-6` or `--dual`. `--ip v4|v6|both` is the same.

## Naming a gateway

```sh
aether --peer 162.159.196.1:443
aether --wg --peer 162.159.192.1:2408
```

`--peer` skips the scan. `--h2-peer` overrides it for HTTP/2 only.

## Validation

| Flag | Default | Sets |
| --- | --- | --- |
| `--validate-secs` | 10 | how long a new tunnel has to pass data |
| `--startup-secs` | 30 | the whole MASQUE startup |
| `--no-data-check` | | skips the data check, so a gateway that answers but drops data is used anyway |

A gateway that keeps failing is left out of the scans for a while. For WireGuard, `AETHER_WG_ENDPOINT_COOLDOWN_SECS` sets how long (default 300).
