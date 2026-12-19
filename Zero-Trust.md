# Zero Trust

`--team <name>` enrols Aether as a device of your organization's Cloudflare Zero Trust account instead of registering a consumer device. It works on MASQUE and WireGuard, and both share one team identity, so changing the transport takes no second seat.

| Sign-in | Flags | For |
| --- | --- | --- |
| Email code | `--access-email <addr>` | a person at a keyboard |
| Service token | `--access-id`, `--access-secret` | servers and CI |
| Existing token | `--access-token <jwt>` | a token from `https://<team>.cloudflareaccess.com/warp` |

```sh
aether --team acme --access-email me@example.com
```

Cloudflare emails a one-time code, which Aether reads from the terminal or from standard input. There are three tries. The token is kept for the life of the process, so reconnects do not ask again.

With `--team`, the MASQUE gateway's certificate is checked against Aether's pins, as with `--tls-verify`.

`--gateway` sends HTTP and HTTPS through the organization's Gateway proxy, so its filtering and logging apply. It is off by default. If the proxy stops answering, traffic leaves the tunnel without it.

The identity is saved as `aether-team-<name>.toml`.
