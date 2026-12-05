# Sprint 5 Report: Link Degradation, Stateful Reconnection & Retrospective

**Student:** Andrew Bowman  
**Course:** CS 457 Computer Networks, Fall 2026  
**Project:** Code-Breaker (Mastermind), `server.bowman.edu:8080`  
**Video walkthrough:** `sprint_5_video_walkthrough.mp4`
**Degraded capture:** `sprint_5_degraded_network.pcap`

---

# Part A: Impairment & Stateful Reconnection Testing

## A.1 CML Link Condition Parameters

The impairment was applied to the **AB-R1 Gi0/3 <-> AB-Server eth0** link (Subnet C, 192.168.20.0/24). Every game packet from both clients crosses this link, so both players experience the same degraded path.

| Parameter | Value applied |
|---|---|
| Latency | <!-- TODO e.g. 150 --> ms |
| Jitter | 20 ms |
| Packet loss | <!-- TODO e.g. 8 --> % |
| Link | AB-R1 Gi0/3 <-> AB-Server eth0 |

![CML link condition on Gi0/3](screenshots/cml_link_condition.png)

*Figure A1: Active CML Link Condition properties on the Gi0/3 <-> AB-Server link.*

## A.2 Wireshark Link Degradation Analysis

The capture `sprint_5_degraded_network.pcap` was taken on the impaired Gi0/3 link while two clients played a full game against the server on TCP port 8080.

| Display filter | Packets matched | What it shows |
|---|---|---|
| `tcp.port == 8080` | <!-- TODO --> | All game traffic |
| `tcp.analysis.retransmission` | <!-- TODO --> | Segments re-sent after loss |
| `tcp.analysis.duplicate_ack` | <!-- TODO --> | Receiver signalling a sequence gap |
| `tcp.analysis.out_of_order` | <!-- TODO --> | Segments arriving after a gap was filled |
| `tcp.analysis.fast_retransmission` | <!-- TODO --> | Retransmits triggered by 3 duplicate ACKs |

### TCP Retransmissions

![Retransmissions](screenshots/ws_retransmission.png)

*Figure A2: `tcp.analysis.retransmission`.*

When CML drops a segment carrying a framed game message (for example a `MOVE` or `STATE_UPDATE`), the sender never receives an ACK covering those bytes. After the retransmission timeout (RTO) expires, or after three duplicate ACKs (fast retransmit), the sender's TCP stack re-sends the same sequence range. Wireshark marks the second copy as a retransmission because its sequence number has already been seen. The application never sees any of this: TCP delivers the bytes in order, and the server's `FrameBuffer` reassembles the 4-byte length-prefixed frame as normal.

### Duplicate ACKs and Out-of-Order Segments

![Duplicate ACKs](screenshots/ws_duplicate_ack.png)

*Figure A3: `tcp.analysis.duplicate_ack`.*

When a segment is lost but a later one arrives, the receiver cannot advance its cumulative ACK past the gap, so it repeats the last ACK number. Wireshark labels these `[TCP Dup ACK #n]`. Three duplicates trigger a fast retransmission of the missing segment without waiting for the full RTO. Because game messages are small and sent one turn at a time, there are often too few segments in flight to produce three duplicates, so most recovery in this capture happens through RTO-based retransmission instead.

### Timeouts and RTT Delays

![RTT delays](screenshots/ws_rtt_delay.png)

*Figure A4: Time delta between a `MOVE` and its ACK / `STATE_UPDATE` reply. Columns added: `frame.time_delta_displayed` and `tcp.analysis.ack_rtt`.*

With the link condition active, the gap between a client's segment and the server's ACK grew from under 1 ms (unimpaired) to roughly <!-- TODO --> ms, which matches the configured latency plus or minus the 20 ms jitter. For a lost segment, the delay before the retransmission is much longer (the RTO, at least 200 ms on Linux, doubling on each repeat loss). The player notices this as a short pause before the board updates, but the game state is never corrupted, because:

- TCP guarantees ordered, reliable delivery of the byte stream.
- Every `MOVE` carries a `turn_id`, so a delayed or stale move is rejected with `STALE_TURN` instead of being applied to the wrong turn.
- The server is the only authority on game state; clients only display what the server broadcasts.

## A.3 Stateful Reconnection Console Logs

**Test procedure:** the game was started on the impaired topology, two guesses were played, then AB-Client1 was terminated with Ctrl+C on its own turn. The client closes with `SO_LINGER = 0`, which makes the kernel send a TCP RST (an abrupt drop, not a polite quit). AB-Client1 was then re-launched with the same alias.

### Client 1: abrupt disconnect

```text
Enter 4 unique digits, or 'quit' to leave.
Your guess:
[Ctrl+C] Connection dropped abruptly (TCP RST).
To rejoin, run within the grace period:
  python3 client.py -i localhost -p 8080 -a Alice
```

### Server: ConnectionResetError caught, state preserved during the grace period

```text
13:58:28 [SERVER] Turn 3: Player 1 to move (120s)
13:59:01 [SERVER] P1:Alice socket error: ConnectionResetError ([WinError 10054] An existing connection was forcibly closed by the remote host)
13:59:01 [SERVER] P1:Alice departed (CONNECTION_LOST) during PLAYER_TURN
13:59:01 [SERVER] FSM PLAYER_TURN -> PAUSED
13:59:01 [SERVER] P1:Alice marked TEMPORARILY_DISCONNECTED; holding game state for 60s
13:59:01 [SERVER] Preserved state: turn_id=3 active=P1 board=2 turns counters=[{"player_number":1,"attempt_count":1,"miss_turn":0},{"player_number":2,"attempt_count":1,"miss_turn":0}] turn_time_left=87s
13:59:01 [SERVER] SEND -> P2:Bob PLAYER_STATUS {"event":"DISCONNECTED","player_number":1,"alias":"Alice","grace_seconds":60,"message":"Alice lost connection. Game paused; waiting up to 60s for them to rejoin."}
```

The server does not crash and does not delete the room. It marks the player `TEMPORARILY_DISCONNECTED`, moves the FSM to `PAUSED`, freezes the turn timer, and keeps the board history, attempt counters and active turn in memory for 60 seconds. AB-Client2 is told through a `PLAYER_STATUS` message.

### Client 2: notified of the drop and the return

```text
Waiting for Alice's guess... (turn 3)

[!] Alice lost connection. Game paused; waiting up to 60s for them to rejoin.

[+] Alice is back.

```

### Client 1: reconnect and STATE_RESUME

```text
 STATE_RESUME: Game resumed. You are Player 2.
====================================================
----------------------------------------------------
 Turn | Player         | Guess | Right | Moved
----------------------------------------------------
    1 | P1 Alice       | 1234  |   0   |   1
    2 | P2 Bob         | 9876  |   0   |   3
----------------------------------------------------
 Score  P1 Alice: 1/10 attempts, 0 missed  |  P2 Bob: 1/10 attempts, 0 missed
 Leaderboard (session)
   #  Player               Wins  Guesses
   1  Alice                   0        1
   2  Bob                     0        1
```

### Server: socket re-attached

```text
13:59:16 [SERVER] Accepted connection from 127.0.0.1:60701
13:59:16 [SERVER] RECV <- 127.0.0.1:60701 CONNECT {"alias":"Alice"}
13:59:16 [SERVER] Re-attached 127.0.0.1:60701 to P1:Alice (session resumed)
13:59:16 [SERVER] FSM PAUSED -> PLAYER_TURN
13:59:16 [SERVER] Turn 3 resumed: Player 1 to move (87s)
```

**Result:** after reconnecting, both clients show the same board, the same attempt counts, the same `turn_id` and the same active player as before the drop. Play continued on the interrupted turn with no state loss.

### Reconnection design summary

| Situation | Server behaviour |
|---|---|
| Socket lost mid-game (EOF, `ConnectionResetError`, `BrokenPipeError`, keepalive timeout) | Seat held for 60 s (`-g`), FSM -> `PAUSED`, turn clock frozen, opponent sent `PLAYER_STATUS DISCONNECTED` |
| Same alias sends `CONNECT` within the grace period | New socket attached to the existing `Player` object; `PLAYER_STATUS RECONNECTED` + `STATE_RESUME` to both clients; FSM -> `PLAYER_TURN` |
| Opponent sends `MOVE` while paused | `ERROR GAME_PAUSED`, no state change |
| A different alias tries to join while a seat is held | `ERROR ROOM_FULL` ("only Alice may rejoin") |
| Grace period expires | `GAME_OVER FORFEIT / CONNECTION_LOST`, survivor returned to the lobby |
| Player types `quit` (intentional `DISCONNECT`) | Immediate forfeit, unchanged from Sprint 3 |

Silent link failures (100% loss, no FIN or RST) are detected by TCP keepalive (idle 10 s, interval 5 s, 3 probes) and `TCP_USER_TIMEOUT` (30 s), so a dead peer is noticed in under 30 s instead of the operating-system default of about two hours.

---

# Part B: Architectural Choices & Project Retrospective

## B.1 Concurrency Model: `selectors` (single-threaded event loop)

The server uses **non-blocking sockets multiplexed by `selectors.DefaultSelector`** in a single thread. The listening socket and every client socket are registered with the selector. Each wake-up handles readable sockets (accept, or receive and reassemble frames), writable sockets (flush per-client outgoing buffers), and timers.

### Why not one thread per client?

Code-Breaker is strictly turn-based with two players: at any moment only one player can make a valid move. The work is sequential by nature, so threads add cost without adding useful parallelism.

| Criterion | Thread per client | `selectors` event loop (chosen) |
|---|---|---|
| **Resource overhead** | One OS thread and its stack per connection | One thread total; each socket costs a file descriptor and a small buffer |
| **Context switching** | The kernel switches between threads that mostly sit blocked in `recv()` | No switches; the loop only runs when the OS reports a ready socket or a timer is due |
| **Synchronization** | Board, turn, counters and the player table are shared, so every access needs a `threading.Lock`; turn checks and score updates must be atomic, which creates race and deadlock risk | None needed: one thread owns all state, so each handler runs to completion without being interrupted |
| **State isolation** | Per-thread locals are natural, but cross-player events (broadcasts, forfeits) touch shared state anyway | Per-connection state lives in a `ClientConn` object (inbox `FrameBuffer`, outbox `bytearray`, `Player`); game state lives in one `GameServer` |
| **Timers** | Needs extra timer threads, or polling inside each client thread | The turn deadline and reconnect grace deadlines are folded into the `select()` timeout (`next_wakeup()`) |
| **Scalability** | Fine for 2 players; degrades with thousands of mostly idle threads | Scales to thousands of sockets on one core (the model used by nginx and asyncio) |
| **Complexity** | Simple blocking code per client, hard to reason about together | Requires manual buffering of partial frames and partial sends, which `FrameBuffer` and the per-client outbox handle |

The main cost of the event-loop model is that **no handler may block**: a slow computation would stall every client. Game logic here is a few comparisons per move, so this is not a concern.

The **reconnect feature confirmed the choice**. Holding a seat, freezing the turn clock and swapping a new socket into an existing `Player` are just changes to a few dictionaries inside the single thread. With threads, the old client thread could still be unwinding its exception while the new thread attached, which would need careful locking around the player table.

### The client uses two threads

The client is the opposite case: `input()` blocks, but the client must still print server pushes (the opponent's guesses, disconnect notices) while the user is typing. It therefore uses a **receiver thread** for the socket and the **main thread** for keyboard input. The shared `ClientState` is protected by one `threading.Lock` and a `threading.Condition`, which wakes the input thread only when input is actually needed (our turn, a rematch question, or a resume).

## B.2 Library Choices & Rationale

The project uses only the Python standard library, so it runs on the minimal Alpine CML nodes with no `pip install`.

| Library | Used in | Purpose & rationale |
|---|---|---|
| `socket` | server, client | TCP sockets (`AF_INET`, `SOCK_STREAM`); DNS resolution of `server.bowman.edu` with `gethostbyname`; socket options `SO_REUSEADDR`, `SO_KEEPALIVE`, `TCP_KEEPIDLE/INTVL/CNT`, `TCP_USER_TIMEOUT`, `SO_LINGER` |
| `selectors` | server | Portable readiness multiplexing (picks epoll / kqueue / select automatically); the core of the concurrency model |
| `struct` | protocol, client | Packs and unpacks the 4-byte big-endian (`!I`) length prefix; packs `SO_LINGER` for the abrupt RST close |
| `json` | protocol, server | Human-readable, self-describing message bodies (`msg_type` + `payload`); easy to inspect in Wireshark's "Follow TCP Stream" |
| `argparse` | server, client | Required CLI flags (`-p`, `-i`), optional flags (`-a`, `-t`, `-g`), range validation through a custom `port_type`, and automatic `-h` help |
| `threading` | client | Receiver thread, plus `Lock` / `Condition` for safe shared state |
| `logging` | server | Timestamped `[SERVER]` console lines for every FSM transition, SEND/RECV and disconnect; this is the evidence in Part A |
| `enum` | server | Named FSM states (`State.PLAYER_TURN`, `State.PAUSED`, ...) instead of loose strings |
| `time` | server | `time.monotonic()` for turn and grace deadlines (immune to wall-clock changes) |
| `math` | server | `ceil` for the whole seconds reported in `STATE_RESUME` |
| `random` | game | `random.sample` to generate a secret of 4 unique digits |
| `re` | protocol | Alias validation (`^[A-Za-z0-9_]{1,20}$`) |
| `sys` | server, client | Clean exit codes on DNS or connection failure |
| `unittest`, `subprocess` | tests | Unit tests for framing and rules; integration tests that launch a real `server.py` and script raw TCP clients (44 tests, including reconnection) |

## B.3 Project Retrospective

### What went right

- **Clear protocol from Sprint 1.** Length-prefixed JSON with a strict per-message schema meant framing bugs never reached game logic. Sprint 5 added two messages (`PLAYER_STATUS`, `STATE_RESUME`) and one error code without changing any existing message.
- **Separation of concerns.** `protocol.py` (wire format), `game.py` (pure rules, no sockets) and `server.py` (I/O + FSM) could each be tested on their own. Adding `Round.history` for reconnection was a few lines in `game.py`.
- **The single-threaded server stayed simple.** No locks, no races, and the turn timer and grace timer are both handled by the `select()` timeout.
- **Server-authoritative state with `turn_id`.** Under 100+ ms latency and packet loss, delayed or duplicated client input cannot corrupt the game: stale moves are rejected with `STALE_TURN`.
- **Network deployment.** The 1-router, 3-subnet CML topology with IOS DHCP and DNS (`ip host server.bowman.edu 192.168.20.100`) let the client use a hostname rather than a hard-coded IP, and the client prints a clear DNS troubleshooting hint if resolution fails.
- **Resilience.** Abrupt drops now pause the game instead of ending it, and the reconnect path is covered by automated tests (RST drop, frozen turn clock, both players dropping, stranger rejected, grace expiry).

### What could be improved

- **Reconnect identity is alias-only.** Anyone who knows a dropped player's alias could take their seat during the 60 s window. A better design would issue a random session token in `GAME_START` and require it on reconnect.
- **No automatic client reconnect.** The player must re-run `client.py`. The client could instead retry with exponential backoff and resend `CONNECT` itself.
- **Closing a terminal window usually produces a FIN, not an RST**, so the server logs EOF rather than `ConnectionResetError`. Both are handled the same way, but the logs differ.
- **Single game room.** The server hosts exactly one two-player game. Multiple rooms would need a room table keyed by room ID
- **Grace period limited to active turns.** A drop at the rematch prompt still ends the session.
- **Plaintext transport.** Messages are unencrypted JSON; wrapping the socket with `ssl` would protect aliases and moves on a real network.
- **Roadblocks.** When setting up domains on my local machine I needed to insert bowman.edu on my laptop so 'server.bowman.edu' only resolves inside CML, where AB-R1 is the DNS server, so it can't be used from my laptop. For local testing I ran the client with `-i localhost`, and saved the hostname for CML. Because the client always resolves its `-i` argument through DNS instead of hard-coding an IP, the same code works in both places without changes.
