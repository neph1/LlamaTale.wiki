Rogue skills: HIDE, SEARCH, PICK_LOCK, plus the engine-rolled PERCEPTION (hidden skill, default 10), DODGE, SET_TRAP and DISARM_TRAP (see [Traps](https://github.com/neph1/LlamaTale/wiki/Traps)).

Commands:

- `hide` - Enter the hide stance (1 AP). With observers in the room, the entry is contested against the best perception present. The old "must be alone in the location" rule is gone.
- `unhide` - Reveal yourself again.
- `search` - Active search (1 AP): a perception contest with a +25 searcher bonus against each hidden occupant. Also reveals hidden traps in the room (see [Traps](https://github.com/neph1/LlamaTale/wiki/Traps)).
- `pick_lock <door>` - Pick a locked door with the PICK_LOCK skill.
- `disarm <thing>` - Disarm a revealed trap with the DISARM_TRAP skill.

Relevant spells:

- `cast_rejuvenate` - Replenish action points.
- `cast_hide` - Hide someone (maybe yourself).
- `cast_reveal` - Reveal someone hiding (near-guaranteed, +100 bonus).
- For all spells the format is: spell who (level optional)

### How detection works

Detection is never an LLM decision. Every check is a contested d100 throw by the engine (`tale/stealth.py`): stealth + location concealment vs perception. The margin decides the band:

| margin | band | result |
|---|---|---|
| >= +20 | unnoticed | nothing happens |
| 0..19 | traces | observer gets a grounded hint ("you hear a soft rustling"), stance persists |
| < 0 | detected | stance breaks, everyone sees the hider |

Perception is rolled at defined moments only: when someone enters a location (both directions), when entering the hide stance, on risky actions while hidden (talking -30, casting a non-hide spell -20, a fumbled pick_lock gives the searchers +25), on `search`, and as passive glimpses from adjacent locations (direction-only facts, never identity — hidden movers are never revealed this way).

### Concealment

Each location has a `concealment` tier 0-4, worth +5 per tier on the hider's throw. Set it in the location's JSON (`"concealment": 3`) or live with the wizard command `!set_concealment <location|here> <0-4>`. The Land of Anything generator emits it for generated locations.

NPCs with warrior or ranger-type occupations (guard, hunter, ...) get a perception bonus.

### While hidden

- Every action costs +1 extra AP.
- AP/HP replenishment is blocked while hidden.
- Attacking reveals you, but a first strike from hiding grants a +20 attack bonus.

Being hidden may be janky in some situations. Both because I've missed to take some things into consideration, and in the case of LLM powered NPC's, their reaction to a hidden character may vary, if you choose to interact with them.
