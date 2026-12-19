# TLS

The TLS handshakes of the tunnel and its setup (MASQUE over HTTP/3 and HTTP/2, the WARP API calls and the DoH lookup of the ECH key) use Chrome's fingerprint as BoringSSL builds it.

## Certificates

Certificates are not checked by default. `--tls-verify` holds the MASQUE gateway's certificate to the pins Aether carries and checks the WARP API and DoH certificates against the system roots. It is on by default with `--team`; `AETHER_TLS_VERIFY=0` turns it off. `--insecure` skips the root checks of the Zero Trust sign-in, the bridge fetches, the API calls and the DoH lookup. The gateway stays pinned.

## ECH

`--ech auto` looks up an Encrypted Client Hello key and hides the server name on the MASQUE handshakes and the API calls. When there is no key it can use, nothing is sent rather than the name in the clear.

| Flag | Default | Sets |
| --- | --- | --- |
| `--ech <auto\|base64>` | off | look the key up, or give it |
| `--ech-dns <url>` | `udp://1.1.1.1` | the resolver: `udp://`, `tcp://` or a DoH `https://` URL |
| `--ech-domain <name>` | `cloudflare-ech.com` | the domain whose key is used |

After a DoH URL, `@address=` sends the connection to another address and `@sni=` puts another name in the ClientHello. The URL's host stays the HTTP host:

```sh
aether --ech auto --ech-dns 'https://doq.dns4all.eu/dns-query@address=2.2.2.2@sni=google.com'
```

## Fingerprint

| Flag | Default |
| --- | --- |
| `--tls-ciphers` | Chrome's TLS 1.2 suites, `ALL:!aPSK:!ECDSA+SHA1:!3DES` |
| `--tls13-ciphers` | Chrome's order: AES-GCM first with AES instructions, ChaCha20 first without |
| `--tls-groups` | `P-256:X25519:P-384` |
| `--tls-key-shares` | the first group and the first of the other kind |
| `--tls-sigalgs` | BoringSSL's: Chrome's eight, then `rsa_pkcs1_sha1` |
| `--tls-cert-compression` | none; `zlib`, `brotli`, `zstd` |
| `--tls-alps new\|old` | none |
| `--tls-trust-anchors` | none |
| `--tls-server-padding <n>` | none |
| `--disable-grease` | GREASE is sent |
| `--enable-grease-sigalgs` | off |
| `--enable-ech-grease` | off |
| `--disable-ocsp-stapling` | OCSP is asked for |
| `--disable-sct` | SCTs are asked for |
| `--disable-session-ticket` | session tickets are offered |
| `--disable-extension-permutation` | extensions are reordered on each handshake |

Lists are separated by `:`. HTTP/3 lists no TLS 1.2 suites. A value BoringSSL does not take stops Aether at startup with the option named.
