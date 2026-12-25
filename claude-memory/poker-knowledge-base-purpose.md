---
name: poker-knowledge-base-purpose
description: "/ws/poker is the user's personal poker knowledge base and coaching log; Claude acts as coach and tracker"
metadata:
  node_type: memory
  type: project
  originSessionId: f0781692-1fb0-4e8a-abd5-f4ae6f1dc944
  modified: 2026-12-06T10:54:42.603Z
---

/ws/poker is the user's personal Texas Hold'em knowledge base. On 2026-12-06 they asked Claude to use it to track everything about their poker: skill level, strategy, how to improve, and to learn about them as a player.

Layout: `hands/YYYYMMDD.md` (hand reviews, some with a LESSON line, 2020-06 to 2022-11), `notes/` (principle.md, heads-up.md, qiansuan.md in Chinese), `strategy/` (per-hand-type notes, e.g. middle_pair.md), `poker-sim/` (JS simulator with config and scenarios).

**Why:** the user wants a persistent coach that remembers their leaks, progress and style across sessions.
**How to apply:** when the user shares a hand or session, add it under `hands/` in their existing format and note leaks or lessons. Keep recurring leaks and goals in a profile or progress file in the repo. Stay consistent with their principles in notes/principle.md. See [[poker-user-profile]].
