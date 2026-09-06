# AI_Notes_wiki
ai general information

# link list

[arena.ai](https://arena.ai/leaderboard)

[Ollama](https://ollama.com)

[openrouter](https://openrouter.ai)

[vLLM](https://vllm.ai/)


# Ollama vas OpenRouter
They solve different problems

## Ollama runs open-source AI models locally on your hardware
Choose Ollama if you want 100% privacy, offline access, and zero token fees
[Ollama](https://ollama.com)

## OpenRouter is a cloud-based API aggregator that routes requests to hundreds of external AI models
Choose OpenRouter if you want immediate access to massive proprietary models (like GPT-4 or Claude 3.5 Sonnet) 
without needing expensive computer hardware
[openrouter](https://openrouter.ai)

### Summary Comparison

| Feature | Ollama | OpenRouter |
| :--- | :--- | :--- |
| **Execution** | Local (Runs on your PC/Server) | Cloud (Runs on remote servers) |
| **Cost Structure** | Free (Pay only for electricity) | Pay-per-token (Varies by model) |
| **Privacy** | High (Data never leaves your machine) | Medium (Data goes to cloud providers) |
| **Hardware Reqs** | High (Requires strong GPU/RAM) | None (Runs on any device) |
| **Model Selection** | Open-source only (Llama 3, Qwen) | Comprehensive (Proprietary + Open-source) |
| **Internet Required** | No (Works entirely offline) | Yes (Always required) |


## vLLM
vLLM is an open-source, high-performance engine designed for running and serving Large Language Models (LLMs) in production environments. 
Developed by researchers at UC Berkeley, its primary goal is to make LLM serving fast, cheap, and highly scalable.
It acts as a backend server that takes an LLM (like Llama, Mistral, or Qwen) and exposes 
it as an API (fully compatible with OpenAI's API format) so your applications can query it.


## ollama vas vllm vas openrouter

| Feature | Ollama 🦙 | vLLM 🚀 | OpenRouter 🌐 |
|---|---|---|---|
| Where it runs | Locally on your machine (Mac, Windows, Linux) | On-prem or Cloud on your own Linux GPU server | In the Cloud (Managed by OpenRouter and third-party providers) |
| Hardware needed | Consumer laptop, Mac Studio, or standard desktop | Powerful dedicated AI GPUs (NVIDIA/AMD) | None. Just an internet connection. |
| Primary Audience | Hobbyists, developers, local privacy enthusiasts | DevOps, AI Engineers building scaled enterprise apps | Startups, indie hackers, multi-model app developers |
| Cost Structure | 100% Free (You only pay your electricity bill) | 100% Free Software (You pay for renting/buying the GPUs) | Pay-as-you-go per token (billed through a single credit pool) |
| Data Privacy | Maximum. No data leaves your machine. | Maximum. Total sovereignty over your data. | External. Sent over the internet to third parties. |
| Model Availability | Open-source models only (Llama, Mistral, Qwen, etc.) | Open-source models only (HuggingFace weights) | Over 500+ models, including proprietary ones (Claude, GPT-4, Gemini) and open-source. |
