# Routing rules

`--route-block` refuses a destination. `--route-direct` sends it out of your own connection instead of the tunnel. Block is checked first, then direct; everything else goes through the tunnel.

```sh
aether --route-block ads.example.com,port:25 --route-direct private,bank.ir
```

| Entry | Matches |
| --- | --- |
| `example.com` | the name and every subdomain |
| `full:example.com` | that name only |
| `keyword:doubleclick` | any name containing it |
| `regexp:^ad[0-9]+` | a regular expression |
| `10.0.0.0/8` | a network or a single address |
| `port:25`, `port:3000-3010` | a port or a range |
| `private` | LAN, loopback and CGNAT space |

Long lists go in a file:

```ini
[block]
ads.example.com
port:25

[direct]
private
bank.ir
```

```sh
aether --routes /etc/aether/routes.conf
```

Rules apply to TCP and UDP on every proxy Aether serves, Tor's and Psiphon's included, except the one `--tor-reverse` dials the tunnel through.

## Behind a tun

A tun front end hands the proxy addresses, not names. Aether reads the name from the TLS server name or the HTTP `Host` header in the first bytes of the connection and matches name rules against it. The connection still goes to the address the client asked for.

| Variable | Default | Sets |
| --- | --- | --- |
| `AETHER_ROUTE_SNIFF` | on | `0` turns it off |
| `AETHER_ROUTE_SNIFF_MS` | 400 | how long to wait for those bytes |
