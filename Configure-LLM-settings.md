'Everything' regarding the configuration of the LLM, inference settings, prompts, etc are found in '`llm_config.yaml`' in the root folder of the project.

At the very least you should update `USER_START` and `USER_END` to match your models expected prompt format. For llama2 models, this would usually be '[INST]' and `[/INST]`, although most models seem to accept the default settings.

There are three types of settings sent to the LLM, depending on what it's supposed to do. These have been decided empirically and there might be more optimal ones depending on your model.
`DEFAULT_BODY` is used in most cases. It is always used for OpenAI.
`GENERATION_BODY` is used when creating things, whether it's items, npcs or locations. Since the advent of JSON grammar, this is less relevant, but kept for now.
`ANALYSIS_BODY` is used when the dialogue is analyzed. It's an old setting, and may also be obsolete now.