# Getting started

## First run

```sh
aether
```

Aether asks for the protocol, the scan mode and the IP version, registers a device with Cloudflare, finds a gateway and starts the proxy. The keys are saved in the current folder, `aether-masque.toml` for MASQUE and `aether.toml` for WireGuard, so the next run skips the registration. See [Identity files](Identity-files).

On Windows, double-click `run-aether.bat`.

## Flags and environment variables

Every question has a flag, and every flag has an environment variable. Setting either one stops the question from being asked. A flag wins over a variable.

```sh
aether --masque --balanced -4
AETHER_PROTOCOL=masque AETHER_SCAN=balanced AETHER_IP=v4 aether
```

`aether help` prints all of them. The variables are also listed in [Environment variables](Environment-variables).

## Checking the proxy

```sh
curl -x socks5h://127.0.0.1:1819 https://www.cloudflare.com/cdn-cgi/trace
```

The answer shows `warp=on` and the Cloudflare colo you came out of.

## Listen addresses

| Flag | Default | Serves |
| --- | --- | --- |
| `--bind` | `127.0.0.1:1819` | SOCKS5 |
| `--http-proxy` | off | HTTP CONNECT, e.g. `127.0.0.1:1820` |

Both serve the same tunnel. Neither has a password, so bind to `0.0.0.0` only to share the tunnel with your network.

## Reconnecting

When the tunnel drops or stops passing data, Aether waits two seconds and connects again: first to the gateway that was working, then to a new scan if that one no longer answers. `--reconnect-secs` changes the wait.

The last working gateway is saved next to the identity file, in `*-lastconn.toml`, and the next start offers to reuse it. `--quick-reconnect` reuses it without asking, `--no-quick-reconnect` always scans.

## Logs

`--log-level` takes `error`, `warn`, `info` (default), `debug` or `trace`. `--verbose` is `debug`, and `RUST_LOG` overrides both. `--stats` logs traffic and uptime every minute, or every `--stats-secs`.
