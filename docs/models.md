# Models: Ollama and Hugging Face

Models are set in the [config file](configuration.md). Each agent can use its own model (`llm.models`, keyed by
`supervisor`, `pdf_researcher`, `web_researcher` or `writer`).

- **Ollama**: any tag, including Hugging Face GGUFs: `hf.co/bartowski/Qwen2.5-7B-Instruct-GGUF:Q4_K_M`.
- **Any other local server** (llama.cpp `llama-server`, vLLM, TGI, LM Studio): set `"backend": "openai"` and its
  `base_url` — that serves any Hugging Face model. Same for `embed` (e.g. `BAAI/bge-m3` behind such a server).

Changing the embedding model or the chunk settings re-indexes the library automatically.

Use a 7B+ model for the agents: the tool protocol is plain JSON in the reply, which very small models get wrong.

For models in the Docker setup, see [docker.md](docker.md#models).
