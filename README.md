# HexaHavoc

HexaHavoc runs `mitm6` and Impacket's `ntlmrelayx` in tmux for authorized IPv6 DNS and NTLM relay testing.

## Requirements

- Linux with IPv6 enabled, root privileges, and an interactive terminal outside tmux
- Bash, Python 3, tmux, iproute2, `mitm6`, and `impacket-ntlmrelayx`

## Usage

| Flag | Purpose |
| --- | --- |
| `-d <domain>` | DNS domain filter for a new run. Required. |
| `-t <IP>` | Relay destination IPv4 or IPv6 address. Required. |
| `-i <interface>` | Network interface. Defaults to `eth0`. |
| `-l <directory>` | Parent directory for saved output. Defaults to `dumps/`. |
| `--duration <seconds>` | Set a shutdown deadline in positive whole seconds. |
| `--check` | Validate local prerequisites and supplied settings without starting tools. |
| `--status` | List running HexaHavoc sessions. |
| `--attach` | Attach to a running HexaHavoc session. |
| `--stop` | Stop a running HexaHavoc session and keep saved output. |
| `--session <name>` | Select a session by exact name for status, attach, or stop. Required for attach or stop when multiple sessions exist. |
| `-v` | Trace launcher commands. May expose arguments in terminal output. |
| `-s` | Hide launcher status messages. Tool output and errors stay visible. Incompatible with `-v`. |
| `-h` | Show built-in help with `./hexahavoc.sh -h`. |

The relay destination does not restrict which clients on the local network can be affected by rogue DHCPv6 responses. Older unmarked sessions must be managed directly in tmux.

Detaching leaves the session running. If either tool exits, the whole session closes and saved logs remain. With `--duration`, the session stops at the deadline or if the timer exits early or a window is removed.

## Assessment scope and results

A live run can change Active Directory, including creating accounts. Verify any directory changes after an authorized assessment and follow the agreed cleanup procedure. Closing tmux stops the local tools and leaves directory changes in place.

Preflight validates local setup. Startup checks process liveness. DNS redirection, relayed authentication, and a confirmed directory change are separate observations. Session status and saved files alone cannot establish those outcomes. For defensive follow-up, see Microsoft's guidance on [LDAP signing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-signing) and [LDAP channel binding](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-channel-binding).

## Output

Each run saves separate tool logs and `run-summary.txt` in a private, timestamped directory under `dumps/` by default. The summary records the UTC start time and the `mitm6` and Impacket package versions visible to the launcher's Python. Versions show as `unknown` when metadata is unavailable. Tools installed in a separate Python environment may have different versions.

`shutdown.log` records the first observed tool exit, timer expiry, or `--stop` with a UTC timestamp. It is absent during a run until one of those events is recorded. It can also be missing after a startup failure, manual tmux closure, early timer loss, host or tmux crash, or a write failure.

Restrict access, redact sensitive data before sharing, and follow the assessment's retention and deletion requirements.

### Sample output

This example shows a run that ended when its timer expired.

`run-summary.txt`

```text
started_at_utc: 2026-11-27T06:30:00Z
mitm6_version: 0.3.0
impacket_version: 0.13.0
```

`shutdown.log`

```text
2026-11-27T06:35:00Z timer_expired
```

## Tests

```sh
bash -n hexahavoc.sh
python3 -B -m unittest discover -s tests -v
python3 -B tests/tmux_smoke.py -v
```

The smoke test requires tmux and uses an isolated server with inert commands. The tests can run without root privileges.

## Disclaimer

HexaHavoc is provided as is for authorized security testing and education. Use it only on systems and networks you own or have explicit permission to test. You are responsible for staying within the agreed scope and complying with applicable laws.
