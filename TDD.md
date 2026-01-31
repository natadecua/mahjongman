This is the **Technical Design Document (TDD)**.

I am skipping the PRD. You don't need a product document right now; you need to prove you can handle the **Interrupt State Machine**. If you cannot solve the "Window of Opportunity" (where players B, C, and D can pause the game to claim a tile), you do not have a game.

We are using **Nakama** because it aligns with your self-hosting/Docker background and allows you to run the exact same server logic locally and in production.

---

# TDD: Server-Authoritative Realtime Mahjong

**Version:** 1.0 (MVP Focus)
**Engine:** Unity (Client) + Nakama (Server - Go/Lua)
**Protocol:** WebSocket (OpCodes)

## 1. High-Level Architecture

We strictly enforce **Hidden Information**. The client never knows the contents of:

1. The Wall (remaining tiles).
2. Opponents' Hands.

### The Stack

* **Client:** Unity (C#). Responsible strictly for *rendering* state and sending *intent* (e.g., "I want to discard 5-Pin"). It performs **zero** game logic validation.
* **Server:** Nakama (Go Module recommended for performance/typing, or Lua for speed of iteration).
* **Match Loop:** A continuous loop running on the server that holds the `GameState`.
* **Storage:** Nakama's internal Postgres for user profiles and match history.



---

## 2. The "Interrupt" State Machine (The Hard Part)

Mahjong is not strictly turn-based. It is **Interrupt-Driven**. This is the specific logic flow you must build.

### The Problem

When Player A discards a tile, the turn does not immediately pass to Player B. The server must open a **"Response Window"** to see if anyone wants to claiming the tile (Ron/Pon/Kan/Chi).

### The Server Loop (Pseudocode Logic)

**State A: Turn Active**

1. **Server:** Sends `OP_DRAW` to Player A.
2. **Player A:** Sends `OP_DISCARD` (Tile: 7-Bamboo).
3. **Server:** Validates ownership. Moves 7-Bamboo to "Potentially Discarded" slot.

**State B: The Response Window (The Pause)**

1. **Server Analysis:** Server checks the 7-Bamboo against Player B, C, and D's hands.
* *Can B Chi?* Yes/No.
* *Can C Pon?* Yes/No.
* *Can D Ron?* Yes/No.


2. **Server Event:**
* **If NO ONE can claim:** Server commits discard. Next turn -> Player B.
* **If SOMEONE can claim:** Server enters `STATE_WAITING_FOR_INTERRUPT`.
* Server sends `OP_OPPORTUNITY` to relevant players (e.g., "You can PON this").
* Server starts a strict timer (e.g., 5 seconds).





**State C: Resolution (Priority Handling)**

1. **Inputs:** Players send `OP_ACTION_CLAIM` or `OP_ACTION_SKIP`.
2. **Priority Check:** If multiple players claim, Server resolves via Mahjong rules:
* **Ron (Win)** > **Pon/Kan** > **Chi**.
* *Head Bump Rule:* If two players RON, the one closest to the discarder (counter-clockwise) wins (unless you support Double Ron).


3. **Commit:** Server broadcasts `OP_RESULT`. The turn moves to the claimer.

---

## 3. API Contract (OpCodes)

Don't use bulky JSON for everything. Use integer OpCodes for speed, but JSON payloads for readability during the MVP phase.

### Client -> Server (Intents)

| OpCode | Name | Payload Example | Notes |
| --- | --- | --- | --- |
| `101` | `DISCARD` | `{ "tile_id": 24 }` | User attempts to discard index 24. |
| `102` | `DECLARE` | `{ "type": "PON" }` | User wants to claim the active discard. |
| `103` | `SKIP` | `{}` | User passes on the claim opportunity. |
| `104` | `RIICHI` | `{}` | User declares Ready Hand (bets 1000 pts). |

### Server -> Client (State Updates)

| OpCode | Name | Payload Example | Notes |
| --- | --- | --- | --- |
| `201` | `HAND_UPDATE` | `{ "hand": [1, 5, 9...], "tsumo": 12 }` | **Sent ONLY to the specific player.** |
| `202` | `TABLE_UPDATE` | `{ "discards": [...], "turn": "p3" }` | Broadcast to ALL. |
| `203` | `OPPORTUNITY` | `{ "actions": ["PON", "SKIP"], "timer": 5 }` | **Sent ONLY to the claimer.** |
| `204` | `GAME_END` | `{ "winner": "p2", "yaku": [...] }` | Final scoring summary. |

---

## 4. Data Structures (The Schema)

This is how you store the game in memory on the Server (Golang Struct).

```go
type MatchState struct {
    Wall         []int     // The randomized deck (HIDDEN)
    DeadWall     []int     // Dora indicators, etc.
    
    Players      map[string]*PlayerState
    TurnIndex    int       // 0-3
    
    // The Critical "Interrupt" Context
    LastDiscard  int       // The tile ID currently "floating"
    Discarder    int       // Who threw it
    
    // Response Tracking
    PendingActions map[string]string // e.g. "p2": "WAITING", "p3": "SKIP"
    ActionTimer    int64   // Timestamp when priority window closes
}

type PlayerState struct {
    Hand         []int     // List of Tile IDs
    Discards     []int     // River
    Melds        []Meld    // Open sets (Pon/Chi)
    Score        int
    IsRiichi     bool
    Connection   *nk.Presence
}

```

---

## 5. Security & Anti-Cheat

Since you are a CPE student, you know that "Client-side trust" is the enemy.

1. **Tile Sanitization:** When the server broadcasts `TABLE_UPDATE`, it must **zero out** the hand arrays of opponents before sending the JSON to Player A. Player A's client should literally receive `[0, 0, 0, 0...]` for Player B's hand.
2. **Timestamp Validation:** Ignore any `DISCARD` packet that comes *before* the server has officially transitioned to that player's turn.
3. **Bot Detection (Later):** Log the delta (time) between `OP_DRAW` and `OP_DISCARD`. If a player consistently discards in <50ms for 20 turns, flag them.

---

## 6. Development Roadmap (The "Self-Hosted" Path)

This is your immediate action plan.

**Step 1: The Local Environment (Day 1-2)**

* Install Docker Desktop.
* Pull the official Nakama image (`docker pull heroiclabs/nakama`).
* Spin up `docker-compose.yml` with Nakama + CockroachDB (or Postgres).
* Verify you can access the Nakama Console at `localhost:7351`.

**Step 2: The Logic Core (Day 3-7)**

* Write a pure Go (or C#) function `CalculateHandScore(tiles [])` that returns Yaku and Han.
* **Do not** write this inside Unity. Write it as a standalone console app first. If the math doesn't work here, the game won't work.

**Step 3: The "Interrupt" Prototype (Day 8-14)**

* Build the Server Loop in Nakama.
* Create a "Headless Client" (a simple script, not a GUI) that connects 4 times and simulates a game.
* Log the output. Verify that when Client 1 discards, Client 2 gets an `OPPORTUNITY` packet.

**Step 4: Unity Integration (Day 15+)**

* Now, and only now, do you open Unity.
* Connect the UI buttons to the OpCodes defined above.

---

### What I can do for you next:

1. **Generate the `docker-compose.yml**` file to get your local Nakama server running instantly.
2. **Write the Go struct** for the Tile/Mahjong logic so you don't have to start from zero.
3. **Create a Unity C# script** that handles the WebSocket connection and parses the `OP_OPPORTUNITY` packet.

Which one helps you start coding *today*?
