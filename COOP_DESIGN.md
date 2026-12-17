# Man on the Moon — Online Co-op Design Proposal (Item 25, NOT built)

Status: proposal only. Waiting for Parikshith's approval before building.

## Goal
2–4 players (stretch: 16) share one Moon: shared dust grid, credits, upgrades,
helpers and objectives. Each player has their own astronaut/truck position.

## Recommended architecture: authoritative host + relay (no game server to pay for)
- **Transport:** WebRTC data channels via a free public signalling relay
  (e.g. PeerJS cloud broker) for room codes, falling back to a tiny
  WebSocket relay (Cloudflare Workers / Fly.io free tier) if NAT traversal fails.
- **Authority:** the room host's browser is authoritative for the dust grid,
  credits, shop purchases, helpers and objectives. Guests send inputs
  (move/look/sweep/drive intents at 20 Hz), host simulates and broadcasts
  state deltas. This avoids running/paying for a server and keeps anti-cheat
  "good enough for friends" (host can kick).
- **Dust sync:** the 220×220 grid is the shared truth. Host broadcasts only
  changed cells (index + value, batched every 100 ms, typically <1 KB/s per
  sweeper). Joining players receive the full grid once (~48 KB, compressed).
- **Player sync:** positions/rotations/truck state interpolated at 15–20 Hz;
  remote astronauts reuse the crew model with per-player stripe colours.
- **Shared economy:** credits/storage/upgrades/objectives live on the host;
  purchases are requests the host validates, then broadcasts. Save data stays
  with the host's `motm-save`; guests keep their own settings only.
- **Rooms:** 6-letter room code + shareable link (`?room=ABC123`). Host
  migration is out of scope for v1 (session ends if host leaves; dust/credits
  are already saved on the host).
- **Stretch to 16:** same design; cap helper count per room, lower state rate
  to 12 Hz, grid deltas unchanged. Needs the WebSocket relay for reliability.

## Work estimate
1. Networking layer + room codes + join/leave (1 session)
2. Remote astronaut/truck replication + interpolation (1 session)
3. Host-authoritative grid/economy sync + purchase validation (1 session)
4. Polish: name tags, player list, host kick, reconnect (1 session)

## Risks / decisions needed
- PeerJS free broker vs self-hosted relay (reliability vs zero setup).
- Host-authoritative means the host must stay online; acceptable for friends?
- Should guests keep any personal progression between sessions?

**Approval question:** Shall I build v1 (2–4 players, host-authoritative,
PeerJS room codes) as above?
