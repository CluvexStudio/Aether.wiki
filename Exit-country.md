# Exit country

WARP tags a session with the country of the address that opened it, so from Iran every plain mode exits in Iran. Two options change that.

## gool through a NAT64

gool dials its WireGuard hop through a public NAT64, and the exit is in that NAT64's country: the Netherlands, Britain, Finland or the United States. NAT64s that do not answer are left out. If none answers, gool dials directly and the exit is your own country.

```sh
aether --gool
aether --gool --nat64 GB
aether --gool --nat64 NL,FI
aether --gool --nat64 2a00:1098:2b::1:0:0/96
aether --gool --nat64 off
```

`--nat64` takes countries, `/96` prefixes, or both. `off` always dials directly. Other modes ignore it.

## --handshake-via

The HTTP/3 handshake goes through a helper abroad, then the connection moves to your own line. The traffic goes direct and the exit stays in the helper's country.

```sh
aether --h3 --handshake-via DE
aether --h3 --handshake-via socks5://127.0.0.1:1080
```

A two-letter region starts Psiphon there. A `socks5://` or `http://` URL uses that proxy. The helper has to reach the same Cloudflare colo as your line; from Iran, `DE` does. It needs HTTP/3 and IPv4, so it does not work with `--h2` or `-6`. It also moves the outer hop of `--gool` and `--mim`. With it, gool dials directly unless you name a NAT64.

## Checking the exit

`--exit-loc` refuses a tunnel whose exit country is not wanted. It is checked before the proxy starts and then every minute, or every `--exit-loc-secs`.

```sh
aether --gool --exit-loc '!IR'
aether --gool --exit-loc DE,NL
```

`!IR,AZ` blocks those countries, `DE,NL` allows only those. Without the flag nothing is looked up. With `--handshake-via` it defaults to the helper's region.
