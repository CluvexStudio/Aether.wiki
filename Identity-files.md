# Identity files

On first run Aether registers a device and saves its keys next to the config path, `aether.toml` by default. Keep these files: deleting one registers a new device.

| File | Holds |
| --- | --- |
| `aether.toml` | the WireGuard identity |
| `aether-masque.toml` | the MASQUE identity and its certificate |
| `aether-masque-gool.toml` | the WireGuard identity gool carries |
| `aether-secondary.toml`, `aether-masque-secondary.toml` | the inner hop of gool classic and of mim |
| `aether-team-<name>.toml` | a Zero Trust identity |
| `*-lastconn.toml` | the last working gateway |

`--config`, `--wg-config` and `--masque-config` change the paths. The files hold private keys and are written readable by the owner only.

## Registering in advance

```sh
aether --register all
```

`--register` takes `masque`, `wg`, `gool`, `gool-classic`, `mim` or `all`, registers and exits. An existing file is never replaced; point the config paths at new files for new keys. With `--tor-reverse` or `--psiphon-reverse`, the registration goes through that carrier.

## A refused identity

Cloudflare can stop accepting a saved device. The handshake still succeeds, but nothing passes. Aether checks the identity at startup, says so, and registers a new device in its place. `AETHER_REPROVISION=0` keeps the old one. Being offline or rate limited does not count as refused.

## The WARP API

Registration and enrolment are calls to the WARP API.

| Flag | Default | Sets |
| --- | --- | --- |
| `--api-host <name>` | `api.devices.cloudflare.com` | the HTTP host |
| `--api-sni <name>` | the host | the ClientHello server name |
| `--api-address <ip\|name[:port]>` | the server name, on 443 | where the connection goes |

With neither `--api-host` nor `--api-sni`, a call the first name does not serve is tried again by `api.cloudflareclient.com`. With none of the three, it is also tried through a Cloudflare edge. Cloudflare refuses a call whose server name and host differ.

```sh
aether --register all --api-address 162.159.137.105
```
