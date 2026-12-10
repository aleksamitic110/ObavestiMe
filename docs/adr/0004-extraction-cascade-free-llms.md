# 0004 — Extraction cascade: rules → CLASSLA → free LLMs via LiteLLM

**Status:** Accepted (2026-12-10)

## Context
Announcements are semi-structured Serbian text in Cyrillic or Latin script. Street names appear in grammatical cases, house-number ranges are written in many ways, and dates are relative ("sutra"). The research questions require comparing rules, NLP and LLM extraction. The LLM should cost nothing; local models are optional.

## Decision
The pipeline is: source parser → regex/rules → CLASSLA lemmatization and NER → LLM. The LLM runs only when confidence is below a threshold, or for every document in evaluation mode. Then merge and validate.
- **LLM access:** all calls go through LiteLLM, so providers can be swapped in config: Gemini Flash (AI Studio free tier), Groq, OpenRouter `:free` models, Cloudflare Workers AI, NVIDIA NIM, and optionally Ollama.
- **Output handling:** output must match the pydantic/JSON schema. Invalid output is retried once, then marked `unverified`.
- **Caching:** results are cached by `(content_hash, model, prompt_version)`.
- **Privacy:** only public announcement text is ever sent to an LLM.

## Consequences
- **Good:** the cheap, deterministic path handles most documents, and quota is spent only on hard cases. Evaluation is a fair comparison because every method runs on the same replayed raw documents.
- **Risk:** free-tier quotas and models change. Mitigated by keeping at least two providers configured and by the cache.
