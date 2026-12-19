# Protocols

| Protocol | Flag | Carrier |
| --- | --- | --- |
| MASQUE | `--masque` (default) | HTTP/3 over QUIC, or HTTP/2 over TCP with `--h2` |
| WireGuard | `--wg` | WireGuard over UDP |
| gool | `--gool` | WireGuard inside MASQUE |
| gool classic | `--gool-classic` | WireGuard inside WireGuard |
| MASQUE-in-MASQUE | `--mim` | MASQUE inside MASQUE |

`--protocol masque|wg|gool|mim` does the same.

## MASQUE

The tunnel is a CONNECT-IP request to a Cloudflare gateway. It runs on HTTP/3 by default. `--h2` moves it to HTTP/2 over TCP, for networks that block QUIC, and `--h3` picks HTTP/3 without asking. The identity is `aether-masque.toml`.

## WireGuard

WARP's WireGuard endpoints over UDP. It is lighter than MASQUE and easier for a filter to spot. `--keepalive` sets the persistent keepalive, 5 seconds by default. The identity is `aether.toml`.

## gool

A WireGuard tunnel carried inside a MASQUE one. The network sees only the MASQUE hop. The WireGuard hop is dialled from inside the tunnel through a public NAT64, so it exits in the NAT64's country. See [Exit country](Exit-country).

The MASQUE hop is scanned for as in plain MASQUE, and `--peer` names it. The WireGuard hop is the endpoint its registration names, on port 2408, unless `--gool-peer` names another:

```sh
aether --gool --peer 162.159.196.1:443 --gool-peer 162.159.192.1:2408
```

The WireGuard identity is `<masque config>-gool.toml`. When it is missing, gool registers one from inside the tunnel. `--register gool` makes it in advance.

## gool classic

WireGuard inside WireGuard. Both hops are scanned for unless you name them, with the port:

```sh
aether --gool-classic
aether --wiw-outer 162.159.192.1:2408 --wiw-inner 188.114.96.1:2408
aether --wiw-peers 162.159.192.1:2408,188.114.96.1:2408
```

Name one hop and the scan finds the other. The two hops must be different addresses. Naming a hop selects gool classic, so `--gool-classic` is optional then. `--wiw-scan` scans for both even when endpoints are set in the environment. The inner identity is `<config>-secondary.toml`.

## MASQUE-in-MASQUE

A MASQUE tunnel inside another one. The inner hop is dialled from inside the outer one and gets a different exit address. WARP exits carry your country, so the country changes only when the outer hop leaves from elsewhere, with `--handshake-via`.

Both hops use the same carrier: HTTP/3 inside HTTP/3, or HTTP/2 inside HTTP/2 with `--h2`.

```sh
aether --mim
aether --mim --h2
aether --mim --mim-outer 162.159.192.1:443 --mim-inner 162.159.204.1:443
```

`--mim-peers` names both hops at once, and `--mim-scan` ignores endpoints left in the environment. The inner identity is `<masque config>-secondary.toml`.

The nested modes add latency. Use them for the exit they give.
