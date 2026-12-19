# Network options

## Obfuscation

`--noize <profile>` shapes the first packets of a handshake.

| Profile | Notes |
| --- | --- |
| `off` | nothing added |
| `light` | low overhead |
| `firewall` | default for MASQUE |
| `balanced` | default for WireGuard and gool |
| `gfw` | try it when the default does not connect |
| `aggressive` | the heaviest |

`--no-profile-retry` stops a WireGuard scan from trying the other profiles.

## Openers

`--opener` sets what goes out before every HTTP/3 handshake.

| Value | Sends |
| --- | --- |
| `auto` | default; both of the below, and a scan also tries some gateways without the STUN request and keeps what answers |
| `stun` | a STUN request |
| `quic-v2` | a QUIC v2 packet, which the gateway answers with a version negotiation |
| `off` | nothing |

`--no-quic-v2` leaves the QUIC v2 packet out of `auto`. Openers do not apply to `--h2`.

## Server name

`--masque-sni` sets the server name in the ClientHello of the MASQUE handshakes, on HTTP/3 and HTTP/2:

- one name: always that name
- a comma-separated list: names to pick from
- `auto` (default): `www.cloudflare.com` first, then a few other Cloudflare names

With more than one name, a scan tries about one gateway in four with another name or opener. When only those answer, the run switches to it and saves it for the next start. The CONNECT authority stays `cloudflareaccess.com`. An IP address is not accepted.

## ClientHello fragmentation

`--fragment` sends the TLS ClientHello in small pieces on the HTTP/2 carrier and on the WARP API calls. It is off by default.

| Flag | Default |
| --- | --- |
| `--fragment-size <n\|a-b>` | 8-16 bytes |
| `--fragment-delay <n\|a-b>` | 2-10 ms |

## DNS

`--dns` sets the resolvers used inside the tunnel, `1.1.1.1,1.0.0.1` by default.

## Resources

Aether sizes its buffers and scan concurrency from the machine. `--perf low|medium|high` forces a profile: `low` for routers and small boards, `medium` for a desktop, `high` for servers.
