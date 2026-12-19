# OpenWrt

Aether runs on OpenWrt as one static binary of 7 to 10 MB. Pick the archive by `uname -m`:

| `uname -m` | Routers | Archive |
| --- | --- | --- |
| `aarch64` | MediaTek MT7981/MT7986 (Xiaomi AX3000T), Qualcomm IPQ807x, Raspberry Pi 4/5 | `aether-linux-aarch64-musl.tar.gz` |
| `armv7l` | Qualcomm IPQ40xx, MediaTek MT7623, other Cortex-A7/A9/A15 | `aether-linux-armv7-musl.tar.gz` |
| `x86_64` | mini PCs and VMs | `aether-linux-x86_64-musl.tar.gz` |

MIPS routers, such as MT7621, are not supported.

## Install

```sh
cd /tmp
A=aether-linux-aarch64-musl.tar.gz
wget https://github.com/CluvexStudio/Aether/releases/latest/download/$A
wget https://github.com/CluvexStudio/Aether/releases/latest/download/$A.sha256
sha256sum -c $A.sha256 && tar -xzf $A && mv aether /usr/bin/aether
mkdir -p /etc/aether
aether --config /etc/aether/aether.toml
```

If `wget` fails with an SSL error, run `opkg update && opkg install ca-bundle`, or copy the archive over with `scp`.

Keep the config in `/etc/aether`. `/tmp` is cleared on reboot, and a lost identity means a new registration on every boot, which Cloudflare rate limits.

## Start on boot

Save as `/etc/init.d/aether`:

```sh
#!/bin/sh /etc/rc.common

USE_PROCD=1
START=95
STOP=10

start_service() {
    procd_open_instance
    procd_set_param command /usr/bin/aether \
        --config /etc/aether/aether.toml \
        --perf low \
        --protocol masque \
        --scan balanced \
        --ip v4 \
        --bind 127.0.0.1:1819 \
        --quick-reconnect
    procd_set_param respawn 3600 5 0
    procd_set_param stdout 1
    procd_set_param stderr 1
    procd_close_instance
}
```

```sh
chmod 755 /etc/init.d/aether
/etc/init.d/aether enable
/etc/init.d/aether restart
```

Add `--h2` where UDP is blocked. If the router sends its own traffic into a tun, add `--mark 255` and a rule for it; see [Upstream proxy and firewall mark](Upstream-proxy-and-firewall-mark).

## Check

```sh
logread -e aether | tail -30
curl -sS -m 20 -x socks5h://127.0.0.1:1819 https://www.cloudflare.com/cdn-cgi/trace
```

The trace shows `warp=on`.

## Sharing with the LAN

Bind to the router's LAN address, for example `--bind 192.168.1.1:1819`. The proxy has no password, so never bind it to the WAN.

In PassWall or PassWall2, add a SOCKS5 node for `127.0.0.1:1819` and use it in a shunt or as the default node.
