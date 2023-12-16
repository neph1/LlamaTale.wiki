1. Start kobold cpp with the model you would like to run.
2. Open `llm_config.yaml` and change the following fields:
* `URL: "http://localhost:5001"` or wherever your server runs (this is default kobold cpp)
* `ENDPOINT: "/api/v1/generate"`
* `BACKEND: "kobold_cpp"`

If you want to change any generation settings, the game will use `DEFAULT_BODY` (and sometimes, still, `GENERATION_BODY`)

When using kobold cpp, I always seem to get better results using the standard prompts: `### Instruction:` and `### Response:\n`