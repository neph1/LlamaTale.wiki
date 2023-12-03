1. Start the llama.cpp server with the model and settings you would like to use with `server -m ...`
2. Start an 'OAI-like' server interface, ie run `python examples/server/api_like_OAI.py` 
3. Open `llm_config.yaml` in the /tale folder and change the following fields:
* `URL: "http://127.0.0.1:8081"` or wherever you server is running (this is the default llama.cpp)
* `ENDPOINT: "/v1/chat/completions"`
* `BACKEND: "openai"`

The game will be using `OPENAI_BODY` if you want to change any message settings, not `DEFAULT_BODY`

Important: To be able to use json grammar with this setup, you need a llama.cpp version that has this commit: https://github.com/ggerganov/llama.cpp/pull/4294/commits/7870c8292ff524fe412537e15114ab533214ce89 (It was added 231203)
