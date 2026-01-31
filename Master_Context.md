# PROJECT: Modern Server-Authoritative Mahjong (MVP)

## 1. Core Objective
Build a real-time, 4-player Mahjong game (MVP) where the **Server is Authority** and the **Client is a Dumb Terminal**. 
- **Critical constraint:** Mahjong is INTERRUPT-DRIVEN, not purely turn-based. The server must pause flow to allow interruptions (Pon/Chi/Ron) from non-active players.
- **Tech Stack:** Unity (C#) for Client, Nakama (Go) for Server, Docker for Infrastructure.

## 2. Architecture Constraints (NON-NEGOTIABLE)
1.  **Hidden Information:** The client MUST NEVER receive data about the Wall or Opponent Hands. Arrays must be sanitized (zeroed out) before sending `TABLE_UPDATE`.
2.  **Interrupt State Machine:** The server loop is: `Turn -> Discard -> [PAUSE FOR CLAIM WINDOW] -> Resolve Claim/Next Turn`. 
3.  **Protocol:** Communication via WebSockets using Integer OpCodes (for performance) and JSON payloads (for MVP readability).
4.  **Style:** Modern Minimalist / Architectural. No anime/gacha assets for MVP.

## 3. Directory Structure
/root
  /backend (Nakama server logic in Go)
  /client (Unity Project)
  /shared (Shared logic/constants if possible, or duplicated OpCodes)
  /infrastructure (Docker compose)
