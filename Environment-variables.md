# Environment variables

Every flag has an environment variable, for scripts, services and containers. A flag wins when both are set.

| Variable | Sets |
| --- | --- |
| `AETHER_SOCKS` | `--bind` |
| `AETHER_HTTP_PROXY` | `--http-proxy` |
| `AETHER_UPSTREAM` | `--upstream` |
| `AETHER_MARK` | `--mark` |
| `AETHER_STATS` | `--stats` |
| `AETHER_STATS_SECS` | `--stats-secs` |
| `AETHER_EXIT_LOC` | `--exit-loc` |
| `AETHER_EXIT_LOC_SECS` | `--exit-loc-secs` |
| `AETHER_TOR` | chain for `--tor`, reverse, or only |
| `AETHER_TOR_BRIDGES` | `--tor-bridge`, several separated by ; auto for `--tor-bridges`, off for `--no-tor-bridges` |
| `AETHER_TOR_PT` | `--tor-pt`, several separated by ; |
| `AETHER_TOR_PT_DIR` | `--tor-pt-dir`, several separated by ; |
| `AETHER_TOR_BIND` | `--tor-bind` |
| `AETHER_TOR_HTTP` | `--tor-http` |
| `AETHER_TOR_BRIDGE_FILE` | `--tor-bridge-file` |
| `AETHER_TOR_RELAYS` | `--tor-relays` |
| `AETHER_TOR_RELAY_PORTS` | `--tor-relay-ports` |
| `AETHER_PSIPHON` | `--psiphon` (chain), `--psiphon-reverse`, `--psiphon-only` |
| `AETHER_PSIPHON_CONFIG` | `--psiphon-config` |
| `AETHER_PSIPHON_MODE` | `--psiphon-mode` |
| `AETHER_PSIPHON_CDN_IPS` | `--psiphon-cdn-ips` |
| `AETHER_PSIPHON_CDN_SNI` | `--psiphon-cdn-sni` |
| `AETHER_PSIPHON_CDN_SETS` | `--psiphon-cdn-sets` |
| `AETHER_PSIPHON_BIND` | `--psiphon-bind` |
| `AETHER_PSIPHON_HTTP` | `--psiphon-http` |
| `AETHER_PSIPHON_REGION` | `--psiphon-region` |
| `AETHER_PSIPHON_DIR` | `--psiphon-dir` |
| `AETHER_PSIPHON_BIN` | `--psiphon-bin` |
| `AETHER_NATIVE_LIB_DIR` | `--native-lib-dir` |
| `AETHER_PSIPHON_SERVER_ENTRIES` | `--psiphon-server-entries` |
| `AETHER_PSIPHON_READY_SECS` | how long to wait for psiphon to tunnel (180) |
| `AETHER_TOR_DIR` | `--tor-dir` |
| `AETHER_TOR_DIRECT_SECS` | how long to try tor plainly before bridges (75) |
| `AETHER_TOR_STALL_SECS` | give up on a bridge after this long with no headway, however far it got (75) |
| `AETHER_TOR_BRIDGE_SECS` | the longest any one bridge may take (360) |
| `AETHER_TOR_COUNTRY` | ask bridgedb for this country, e.g. ir |
| `AETHER_TOR_CHECK` | host:port tor must reach before it counts as working (check.torproject.org:443) |
| `AETHER_TOR_LOG` | how loud tor is: info, debug or trace |
| `AETHER_QUICK_RECONNECT` | 1 or 0, for `--quick-reconnect` |
| `AETHER_IP` | `--ip`: v4, v6 or both |
| `AETHER_PEER` | `--peer` |
| `AETHER_WG_PEER` | `--wg-peer` |
| `AETHER_PROTOCOL` | `--protocol`: masque, wg, gool or mim |
| `AETHER_GOOL_INNER` | `--gool-peer` |
| `AETHER_NAT64` | `--nat64` |
| `AETHER_GOOL_MODE` | classic for `--gool-classic` |
| `AETHER_WIW_OUTER_PEER` | `--wiw-outer` |
| `AETHER_WIW_INNER_PEER` | `--wiw-inner` |
| `AETHER_WIW_PEERS` | `--wiw-peers`, or auto for `--wiw-scan` |
| `AETHER_MIM_OUTER_PEER` | `--mim-outer` |
| `AETHER_MIM_INNER_PEER` | `--mim-inner` |
| `AETHER_MIM_PEERS` | `--mim-peers`, or auto for `--mim-scan` |
| `AETHER_SCAN` | `--scan` |
| `AETHER_NOIZE` | `--noize` |
| `AETHER_MASQUE_HTTP2` | `--h2` (1), or `--h3` (0) |
| `AETHER_HANDSHAKE_VIA` | `--handshake-via` |
| `AETHER_OPENER` | `--opener` |
| `AETHER_QUIC_V2` | 0 for `--no-quic-v2` |
| `AETHER_MASQUE_H2_PEER` | `--h2-peer` |
| `AETHER_MASQUE_NO_DATA_CHECK` | `--no-data-check`, MASQUE side |
| `AETHER_WG_NO_DATA_CHECK` | `--no-data-check`, WireGuard side |
| `AETHER_MASQUE_VALIDATE_SECS` | `--validate-secs`, MASQUE side |
| `AETHER_WG_VALIDATE_SECS` | `--validate-secs`, WireGuard side |
| `AETHER_MASQUE_STARTUP_SECS` | `--startup-secs` |
| `AETHER_MASQUE_RECONNECT_SECS` | `--reconnect-secs`, MASQUE side |
| `AETHER_WG_RECONNECT_SECS` | `--reconnect-secs`, WireGuard side |
| `AETHER_DNS` | `--dns` |
| `AETHER_MASQUE_H2_FRAGMENT` | `--fragment` (default off) |
| `AETHER_MASQUE_H2_FRAGMENT_SIZE` | `--fragment-size` |
| `AETHER_MASQUE_H2_FRAGMENT_DELAY` | `--fragment-delay` |
| `AETHER_MASQUE_SNI` | `--masque-sni` |
| `AETHER_TLS_VERIFY` | `--tls-verify` (on by default with `--team`) |
| `AETHER_INSECURE` | 1 for `--insecure` |
| `AETHER_ECH` | `--ech` |
| `AETHER_ECH_DNS` | `--ech-dns` |
| `AETHER_ECH_DOMAIN` | `--ech-domain` |
| `AETHER_TLS_CIPHERS` | `--tls-ciphers` |
| `AETHER_TLS13_CIPHERS` | `--tls13-ciphers` |
| `AETHER_TLS_GROUPS` | `--tls-groups` |
| `AETHER_TLS_KEY_SHARES` | `--tls-key-shares` |
| `AETHER_DISABLE_GREASE` | `--disable-grease` |
| `AETHER_ENABLE_GREASE_SIGALGS` | `--enable-grease-sigalgs` |
| `AETHER_TLS_SIGALGS` | `--tls-sigalgs` |
| `AETHER_TLS_CERT_COMPRESSION` | `--tls-cert-compression` |
| `AETHER_TLS_ALPS` | `--tls-alps` |
| `AETHER_TLS_TRUST_ANCHORS` | `--tls-trust-anchors` |
| `AETHER_TLS_SERVER_PADDING` | `--tls-server-padding` |
| `AETHER_ENABLE_ECH_GREASE` | `--enable-ech-grease` |
| `AETHER_DISABLE_OCSP_STAPLING` | `--disable-ocsp-stapling` |
| `AETHER_DISABLE_SCT` | `--disable-sct` |
| `AETHER_DISABLE_SESSION_TICKET` | `--disable-session-ticket` |
| `AETHER_DISABLE_EXTENSION_PERMUTATION` | `--disable-extension-permutation` |
| `AETHER_WG_KEEPALIVE` | `--keepalive` |
| `AETHER_WG_NO_PROFILE_RETRY` | `--no-profile-retry` |
| `AETHER_TEAM` | `--team` |
| `AETHER_ACCESS_CLIENT_ID` | `--access-id` |
| `AETHER_ACCESS_CLIENT_SECRET` | `--access-secret` |
| `AETHER_ACCESS_TOKEN` | `--access-token` |
| `AETHER_ACCESS_EMAIL` | `--access-email` |
| `AETHER_GATEWAY` | `--gateway` |
| `AETHER_ROUTE_BLOCK` | `--route-block` |
| `AETHER_ROUTE_DIRECT` | `--route-direct` |
| `AETHER_ROUTES_FILE` | `--routes` |
| `AETHER_CONFIG` | `--config` |
| `AETHER_WG_CONFIG` | `--wg-config` |
| `AETHER_MASQUE_CONFIG` | `--masque-config` |
| `AETHER_REGISTER` | `--register` |
| `AETHER_API_ADDRESS` | `--api-address` |
| `AETHER_API_SNI` | `--api-sni` |
| `AETHER_API_HOST` | `--api-host` |
| `AETHER_PERF_PROFILE` | `--perf` |
| `AETHER_LOG_LEVEL` | `--log-level` |

## Without a flag

| Variable | Sets |
| --- | --- |
| `AETHER_ROUTE_SNIFF` | 0 to stop reading the server name from the first bytes of a connection (on by default, which is what makes routing rules work behind a tun front end) |
| `AETHER_ROUTE_SNIFF_MS` | how long to wait for those bytes (default 400) |
| `AETHER_WG_ENDPOINT_COOLDOWN_SECS` | how long an endpoint is left out of rescans once its tunnel ended twice in a row, each time within five minutes of starting (default 300) |
| `AETHER_WG_STALE_SECS` | silence on a wireguard tunnel before it counts as dead (default 10) |
| `AETHER_MASQUE_H2_KEEPALIVE_SECS` | HTTP/2 keepalive interval (default 15) |
| `AETHER_MASQUE_H2_KEEPALIVE_TIMEOUT_SECS` | how long a keepalive may go unanswered (default 20) |
| `AETHER_IRONCLAD_PORT` | port the ironclad scan makes its real HTTP request to (default 80) |
| `AETHER_MAX_CLIENTS` | proxy clients served at once; past it new ones wait for a free slot (default by resources, 512 to 8192) |
| `AETHER_HALF_CLOSE_SECS` | how long a connection the client has finished sending on may sit silent before it is closed (default 30) |
| `AETHER_TCP_KEEPALIVE_SECS` | idle time before a keep-alive checks that the other end of a connection is still there; three unanswered ones close it (default 60) |
| `AETHER_TCP_CONNECT_SECS` | how long a connection through the tunnel may take to open (default 30) |
| `AETHER_REPROVISION` | 0 to stop replacing an identity Cloudflare has refused with a freshly registered one |
| `RUST_LOG` | standard rust log filter; overrides `--log-level` |
