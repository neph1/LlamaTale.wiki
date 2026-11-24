You can!

Some python skills are required to make a story with a plot and progress. To find some examples, check:

The original 'Tale' story 'zed_is_me', in the stories folder. It has a number of steps to complete before the story is finished.

'prancingllama', by myself. Not really a story, but it has a number of 'quests' you can complete and npcs to interact with.

'beats_test' shows the current beat-based story progression (see below).

All have examples of how you can 'script' things together.


### Story beats (plot progression)

Story progress is driven by **beats**, defined in the `beats` list of `story_config.json`. Each beat has:

- `id` — unique name, used to activate it manually
- `description` — text added to the LLM context while the beat is active (completed beats are kept as "past" context)
- `goals` — optional list of code-verifiable goals that complete the beat automatically. Known types: `quest_complete`, `interact`, `kill`, each with a `target` (quest name, or npc name/title). `match` is `"all"` (default) or `"any"` over the goals
- `on_start` / `on_end` / `on_fail` — optional lists of boundary effects that run once when the beat changes status (see below)

```json
"beats": [
    {
        "id": "arrival",
        "description": "The investigators arrive at the boarding house.",
        "goals": [{"type": "interact", "target": "Mrs. Corbin"}],
        "on_start": [{"effect": "set_goal", "npc": "Mrs. Corbin", "goal": "avoid all questions about the cellar"}]
    },
    {
        "id": "suspicion",
        "description": "The landlady's story does not add up.",
        "goals": [{"type": "quest_complete", "target": "the cellar secret"}],
        "on_end": [{"effect": "add_item", "item": "torn diary page", "to": "player"}]
    }
]
```

Goals are satisfied by typed world events (quest completed, dialogue with an npc, npc killed) published on the `story-events` pubsub topic — the LLM never decides whether a beat is done. When the active beat's goals match, it completes and the next locked beat activates automatically (cascading).

Beats without goals don't complete on their own; advance them manually with the wizard command `!set_beat <beat id> [description]` or the MCP `set_beat` tool. There is no time-based progress anymore.

See `stories/beats_test` for a complete working example (`story_config.json` + `smoke_test.txt`).

#### Beat boundary effects

`on_start` / `on_end` / `on_fail` take lists of effect dicts with an `effect` key. Built-in effects:

| effect | args | does |
|---|---|---|
| `add_item` | `item`, `to` (player/npc/location) | gives a catalogue item (or ad-hoc item) to someone |
| `remove_item` | `item`, `from` | removes an item from someone |
| `spawn_npc` | `npc`, `at` | spawns a catalogue creature in a location |
| `move_npc` | `npc`, `to` | moves an npc to a location |
| `remove_npc` | `npc` | removes an npc from the world |
| `set_goal` | `npc`, `goal` | sets an npc's goal (LLM behavior hint) |
| `set_description` | `location`, `description` | sets a fixed location description |

Unknown effect names are rejected at load, so the JSON vocabulary stays closed. Code-defined stories can add their own with `@scenario.register_effect("my_effect")` — the handler is called as `handler(ctx, args)` with the `EffectRunner` as `ctx`.


### Images for avatars

If you would like to make avatars for the NPCs, place the images in a `resources` folder inside the story folder. Name each file the same as the npc, but in lower case letters, and replace ' ' with '_'.
Then define `custom_resources = True` in the story_config


### Day and night cycle

All stories extending JsonStory have the option of day and night cycles.
Set day_night = true in the StoryConfig
The story will now have self.day_cycle object which can have observers (listeners) for when the time of day changes (dawn, day, dusk, night, midnight)


### Custom items and wearables

You can define items and wearables in the `catalogue` object in `world.json`. See how other items are defined in the `items` folder.