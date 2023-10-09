While you can load Silly Tavern cards in the game with `load_character`, this guide is for if you want them better adjusted for LlamaTale.

For one thing, if the name is long, you may want to shorten it, because right now you need to
`say full_character_name`
every time you want to speak to them. (The --gui version of the game supports 'key up' for the last prompt, which helps).
I'll add support for 'alias' in an upcoming version.
You may want to add a brief description in an
`"appearance":"   "` tag.
That is what you'll see when you 'look' in a room.
`"gender":" "`,
`"age":" "`,
 and `"occupation":"  "`
are also supported. But occupation doesn't do anything, right now.

Template:
`{"description": "", "appearance": "", "age": "", "race":"", "occupation":"", "name": "", "personality": "", "aliases":[]}`