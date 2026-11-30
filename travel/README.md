# Travel

Trip plans and the reusable trip-planning agent.

## Agent and skill
| What | Where | Use |
|---|---|---|
| Skill `trip-planner-th` | `.claude/skills/trip-planner-th/` | Preferences, workflow, pre-trip checklist (money/cards, eSIM, insurance, entry rules), packing list, trip log. Claude Code in this repo loads it automatically. |
| Skill package | `travel/trip-planner-th.skill` | Upload in claude.ai → Settings → Capabilities → Skills (works in the Claude app on Windows and macOS). |
| Agent `trip-planner` | `.claude/agents/trip-planner.md` | Claude Code subagent that runs the whole workflow using the skill. |

## Trips
- [`2026-12-hongkong-macau/`](2026-12-hongkong-macau/) — Macau 26–28 Dec 2026, Hong Kong 29 Dec 2026 – 3 Jan 2027.
- Switzerland, 23–31 Oct 2026 — the picker page lives as a claude.ai artifact ("สวิสเที่ยวไหนดี").
