# <img src="docs/icon.svg" alt="" width="32" height="32"> NexPinger (Elixir CUI)

English | [日本語](README.ja.md)

A CUI tool in Elixir that keeps monitoring many hosts over ICMP / TCP / UDP. On a TTY, you can switch between "Ping Results" and "Ping Statistics".

Inspired by [ExPing](https://www.woodybells.com/exping.html), a Windows tool that pings many addresses.

![NexPinger demo: streaming ping results, then the statistics screen via Tab](docs/demo/demo.gif)

## Features (so far)

- Loads hosts and checks (Items) from a YAML config file
- Each Item runs on its own interval
- ICMP ping (no privileges needed)
  - Linux: sends directly over an ICMP datagram socket. If the user's group is not in `net.ipv4.ping_group_range`, falls back to the `ping` command with `LC_ALL=C`
    (to enable: `sudo sysctl -w net.ipv4.ping_group_range="0 2147483647"`)
  - Windows: sends via a helper (`priv/bin/icmp_helper.exe`) that calls `IcmpSendEcho2` / `Icmp6SendEcho2`. If the helper is missing or can't run, falls back to `ping.exe` (parsed independently of the display language)
  - Other OSes: runs the OS `ping` command
  - Shows the method in use (and any fallback reason) at startup as `ICMP: ...`, per address family when IPv4 and IPv6 differ (e.g. `ICMP: IPv4: ICMP socket; IPv6: ping command (fallback: ...)`)
- TCP ping (checks `:gen_tcp.connect` and measures the RTT; see [TCP checks](#tcp-checks))
- UDP ping (sends a DNS / NTP / QUIC request and waits for any reply; see [UDP checks](#udp-checks))
- Streams one line per result (ok in green / NG in red)
- On a TTY, `Tab` switches between the result stream and Ping Statistics
- On a TTY, `Q` quits (`Ctrl+C` also works)
- Ping Statistics shows, per Item: runs, failures, loss rate, latest RTT, average, P95, P99
- RTT window set by `--stats-window` (default: 1000 attempts)
- Results can go to stdout and a log file at the same time
- Log file format: text / TSV / JSON Lines (`--log-format`)
- `--no-stdout` turns off console output
- `--help` shows help, `--version` shows the version
- For on-link targets, shows the MAC address from the neighbor table (ARP / NDP, IPv4 and IPv6; Linux and Windows)

## Download

Prebuilt binaries are on [GitHub Releases](https://github.com/jolly-jive/nexpinger/releases).

- `nexpinger`: escript. Needs Erlang/OTP 27 or later. On Windows, ICMP uses `ping.exe` because an escript can't bundle `icmp_helper.exe`. On Windows, use `nexpinger.exe` instead (see [Known issues](#known-issues))
- `nexpinger.exe`: single Windows executable (Burrito). No Erlang needed, but needs the Microsoft Visual C++ runtime. On first run, it unpacks itself under `%APPDATA%\.burrito`
- `nexpinger-linux-x86_64` / `nexpinger-linux-aarch64`: single Linux executables (Burrito). No Erlang needed, and no dependency on the system's glibc. Run `chmod +x` after the download. On first run, it unpacks itself under `~/.local/share/.burrito`, and puts its C library (musl) in `/tmp`

On Windows, winget installs `nexpinger.exe` as the `nexpinger` command, together with the Microsoft Visual C++ runtime it needs:

```powershell
winget install JollyJive.NexPinger
```

Open a new terminal to use the `nexpinger` command. `winget upgrade JollyJive.NexPinger` updates it to the latest release.

## Setup

```bash
mix deps.get
```

## Running

### 1. Run directly with mix

```bash
mix run --no-halt -e 'NexPinger.CLI.main(["config/hosts.yml"])'
```

### 1a. With options

```bash
mix run --no-halt -e 'NexPinger.CLI.main(["--log-file", "/tmp/nexpinger.log", "config/hosts.yml"])'
mix run --no-halt -e 'NexPinger.CLI.main(["--no-stdout", "--log-file", "/tmp/nexpinger.log", "config/hosts.yml"])'
mix run --no-halt -e 'NexPinger.CLI.main(["--log-file", "/tmp/nexpinger.tsv", "--log-format", "tsv", "config/hosts.yml"])'
mix run --no-halt -e 'NexPinger.CLI.main(["--stats-window", "500", "--stats-width", "120", "config/hosts.yml"])'
mix run --no-halt -e 'NexPinger.CLI.main(["--help"])'
```

### 2. Build and run as an escript

```bash
mix escript.build
./nexpinger config/hosts.yml
./nexpinger --log-file /tmp/nexpinger.log config/hosts.yml
./nexpinger --no-stdout --log-file /tmp/nexpinger.log config/hosts.yml
./nexpinger --log-file /tmp/nexpinger.jsonl --log-format jsonl config/hosts.yml
./nexpinger --stats-window 500 --stats-width 120 config/hosts.yml
./nexpinger --help
```

An escript can't bundle `priv/bin/icmp_helper.exe`, so on Windows it uses `ping.exe`.

### 3. Build and run as a single executable with Burrito

Burrito can't build on Windows, so build in WSL.
In WSL, the Zig cache must be on the Linux side or the build fails.

The Windows helper `priv/bin/icmp_helper.exe` (source: `c_src/icmp_helper.c`)
is cross-compiled with `zig cc` during `mix compile` and bundled in the release.
Without `zig`, this step is skipped (Windows then uses `ping.exe`).

```bash
ZIG_LOCAL_CACHE_DIR=/tmp/zig-cache-nexpinger MIX_ENV=prod BURRITO_TARGET=windows mix release
```

```powershell
.\burrito_out\nexpinger_windows.exe --help
.\burrito_out\nexpinger_windows.exe config\hosts.yml
```

For Linux, use `BURRITO_TARGET=linux_x86_64` or `BURRITO_TARGET=linux_aarch64`.
Without `BURRITO_TARGET`, all targets are built.
The Linux binary bundles a musl-based ERTS, so it doesn't depend on the system's glibc.
On first run, it unpacks itself under `~/.local/share/.burrito`.

```bash
ZIG_LOCAL_CACHE_DIR=/tmp/zig-cache-nexpinger MIX_ENV=prod BURRITO_TARGET=linux_x86_64 mix release
./burrito_out/nexpinger_linux_x86_64 --help
./burrito_out/nexpinger_linux_x86_64 config/hosts.yml
```

## CLI options

- `--log-file PATH`: append results to this file
- `--log-format FORMAT`: log file format (`text` (default) / `tsv` / `jsonl`). Requires `--log-file`
- `--log-rotate daily`: write a log file per day (see below). Requires `--log-file`
- `--no-stdout`: no console output
- `--stats-window N`: number of recent attempts for average / P95 / P99 (default 1000, min 1)
- `--stats-width N`: fixed stats screen width (80-120 columns). If omitted, the terminal width within 80-120, following resizes
- `--ping-command`: always use the OS `ping` command for ICMP, not the ICMP socket (Linux) or `icmp_helper.exe` (Windows)
- `--version`: show the version
- `--help`: show help
- `config file`: path to a config file (at least one; all are loaded if several)

Without `--log-file`, nothing is written to a file.

If the log file cannot be created at startup, NexPinger exits with an error. If a write fails while running (e.g. a full disk), monitoring continues and those results are not saved; stderr reports when writes start failing and when they succeed again.

If writes are so slow that 100,000 results wait (e.g. a stalled network share), results are dropped until the file catches up. Each target then gets one record with the status `dropped`, and stderr reports the total. The console does the same after 1,000 waiting results (e.g. while text is selected in a classic Windows console window (conhost, QuickEdit mode; Windows Terminal keeps running), or after Ctrl+S): each target gets a `DROPPED` line with the count and the time of the first dropped result, and the stats screen title shows `Dropped: N`, since those results are not in the statistics. Monitoring itself is never held up.

The log file is opened for each line, so it can be rotated from outside: move or delete it, and the next result creates a new file (with the header for TSV). With logrotate, the default `create` mode works; no `copytruncate` or signal is needed:

```
/var/log/nexpinger.tsv {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
}
```

On Windows, rename or delete the file the same way.

With `--log-rotate daily`, NexPinger writes a file per day instead: the date goes before the last extension, or at the end without one (`monitor.tsv` -> `monitor-2026-10-19.tsv`, `monitor` -> `monitor-2026-10-19`). The date is that of each result's timestamp (local time). Old files are not deleted.

On a TTY, `Tab` switches between Ping Results and Ping Statistics. On the stats screen, scroll with the Up/Down keys or `j`/`k`, and quit with `Q`. Stats are shown per Host/Item. Runs, failures, and loss rate are totals since startup. Average, P95, and P99 use only successful RTTs in the last `N` attempts; failures are excluded. The Latest column shows `ok <RTT>` on success and `NG` in red on failure. The MAC column shows `mac` / `no-mac` / `-` as of the latest attempt (see [Sample output](#sample-output)). The unit is shown at the top as `RTT: ms`. A bell rings on failure on both screens. Without a TTY, output is the plain result stream.

Percentiles use the nearest-rank method. With no RTT samples, `-` is shown.

Example:

```bash
./nexpinger --log-file ./monitor.log --no-stdout config/hosts.yml
```

This writes results to the file and prints nothing to stdout.

## Config file

YAML and `/etc/hosts` formats are detected from the content. In hosts format, each valid line's IP address and first host name become an ICMP check. Extra aliases point to the same host, so they are not separate checks. Each check is named `icmp`, so a host name may appear on one line only (`127.0.0.1 localhost` and `::1 localhost` together are an error). Interval and timeout use the Item defaults (1000 ms each). Use YAML for TCP / UDP checks and other settings.

### YAML (`config/hosts.yml`)

```yaml
hosts:
  - name: gateway
    address: 192.168.1.1
    items:
      - name: ping
        type: icmp
        interval: 1000

  - name: web-server
    address: example.com
    items:
      - name: https
        type: tcp
        port: 443
        interval: 3000
        timeout: 1000
      - name: http
        type: tcp
        port: 80
        interval: 5000

  - name: dns-server
    address: 192.168.1.10
    items:
      - name: dns
        type: udp
        service: dns
        interval: 2000
      - name: ntp
        type: udp
        service: ntp
        interval: 10000
```

- A host has `name` and `address`, and one or more checks in `items`
- A host's `family` (`ipv4`, `ipv6` or `auto`, default `auto`) sets the address family. For a host name in `address`, `ipv4` looks up the A record and `ipv6` the AAAA record. `auto` looks up the A record, else the AAAA record (if there is an A record, IPv6 is not tried even when IPv4 is unreachable). This order can differ from the OS: where IPv6 is usable, the OS `ping` and other tools usually prefer IPv6 for a name with both records. Set `family: ipv6` to check the IPv6 address. An IP address in `address` that does not match `family` is a config error
- Names are resolved once at startup, and that IP address is checked until exit. Later DNS changes are not followed; restart to resolve again. A host that cannot be resolved at startup is an error and NexPinger exits. If a name has several addresses, the first one is used and a message lists the others
- An Item has `name`, `type` (`icmp`, `tcp` or `udp`), `interval` (ms), and `timeout` (ms, default 1000)
- `interval` is the time from one probe start to the next, so the probe time does not add to it. If a probe takes longer than `interval` (for example, a `timeout` longer than `interval`), the missed probes are skipped and the next one starts on schedule
- `port` is required for `type: tcp`
- `service` (`dns`, `ntp` or `quic`) is required for `type: udp`. `port` defaults to the service's standard port (dns: 53, ntp: 123, quic: 443)
- An unknown key is a config error, so a typo is not silently ignored
- `port` is an integer from 1 to 65535. `interval` and `timeout` are integers from 1 to 86400000 (one day)
- `name` and `address` are strings. A YAML number such as `name: 123` is an error; quote it (`name: "123"`)
- Each pair of host name and Item name must be unique across all config files. A host name may repeat with other Item names, e.g. one host entry per address family

### ICMP checks

- Sends one Echo Request. OK if the matching Echo Reply comes back within `timeout`
- No reply within `timeout` is NG (`timeout`). With the ICMP socket (Linux) and `icmp_helper.exe` (Windows), an ICMP error from the target or a router on the path is NG at once: `unreachable` (Destination Unreachable) or `ttl expired` (Time Exceeded, e.g. a routing loop). The `ping` command on Linux and macOS reports them the same way. Windows `ping.exe` localizes its messages, so both are `unreachable` there. Any other `ping` failure is `ping failed (exit <status>)`
- RTT resolution depends on the method. The ICMP socket and `icmp_helper.exe` measure below 1 ms. The `ping` command's printed value is used as is, so with Windows `ping.exe` the RTT is in whole ms, and `<1ms` counts as 1 ms

### TCP checks

- OK when the 3-way handshake completes. No data is sent or received, and the connection is closed at once. This shows the port accepts connections, not that the service works
- RTT is the time to connect (SYN to SYN/ACK)
- A refused connection (RST), or no connection within `timeout`, is NG
- If a device on the path (a firewall's SYN proxy, a load balancer, etc.) completes the handshake for the target, the OK and the RTT are that device's

### UDP checks

A UDP check sends a request that makes the service reply, and **only checks whether a reply comes back. It does not inspect the reply content.** The goal is network reachability, so a DNS NXDOMAIN or REFUSED, an NTP Kiss-o'-Death, or a malformed reply all count as OK.

| `service` | Request sent |
|---|---|
| `dns` | `. SOA` query, RD=0 (norec), no EDNS |
| `ntp` | NTPv4 client request (mode 3), 48 bytes |
| `quic` | Long header Initial with a reserved, unsupported version (`0x1a2a3a4a`), padded to 1200 bytes. The server replies with Version Negotiation |

- RTT is the time from sending the request to the first reply, including the server's processing time. With RD=0, a DNS resolver answers from its cache (or refuses) without recursing, so the RTT does not include recursion time
- No reply within `timeout` is NG (`timeout`)
- An ICMP Port Unreachable is not a UDP reply, so it is NG (`port unreachable`). This matches TCP, where a RST is NG (`connection refused`). It may also come from a firewall (e.g. iptables `REJECT`) rather than the target itself
- On Linux, an ICMP error from a router on the path is also NG at once: `host unreachable`, `network unreachable`, or `ttl expired` (Time Exceeded). On other OSes, such errors may end as `timeout`
- Public NTP servers often rate-limit clients that poll too often, and may reply with Kiss-o'-Death or drop requests. So an NTP item's `interval` defaults to 8000 ms, and a warning is shown at startup if it is set under 8000 ms. Use 8000 ms or more for servers you don't run yourself

### hosts format

```text
127.0.0.1 localhost localhost.localdomain
::1       ip6-localhost ip6-loopback
192.168.1.5 nas
```

## Sample output

```
Resolved: web-server: example.com -> 203.0.113.10
------------------------------------------------------------
2026-09-16 12:00:00.123 192.168.1.1  mac    ping  icmp    ok     1.23 ms  gateway
2026-09-16 12:00:01.456 203.0.113.10 -      https 443/tcp ok    45.67 ms  web-server
2026-09-16 12:00:02.789 192.168.1.10 no-mac ping  icmp    NG timeout      dns-server
2026-09-16 12:00:03.012 192.168.1.10 mac    dns   53/udp  ok     2.34 ms  dns-server
```

The columns are: time, IP address, MAC, Item name, port/protocol, `ok` / `NG`, RTT or failure reason, host name. Times are local time, on screen and in files. The IP address, Item name and port/protocol columns are as wide as the longest value in the config, so nothing is cut. When `address` is a host name, only the resolved IP is shown; the name and its IP are shown once at startup (`Resolved: ...`).

The MAC column shows whether the MAC address was found in the neighbor table (ARP / NDP):

| Value | Meaning |
|---|---|
| `mac` | Found |
| `no-mac` | The host is on-link (in the subnet of one of this machine's interfaces), but not found |
| `-` | The host is off-link, or is this machine itself |

The subnets are read from the interfaces once at startup. Lookups are cached per IP for 15 s.

With `--log-format text` (default), the log file gets the same format, but with the MAC address itself in place of `mac`. With `--no-stdout`, nothing goes to the console; results go only to the file.

### Log file formats

`--log-format tsv` / `jsonl` write raw data with no padding or units, for easy analysis in Excel and similar tools. Fields, in order:

| Field | Content |
|---|---|
| `timestamp` | Time of the check (local time, `2026-09-30 12:00:00.123`) |
| `host` | Host name |
| `address` | Address |
| `resolved` | IP address used for the check |
| `mac` | MAC address (missing if not found) |
| `item` | Item name |
| `type` | `icmp` / `tcp` / `udp` |
| `port` | Port number (missing for ICMP) |
| `status` | `ok` / `ng` / `dropped` |
| `rtt_ms` | RTT (ms, not rounded; missing on NG) |
| `error` | Failure reason (missing on OK). For `dropped`: `42 results dropped since <time of the first one>`; `timestamp` is the time of the last one |

- **TSV**: tab-separated. A header line is written only when the file is empty. Missing values are empty. Tabs and newlines in values become spaces
- **JSON Lines**: one object per line. Missing values are `null`; `port` and `rtt_ms` are numbers

Existing files are appended to without checking their format, so don't mix formats in one file.

```text
timestamp	host	address	resolved	mac	item	type	port	status	rtt_ms	error
2026-09-16 12:00:00.123	gateway	192.168.1.1	192.168.1.1	00:00:5e:00:53:01	ping	icmp		ok	1.23	
2026-09-16 12:00:02.789	dns-server	192.168.1.10	192.168.1.10		ping	icmp		ng		timeout
```

```json
{"timestamp":"2026-09-16 12:00:01.456","host":"web-server","address":"example.com","resolved":"203.0.113.10","mac":null,"item":"https","type":"tcp","port":443,"status":"ok","rtt_ms":45.67,"error":null}
```

There is no built-in graphing. For charts, feed TSV / JSON Lines logs to an external tool (Excel, Livebook, etc.).

## Architecture

See [docs/architecture.md](docs/architecture.md) for the process layout and how results flow from probes to the console and the log file.

## Known issues

- On Windows, the escript (`nexpinger`) shows the Erlang VM's BREAK menu on `Ctrl+C`. Type `a` and Enter to quit. `nexpinger.exe` does not have this problem
- On Windows, `Ctrl+Break` shows the same BREAK menu, in `nexpinger.exe` too. Use `Ctrl+C` or `Q` to quit

## Planned (not started)

- More UDP services (SNMPv3, STUN)

## License

Copyright 2026 Cayenne Ryo

Licensed under the [Apache License 2.0](LICENSE). See also [NOTICE](NOTICE).

The release binaries include third-party software (Elixir, Erlang/OTP, yaml_elixir, yamerl, Burrito, etc.). Their licenses are in [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES), which is also attached to each GitHub Release.

## Ice cream

If NexPinger saves you some trouble, buy me an ice cream. 🍦

*This is a request, not a license term. NexPinger is under Apache-2.0, with no extra conditions.*
