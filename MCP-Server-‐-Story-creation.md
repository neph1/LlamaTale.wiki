Maybe you have a regular RP story that you would like to explore in a more structured way. Tell the LLM to convert its locations, characters and setting to a LlamaTale story.
Or you want to engage in world building without having to write the json yourself. Maybe tell the LLM to slip in some surprises it doesn't tell you about.

The MCP Server exposes a number of tools that LLM's and Agents can use to add locations, zones, items and characters to a story, then save it and you can play it like any other story.

You can also load an existing story and continue working on it together with the LLM.

Use the `--mcp` flag to start the game together with the mcp server.

Example:
`python -m stories.prancingllama.story --mcp`

<img width="999" height="646" alt="Screenshot from 2026-10-07 18-54-28" src="https://github.com/user-attachments/assets/52050ebc-f902-448a-84a1-b83da0028575" />


If you're planning on building something with multiple zones, I recommend laying out the zones first, due to the coordinate system, to make sure they get spaced out properly. Then add locations.
As usual, your mileage may vary depending on model used. A small model has no issues chunking out location descriptions or characters, but will probably struggle with spatial awareness when layout out zones.

Notes:
* Due to the current implementation, it will save a new story to the parent folder of LlamaTale. I'll get around to fixing absolute saving paths.
* If you can't connect with the address "127.0.0.1", try "localhost"
* I haven't tried if you can play it meanwhile you're editing it this way.
