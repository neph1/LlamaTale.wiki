There are 'weapon skills' for different types of weapons, and randomized rolls, similar to classical rpgs. Not so many factors come into play yet, but there are more textual output prompts which will help the LLM create dynamic commentary of the combat. 'Miss', 'near miss', etc.

Ranged weapons can't be blocked atm, and neither can you block with a ranged weapon.

To attack something, type:

`attack target`

Humanoids and quadrupeds have body parts that can be targeted . There's a higher chance of hitting them, at a 20% accuracy penalty. Format : 

`attack giant rat head`

Combat uses up 'action points'. These will replenish over time (or through spells). If you have no action points, you can't attack. You can defend, but with a penalty.

Some npcs and mobs may be aggressive and attack without being provoked.

### Combat tone and lethality (non-lethal combat)

Stories can set the narrative flavor and whether combat can kill via `story_config.json`:

```json
"combat_type": "non-lethal",
"lethal": false
```

- `combat_type` — a named tone or free text: `non-lethal`, `sparring`, `cartoony`, `historical` (default), `ultra-violent`. The value is passed to the LLM combat prompt together with a per-tone lethality guidance string, so the narration matches the tone. Any other string is used as a custom free-text tone.
- `lethal` — mechanics flag. When `false`, damage floors hp at 1: nobody dies, defeat is narrated as "knocked out and yields" instead of death (death hooks, respawn and savegame `alive` state are untouched). Direct spell damage (e.g. `cast_bolt`) honors the same floor. If `combat_type` is set without `lethal`, lethality defaults to the tone's default (`historical`/`ultra-violent` are lethal, the others are not).

The MCP server exposes this live via `get_combat_config` and `set_combat_type(combat_type, lethal=None)`.

See `stories/nonlethal_arena` for a working non-lethal example.
