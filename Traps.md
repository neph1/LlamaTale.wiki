Traps can be attached to any object — locations, items/containers, doors, exits, even npcs — without subclassing. A trap lives in the object's `story_data["trap"]` as a plain dict, so it survives savegames automatically.

Traps are data: you define them as JSON dicts in `world.json` (a `"trap"` key on an item, location or exit dict, or a `"type": "Trap"` item for a physical, takeable trap), so LLM-driven world building can create them without Python. Malformed traps are rejected at load time, not at trigger time.

See `stories/trap_chest` for a working example.

### Defining a trap

```json
{
  "name": "chest",
  "type": "Boxlike",
  "trap": {
    "level": 3,
    "trigger": "OPEN",
    "effect": "DAMAGE",
    "hidden": true,
    "descr": "A poison needle is hidden in the chest's lock.",
    "llm_hint": "The trap is a wounding prank, not a killer.",
    "effect_hint": "On full effect the needle sinks deep. On partial it only scratches."
  }
}
```

| key | meaning |
|---|---|
| `level` | difficulty 1..10 (clamped); the dodge/disarm throw is `randint(1,100) + skill - level*10` |
| `trigger` | `ENTER` (location), `OPEN` (container/door), `MOVE` (item picked up), `TOUCH` (custom verb). Invalid trigger/object combinations are rejected at load |
| `effect` | one of `DAMAGE`, `RESTRAIN`, `HOBBLE`, `DOOR`, `ALARM`, `SPELL` |
| `effect_params` | effect-specific args, see below |
| `state` | `ARMED` (default), `REVEALED`, `SPRUNG`, `DISARMED` |
| `reset` | if true, the trap re-arms after springing |
| `owner` | the setter's name; the owner never triggers their own trap |
| `hidden` | if true, players need `search` to notice it |
| `descr` | physical description shown when examined after reveal |
| `llm_hint` / `effect_hint` | guidance strings passed to the LLM as `extra_context` when narrating the trap |

### Resolution

When a trap fires, a DODGE skill throw decides the outcome band:

| roll | outcome | result |
|---|---|---|
| > 10 | ESCAPE | clean escape, trap stays armed |
| 1..10 | PARTIAL | reduced effect, trap becomes REVEALED |
| -10..0 | FULL | full effect, trap SPRUNG |
| < -10 | COMPLICATION | full effect plus an LLM-narrated complication |

### Effects

| effect | `effect_params` | result |
|---|---|---|
| `DAMAGE` | — | 1..level damage (half on partial) |
| `RESTRAIN` | `ticks` (default 3) | target can't act; one escape DODGE throw per round |
| `HOBBLE` | — | drains action points |
| `DOOR` | `direction`, `lock` (default true) | slams shut (and locks) doors of the room |
| `ALARM` | `message` | heard in nearby locations; the owner gets a pubsub message |
| `SPELL` | `spell`, `spell_level` | casts `BOLT`/`HEAL`/`REJUVENATE`/`DRAIN`/`HIDE`/`REVEAL` on the target, skipping the usual caster skill/mp checks |

### Player interaction

- `search` — SEARCH skill throw against every hidden armed trap in the room (location, its items, its exits); success reveals the trap and adds its `descr` as an extra description
- `disarm <thing>` — DISARM_TRAP throw; success disarms, failure has a 50% chance of springing the trap at full effect

### MCP tools

`add_trap`, `get_trap`, `remove_trap`, `arm_trap`, `disarm_trap` (zone, location, object) manage traps on the live world.
