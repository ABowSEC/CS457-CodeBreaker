# CS457 Code-Breaker (Mastermind)

A two-player networked Mastermind game for the console. The server picks a secret code of 4 unique digits. Players take turns guessing, and after each guess the server reports how many digits are in the right place and how many are right but in the wrong place. The first player to crack the code wins. If both players use all 10 attempts, the game is a draw.

Deployed on a Cisco CML topology: one IOSv router (`AB-R1`) acting as default gateway, DHCP server and DNS server for three subnets, two Alpine client nodes, and an Alpine game server at `192.168.20.100` (`server.bowman.edu`).

Requires Python 3.8+ and the standard library only.

## Running

```text
# Server: binds 0.0.0.0, port 1024-65535 required
python3 server.py -p 8080
python3 server.py -p 8080 -t 30 -g 60   # 30 s turns, 60 s reconnect grace

# Clients: the hostname is resolved through DNS
python3 client.py -i server.bowman.edu -p 8080
python3 client.py -i server.bowman.edu -p 8080 -a Alice   # -a skips the alias prompt
```

### CLI flags

| Program | Flag | Meaning |
|---|---|---|
| server | `-p, --port` | Listening port (required, 1024-65535) |
| server | `-t, --turn-seconds` | Seconds per turn (default 120) |
| server | `-g, --grace-seconds` | Seconds a dropped player has to reconnect (default 60, `0` = forfeit immediately) |
| client | `-i, --ip` | Server hostname or IP, resolved via DNS (required) |
| client | `-p, --port` | Server port (required) |
| client | `-a, --alias` | Player alias (prompted for if omitted) |

## Playing

During your turn, type 4 unique digits (for example `0123`). After a game, both players are asked `Play again? (y/n)`. Session wins and guesses carry over into rematches.

- **`quit`** leaves on purpose: your opponent wins by forfeit.
- **Ctrl+C**, a closed terminal or a network drop is treated as an *accidental* disconnect. The server pauses the game and holds your seat for the grace period. Re-run the client with the **same alias** to rejoin:

  ```text
  python3 client.py -i server.bowman.edu -p 8080 -a Alice
  ```

  Both players receive a `STATE_RESUME` with the full board, scores and current turn, and play continues where it stopped. If you do not return in time, you forfeit.

If the hostname cannot be resolved, the client prints a DNS troubleshooting hint and exits with status 1.

## Repository layout

| Path | Purpose |
|---|---|
| `server.py` | Single-threaded `selectors` event loop, game FSM, stateful reconnection |
| `client.py` | Console client: argument parsing, DNS resolution, receiver thread, UI |
| `protocol.py` | 4-byte length-prefix framing, JSON serialization, schema validation |
| `game.py` | Pure game rules (secret, scoring, turns, timeouts, board history, leaderboard) |
| `tests/` | Unit and integration tests |
| `sprint_0_sow.md` | Statement of Work (Sprint 0) |
| `docs/sprint_1_protocol.md` | Application protocol blueprint (Sprint 1, updated for Sprint 5) |
| `docs/sprint_1_fsm.md` | Finite state machine specification (Sprint 1, updated for Sprint 5) |
| `docs/sprint_2_concurrency.md` | Concurrency architecture (Sprint 2) |
| `docs/sequence_diagram.md` | Message sequence diagram |
| `docs/sprint_4_topology.yaml` | Exported CML topology (Sprint 4) |
| `docs/sprint_4_network_report.pdf`, `docs/sprint_4_dns_lookup.pcap` | Sprint 4 network report and DNS capture |
| `sprint_5_report.md` | Sprint 5 combined impairment, reconnection and architecture report |
| `sprint_5_degraded_network.pcap` | Capture of gameplay under CML link impairment |
| `sprint_5_video_walkthrough.mp4` | 10-minute narrated walkthrough (or link in the report) |
| `screenshots/` | Figures used in the Sprint 5 report |

## Tests

```text
python3 -m unittest discover -s tests -v
```

The integration tests start a real `server.py` on a free localhost port and script two clients through wins, invalid moves, fragmented frames, timeouts, forfeits, rematches, and abrupt disconnect / reconnect.
