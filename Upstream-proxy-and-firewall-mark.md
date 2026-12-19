# Upstream proxy and firewall mark

## Upstream proxy

`--upstream` sends everything Aether dials through a proxy already running on the machine.

```sh
aether --upstream socks5://127.0.0.1:1080
aether --upstream socks5://alice:s3cret@127.0.0.1:1080
aether --masque --h2 --upstream http://proxy.example:8080
```

| Proxy | Carries |
| --- | --- |
| SOCKS5 with UDP associate | every transport |
| HTTP CONNECT | MASQUE over HTTP/2 only, so add `--h2` |

A bare `host:port` is read as SOCKS5. Put an IPv6 address in brackets. Percent-encode `@` and `:` in a password. An `https://` upstream with a password is refused, because Aether speaks plain HTTP to it.

The scan, the registration, the Zero Trust sign-in and the ECH lookup go through the upstream too. `--route-direct` destinations do not.

## Firewall mark

On a Linux router whose own traffic goes into a tun (hev-socks5-tunnel, tun2socks), Aether's connections would loop back into it. `--mark` puts a firewall mark on every socket Aether opens to the internet, so a rule can let them past:

```sh
aether --mark 0xff
ip rule add fwmark 0xff lookup main priority 100
```

The mark needs root or `CAP_NET_ADMIN`, and works on Linux and Android only. Aether stops at startup if it cannot set it.

The system resolver looks names up outside the mark. Without `--upstream`, give `--api-address` as an IP address, and give `--ech-dns` an IP address or an `@address=`.
