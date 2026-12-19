# Troubleshooting

**Nothing connects.** Change the carrier first: `--h2` if HTTP/3 fails, then `--fragment` on HTTP/2. Then try `--wg` or `--gool-classic`. gool needs MASQUE to work.

**The tunnel comes up but nothing loads.** The data check should reject such a gateway and keep scanning. Run with `--verbose` to see why. `--no-data-check` turns the check off.

**It keeps dropping.** Try a heavier `--noize` profile, or another scan mode.

**The scan is slow.** Use `--turbo`, or name a gateway with `--peer`.

**It is slow.** Leave the nested modes for plain MASQUE or WireGuard. On HTTP/2, try HTTP/3 if UDP is open.

**Every start scans again.** Accept the reconnect prompt, or pass `--quick-reconnect`.

**The exit is in the wrong country.** See [Exit country](Exit-country).

**The proxy port is taken.** Another program holds it. Pick another with `--bind`. On Windows, `netsh interface ipv4 show excludedportrange protocol=tcp` lists reserved ports.

When reporting a problem, include the version (`aether -v`), the command and the output of `--verbose`, with your identity files left out.
