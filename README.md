<div align="center">

# Awesome Craft AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source, self-hostable AI runtimes, servers, Hugging Face libraries, related infrastructure and selected AI applications.

![Tools](https://img.shields.io/badge/tools-45-6366f1?style=for-the-badge)
[![Categories](https://img.shields.io/badge/categories-9-0ea5e9?style=for-the-badge)](#contents)
[![Combined stars](https://img.shields.io/badge/combined_stars-2.04M-f59e0b?style=for-the-badge&logo=github)](#-leaderboard)
[![Stars](https://img.shields.io/github/stars/EdisonTKPcom/Awesome-Craft-AI?style=for-the-badge&color=22c55e)](https://github.com/EdisonTKPcom/Awesome-Craft-AI/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/EdisonTKPcom/Awesome-Craft-AI?style=for-the-badge&color=ec4899)](https://github.com/EdisonTKPcom/Awesome-Craft-AI/commits/main)

</div>

A runtime or API shape is not the same thing as a hosted SaaS product. These tools can expose interfaces that look similar to vendor APIs, but they do not reproduce a provider's models, moderation, tooling or terms. Tool licences and model licences are separate: permission to run a server does not grant commercial use of a given weight file. A broader catalogue of chat apps, coding agents, workflow tools and image UIs lives in Awesome Craft Agents. Selected self-hostable chat, agent, video, finance and investigation tools are also listed here. Official Hugging Face libraries, servers, JavaScript clients and courses are in the Hugging Face section; Text Generation Inference stays under inference runtimes.

## Contents

- [Dashboard](#dashboard)
- [Inference runtimes and servers](#inference-runtimes-and-servers)
- [Speech](#speech)
- [RAG and app platforms](#rag-and-app-platforms)
- [Vector search](#vector-search)
- [Hugging Face](#hugging-face)
- [Chat and agents](#chat-and-agents)
- [Video generation](#video-generation)
- [Finance](#finance)
- [Investigation](#investigation)
- [Related lists](#related-lists)
- [Star history](#star-history)

## Dashboard

<style>
.ev-fact{border-bottom:3px solid #0f172a;padding-bottom:1px}
.ev-goal{border-bottom:3px dashed #0f172a;padding-bottom:1px}
.ev-est{border-bottom:3px dotted #0f172a;padding-bottom:1px}
</style>

<table>
<tr>
<td align="center"><h2><span class="ev-fact">45</span></h2>listed projects</td>
<td align="center"><h2><span class="ev-fact">9</span></h2>categories</td>
<td align="center"><h2><span class="ev-est">2.04M</span></h2>combined GitHub stars</td>
<td align="center"><h2><span class="ev-est">305.4k</span></h2>combined forks</td>
<td align="center"><h2><span class="ev-est">40/45</span></h2>pushed in the last 30 days</td>
<td align="center"><h2><span class="ev-fact">8</span></h2>languages</td>
</tr>
</table>

**Evidence tags**

<table>
<tr><th>Tag</th><th>Style</th><th>Meaning</th></tr>
<tr><td><span class="ev-fact">FACT</span></td><td>solid underline</td><td>A measured figure, with the source named.</td></tr>
<tr><td><span class="ev-goal">GOAL</span></td><td>dashed underline</td><td>A stated roadmap, price, ship date or plan, not a result.</td></tr>
<tr><td><span class="ev-est">ESTIMATE</span></td><td>dotted underline</td><td>A sum or count we computed from the facts.</td></tr>
</table>

This snapshot's dashboard has no GOAL figures. None of the dashboard numbers come from project roadmaps.

**Sources and method**

- Star counts, fork counts, licences and archived flags for GitHub repositories are <span class="ev-fact">FACT</span> values from each project's public GitHub repository page on 2026-11-16. The unauthenticated GitHub REST API was rate-limited on the machine that built this snapshot, so those pages were used instead of `GET /repos`. Live shields.io star, fork and licence badges were used as a cross-check; shields.io reports abbreviated totals, so the exact integers came from the repository pages.
- Last-push dates for GitHub repositories are <span class="ev-fact">FACT</span> values from each repository's commits Atom feed on 2026-11-16. Existence of every GitHub URL was checked with `git ls-remote`.
- Primary languages are <span class="ev-fact">FACT</span> values from the shields.io GitHub linguist language badge on 2026-11-16. Repositories with no detectable language are omitted from the language count.
- Combined stars (<span class="ev-est">2.04M</span>) and combined forks (<span class="ev-est">305.4k</span>) are <span class="ev-est">ESTIMATE</span>s: the arithmetic sum of those per-repository FACT counts, with no weighting and no unique-user deduplication. A person who stars two projects is counted twice. The totals cover all 45 listed repositories.
- Pushed in the last 30 days (<span class="ev-est">40/45</span>) is an <span class="ev-est">ESTIMATE</span>: the number of listed entries whose FACT last-push date is on or after 2026-10-17. The denominator is the number of entries for which a date was counted.
- Language and category counts, and the licence badges, are <span class="ev-est">ESTIMATE</span>s of FACT fields. Star badges next to each entry update live and may differ from this snapshot.

### 🏆 Leaderboard

Star counts in this table are FACT values from the snapshot. The bars are only a visual scale.

<table>
<tr><th>Rank</th><th>Project</th><th>Kind</th><th align="right">Stars</th><th></th></tr>
<tr><td align="center">🥇</td><td><b>Ollama</b></td><td>Local model runner</td><td align="right"><span class="ev-fact">187.1k</span></td><td><code>████████████████████</code></td></tr>
<tr><td align="center">🥈</td><td><b>Transformers</b></td><td>Model library</td><td align="right"><span class="ev-fact">169.0k</span></td><td><code>██████████████████</code></td></tr>
<tr><td align="center">🥉</td><td><b>Dify</b></td><td>LLM app platform</td><td align="right"><span class="ev-fact">161.2k</span></td><td><code>█████████████████</code></td></tr>
<tr><td align="center">4</td><td><b>MoneyPrinterTurbo</b></td><td>Short-video generator</td><td align="right"><span class="ev-fact">143.8k</span></td><td><code>███████████████</code></td></tr>
<tr><td align="center">5</td><td><b>llama.cpp</b></td><td>Inference engine</td><td align="right"><span class="ev-fact">135.2k</span></td><td><code>██████████████</code></td></tr>
<tr><td align="center">6</td><td><b>TradingAgents</b></td><td>Multi-agent trading</td><td align="right"><span class="ev-fact">122.7k</span></td><td><code>█████████████</code></td></tr>
<tr><td align="center">7</td><td><b>Agent Skills</b></td><td>Agent skills</td><td align="right"><span class="ev-fact">118.0k</span></td><td><code>█████████████</code></td></tr>
<tr><td align="center">8</td><td><b>vLLM</b></td><td>GPU serving</td><td align="right"><span class="ev-fact">97.0k</span></td><td><code>██████████</code></td></tr>
<tr><td align="center">9</td><td><b>RAGFlow</b></td><td>RAG platform</td><td align="right"><span class="ev-fact">94.2k</span></td><td><code>██████████</code></td></tr>
<tr><td align="center">10</td><td><b>HyperFrames</b></td><td>Video framework</td><td align="right"><span class="ev-fact">84.8k</span></td><td><code>█████████</code></td></tr>
</table>


### Stars by category

These category totals are ESTIMATE sums of the per-repository FACT star counts.

```mermaid
pie showData
    title Combined GitHub stars by category
    "Inference runtimes and servers" : 575348
    "Speech" : 109088
    "RAG and app platforms" : 255438
    "Vector search" : 35579
    "Hugging Face" : 483602
    "Chat and agents" : 187162
    "Video generation" : 228633
    "Finance" : 156603
    "Investigation" : 10194
```

### Licences

![Apache-2.0](https://img.shields.io/badge/Apache--2.0-30-64748b?style=flat-square) ![MIT](https://img.shields.io/badge/MIT-11-64748b?style=flat-square) ![Custom](https://img.shields.io/badge/Custom-3-64748b?style=flat-square) ![AGPL-3.0](https://img.shields.io/badge/AGPL--3.0-1-64748b?style=flat-square)

These badge counts are ESTIMATE tallies of the SPDX identifier GitHub returned for each repository. "Custom" or "None" means GitHub could not match a standard SPDX licence, often because of extra terms or an undeclared licence. Read the project licence before you use it commercially.

## Inference runtimes and servers

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - A C and C++ engine for running GGUF language models on CPU, Metal, CUDA, Vulkan and other backends, with a command-line interface and an HTTP server. ![Stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=flat-square&label=%E2%AD%90)
- [llamafile](https://github.com/mozilla-ai/llamafile) - Packs a llama.cpp runtime and a model into a single executable. Confirm the licence of any bundled model separately. ![Stars](https://img.shields.io/github/stars/mozilla-ai/llamafile?style=flat-square&label=%E2%AD%90)
- [LocalAI](https://github.com/mudler/LocalAI) - A self-hosted, OpenAI-compatible API gateway that can sit in front of several model backends. Compatibility is at the API-shape level and depends on the backend you configure. ![Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=flat-square&label=%E2%AD%90)
- [MLX](https://github.com/ml-explore/mlx) - Apple's array framework for machine learning on Apple silicon, often used with mlx-lm to run language models locally on Macs. This is an Apple-silicon toolkit, not a cross-vendor serving stack. ![Stars](https://img.shields.io/github/stars/ml-explore/mlx?style=flat-square&label=%E2%AD%90)
- [Ollama](https://github.com/ollama/ollama) - A local model runner and model library with a CLI and an HTTP API, including OpenAI-compatible endpoints. The ollama/ollama repository is MIT; confirm the licence of any separately distributed desktop application. ![Stars](https://img.shields.io/github/stars/ollama/ollama?style=flat-square&label=%E2%AD%90)
- [SGLang](https://github.com/sgl-project/sglang) - A serving engine aimed at structured output and efficient multi-turn workloads, in the same broad class as vLLM. ![Stars](https://img.shields.io/github/stars/sgl-project/sglang?style=flat-square&label=%E2%AD%90)
- [Text Generation Inference](https://github.com/huggingface/text-generation-inference) - Hugging Face's model-serving server. It was distributed under a more restrictive licence for a period beginning in 2023 and later returned to Apache-2.0; confirm the tag you deploy The GitHub repository is archived in this snapshot.. ![Stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=flat-square&label=%E2%AD%90)
- [vLLM](https://github.com/vllm-project/vllm) - A high-throughput GPU inference and serving engine with an OpenAI-compatible server, using techniques such as paged attention and continuous batching. ![Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=flat-square&label=%E2%AD%90)

## Speech

- [Piper](https://github.com/rhasspy/piper) - A local neural text-to-speech system designed for offline and embedded use. Voice packs have their own licences The GitHub repository is archived in this snapshot.. ![Stars](https://img.shields.io/github/stars/rhasspy/piper?style=flat-square&label=%E2%AD%90)
- [VoxCPM](https://github.com/OpenBMB/VoxCPM) - A tokenizer-free text-to-speech system that generates continuous speech with an end-to-end diffusion autoregressive architecture. The project releases weights and code under Apache-2.0. ![Stars](https://img.shields.io/github/stars/OpenBMB/VoxCPM?style=flat-square&label=%E2%AD%90)
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - A C and C++ port of OpenAI Whisper models for local transcription. The original Whisper model terms are separate from this runtime. ![Stars](https://img.shields.io/github/stars/ggml-org/whisper.cpp?style=flat-square&label=%E2%AD%90)

## RAG and app platforms

- [Dify](https://github.com/langgenius/dify) - A self-hostable LLM application platform. The repository uses a modified Apache-2.0 licence: operating a multi-tenant service requires a commercial licence from the producer, and the frontend logo may not be removed. Treat this as source-available with extra conditions. ![Stars](https://img.shields.io/github/stars/langgenius/dify?style=flat-square&label=%E2%AD%90)
- [RAGFlow](https://github.com/infiniflow/ragflow) - A self-hostable retrieval-augmented generation engine and UI for building document-aware assistants. ![Stars](https://img.shields.io/github/stars/infiniflow/ragflow?style=flat-square&label=%E2%AD%90)

## Vector search

- [Qdrant](https://github.com/qdrant/qdrant) - A vector database you can self-host for embeddings and similarity search. This is infrastructure for RAG and related apps, not a complete chat product. ![Stars](https://img.shields.io/github/stars/qdrant/qdrant?style=flat-square&label=%E2%AD%90)

## Hugging Face

- [Accelerate](https://github.com/huggingface/accelerate) - A library for launching and training PyTorch models on one or many devices, with mixed precision and distributed backends. ![Stars](https://img.shields.io/github/stars/huggingface/accelerate?style=flat-square&label=%E2%AD%90)
- [Agents Course](https://github.com/huggingface/agents-course) - Hugging Face's free course on building agents, with notebooks and materials. ![Stars](https://img.shields.io/github/stars/huggingface/agents-course?style=flat-square&label=%E2%AD%90)
- [Candle](https://github.com/huggingface/candle) - A minimalist machine learning framework written in Rust. ![Stars](https://img.shields.io/github/stars/huggingface/candle?style=flat-square&label=%E2%AD%90)
- [Chat UI](https://github.com/huggingface/chat-ui) - The open-source web UI that powers HuggingChat, which you can self-host. ![Stars](https://img.shields.io/github/stars/huggingface/chat-ui?style=flat-square&label=%E2%AD%90)
- [Datasets](https://github.com/huggingface/datasets) - A library for loading, processing and sharing machine learning datasets from the Hugging Face Hub. ![Stars](https://img.shields.io/github/stars/huggingface/datasets?style=flat-square&label=%E2%AD%90)
- [Datatrove](https://github.com/huggingface/datatrove) - A library of reusable pipeline blocks for large-scale dataset processing. ![Stars](https://img.shields.io/github/stars/huggingface/datatrove?style=flat-square&label=%E2%AD%90)
- [Diffusers](https://github.com/huggingface/diffusers) - A library of state-of-the-art diffusion models for image, video and audio generation in PyTorch. Model licences are separate from the library. ![Stars](https://img.shields.io/github/stars/huggingface/diffusers?style=flat-square&label=%E2%AD%90)
- [Gradio](https://github.com/gradio-app/gradio) - A Python library for building machine learning web apps and demos. The repository is maintained under the gradio-app organisation. ![Stars](https://img.shields.io/github/stars/gradio-app/gradio?style=flat-square&label=%E2%AD%90)
- [Hugging Face Course](https://github.com/huggingface/course) - The official Hugging Face course on Transformers and the Hub. ![Stars](https://img.shields.io/github/stars/huggingface/course?style=flat-square&label=%E2%AD%90)
- [Hugging Face Hub](https://github.com/huggingface/huggingface_hub) - The official Python client and CLI for the Hugging Face Hub. ![Stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=flat-square&label=%E2%AD%90)
- [Hugging Face.js](https://github.com/huggingface/huggingface.js) - Official JavaScript and TypeScript clients for the Hugging Face Hub and inference APIs. ![Stars](https://img.shields.io/github/stars/huggingface/huggingface.js?style=flat-square&label=%E2%AD%90)
- [LightEval](https://github.com/huggingface/lighteval) - A toolkit for evaluating language models across multiple backends. ![Stars](https://img.shields.io/github/stars/huggingface/lighteval?style=flat-square&label=%E2%AD%90)
- [Optimum](https://github.com/huggingface/optimum) - Hardware-acceleration tooling for Transformers, Diffusers and related libraries, including ONNX Runtime and Intel backends. ![Stars](https://img.shields.io/github/stars/huggingface/optimum?style=flat-square&label=%E2%AD%90)
- [PEFT](https://github.com/huggingface/peft) - Parameter-efficient fine-tuning methods such as LoRA for Transformers and diffusion models. ![Stars](https://img.shields.io/github/stars/huggingface/peft?style=flat-square&label=%E2%AD%90)
- [Safetensors](https://github.com/safetensors/safetensors) - A simple, safer format and library for storing tensors, from Hugging Face. The repository moved to safetensors/safetensors. ![Stars](https://img.shields.io/github/stars/safetensors/safetensors?style=flat-square&label=%E2%AD%90)
- [Smol Course](https://github.com/huggingface/smol-course) - A course on aligning and fine-tuning small language models. ![Stars](https://img.shields.io/github/stars/huggingface/smol-course?style=flat-square&label=%E2%AD%90)
- [Smolagents](https://github.com/huggingface/smolagents) - A small library for building agents that write and run code as their actions. ![Stars](https://img.shields.io/github/stars/huggingface/smolagents?style=flat-square&label=%E2%AD%90)
- [Text Embeddings Inference](https://github.com/huggingface/text-embeddings-inference) - A high-performance server for text embedding models, from Hugging Face. ![Stars](https://img.shields.io/github/stars/huggingface/text-embeddings-inference?style=flat-square&label=%E2%AD%90)
- [Tokenizers](https://github.com/huggingface/tokenizers) - Fast tokenizers, implemented in Rust with Python bindings, used by Transformers. ![Stars](https://img.shields.io/github/stars/huggingface/tokenizers?style=flat-square&label=%E2%AD%90)
- [Transformers](https://github.com/huggingface/transformers) - The model-definition library for thousands of pretrained text, vision, audio and multimodal models. Model licences are separate from the library. ![Stars](https://img.shields.io/github/stars/huggingface/transformers?style=flat-square&label=%E2%AD%90)
- [Transformers.js](https://github.com/huggingface/transformers.js) - Run Hugging Face Transformers models directly in the browser or in Node.js, with no Python server. ![Stars](https://img.shields.io/github/stars/huggingface/transformers.js?style=flat-square&label=%E2%AD%90)
- [TRL](https://github.com/huggingface/trl) - Train transformer language models with reinforcement learning and related post-training methods. ![Stars](https://img.shields.io/github/stars/huggingface/trl?style=flat-square&label=%E2%AD%90)

## Chat and agents

- [Agent Skills](https://github.com/addyosmani/agent-skills) - Engineering skills and slash commands that encode development workflows, quality gates and practices for AI coding agents. ![Stars](https://img.shields.io/github/stars/addyosmani/agent-skills?style=flat-square&label=%E2%AD%90)
- [Agentic Inbox](https://github.com/cloudflare/agentic-inbox) - A self-hosted email client with an AI agent, running on Cloudflare Workers, that can read a mailbox, search conversations and draft replies. This snapshot last saw a push on 2026-04-17. ![Stars](https://img.shields.io/github/stars/cloudflare/agentic-inbox?style=flat-square&label=%E2%AD%90)
- [LibreChat](https://github.com/LibreChat-AI/LibreChat) - A self-hosted AI chat platform that unifies major AI providers in one interface, with agents, MCP support, artifacts, a code interpreter and multi-user authentication. The repository moved to LibreChat-AI/LibreChat. ![Stars](https://img.shields.io/github/stars/LibreChat-AI/LibreChat?style=flat-square&label=%E2%AD%90)
- [Nango](https://github.com/NangoHQ/nango) - A platform for building agent integrations, with prebuilt tools across many APIs, managed authentication and a proxy for authenticated requests. GitHub reports no standard SPDX licence: the repository uses Elastic License 2.0, which restricts offering the software as a hosted or managed service, so read it before you use it commercially. ![Stars](https://img.shields.io/github/stars/NangoHQ/nango?style=flat-square&label=%E2%AD%90)

## Video generation

- [HyperFrames](https://github.com/heygen-com/hyperframes) - A framework for turning HTML, CSS, media and seekable animations into deterministic MP4 videos, usable from a CLI or from coding agents. ![Stars](https://img.shields.io/github/stars/heygen-com/hyperframes?style=flat-square&label=%E2%AD%90)
- [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) - An AI short-video generator that takes a topic or keyword and produces a script, footage, subtitles, background music and a finished HD video. ![Stars](https://img.shields.io/github/stars/harry0703/MoneyPrinterTurbo?style=flat-square&label=%E2%AD%90)

## Finance

- [Fincept Terminal](https://github.com/Fincept-Corporation/FinceptTerminal) - A native C++20 desktop terminal for financial research, with a Qt6 UI and embedded Python analytics. This repository is the free AGPL-3.0 edition; a separate closed-source Enterprise edition exists. ![Stars](https://img.shields.io/github/stars/Fincept-Corporation/FinceptTerminal?style=flat-square&label=%E2%AD%90)
- [TradingAgents](https://github.com/TauricResearch/TradingAgents) - A multi-agent LLM financial trading framework that assigns specialized roles such as fundamental, sentiment and technical analysts, a trader and a risk team. The project is designed for research purposes. ![Stars](https://img.shields.io/github/stars/TauricResearch/TradingAgents?style=flat-square&label=%E2%AD%90)

## Investigation

- [Flowsint](https://github.com/reconurge/flowsint) - A graph-based OSINT investigation tool for exploring relationships between entities through a visual graph and automated enrichers. ![Stars](https://img.shields.io/github/stars/reconurge/flowsint?style=flat-square&label=%E2%AD%90)

## Related lists

Other lists in the Awesome Craft series:

- [Awesome Craft](https://github.com/EdisonTKPcom/Awesome-Craft) - A curated list of open-source, self-hostable alternatives to popular SaaS tools.
- [Awesome Craft 3DPrinting](https://github.com/EdisonTKPcom/Awesome-Craft-3DPrinting) - A curated list of open-source 3D printing tools, including slicers, firmware, printer hosts, CAD and model tools, mesh repair, printer designs, resin tools and AI print-failure detection.
- [Awesome Craft Agents](https://github.com/EdisonTKPcom/Awesome-Craft-Agents) - A curated list of open-source chat apps, coding agents, self-hosted agent bots, workflow automation and image-generation UIs.
- [Awesome Craft AWS](https://github.com/EdisonTKPcom/Awesome-Craft-AWS) - A curated list of open-source tools for Amazon Web Services, including official SDKs and CLIs, infrastructure as code, local emulators, EKS and container tools, serverless frameworks, AI tooling, cost and FinOps utilities, security posture tools and learning material.
- [Awesome Craft Bitcoin](https://github.com/EdisonTKPcom/Awesome-Craft-Bitcoin) - A curated list of open-source Bitcoin full nodes, Lightning implementations, wallets, libraries, explorers, hardware-wallet firmware and self-hosted node operating systems.
- [Awesome Craft BSC](https://github.com/EdisonTKPcom/Awesome-Craft-BSC) - A curated list of verified open-source clients, SDKs, dev tools and protocol code for BNB Smart Chain and opBNB.
- [Awesome Craft Canva](https://github.com/EdisonTKPcom/Awesome-Craft-Canva) - A curated list of open-source tools in the Canva ecosystem, including official Apps SDK and Connect API starter kits, Canva CLI and n8n tooling, agent skills and MCP clients, community Connect API integrations, and open-source design editors, canvas libraries and programmatic graphics tools.
- [Awesome Craft Creative](https://github.com/EdisonTKPcom/Awesome-Craft-Creative) - A curated list of open-source creative apps, including the storytold Craft App Suite and tools for photo, video, animation, 3D, audio and design.
- [Awesome Craft CUDA](https://github.com/EdisonTKPcom/Awesome-Craft-CUDA) - A curated list of open-source CUDA learning material, kernel libraries, tooling and portability projects.
- [Awesome Craft DeepSeek](https://github.com/EdisonTKPcom/Awesome-Craft-DeepSeek) - A curated list of official DeepSeek repositories and open-source harnesses, serving engines, eval tools and fine-tuning stacks that work with DeepSeek models.
- [Awesome Craft DevOps](https://github.com/EdisonTKPcom/Awesome-Craft-DevOps) - A curated list of open-source, self-hostable alternatives to popular DevOps and hosting SaaS tools.
- [Awesome Craft DNA](https://github.com/EdisonTKPcom/Awesome-Craft-DNA) - A curated list of open-source tools for DNA, genomics and synthetic biology.
- [Awesome Craft Ethereum](https://github.com/EdisonTKPcom/Awesome-Craft-Ethereum) - A curated list of verified open-source Ethereum clients, SDKs, dev frameworks, wallets and security tools.
- [Awesome Craft EV](https://github.com/EdisonTKPcom/Awesome-Craft-EV) - A curated list of open-source software and hardware for electric vehicles and charging.
- [Awesome Craft GCP](https://github.com/EdisonTKPcom/Awesome-Craft-GCP) - A curated list of open-source tools for Google Cloud, including official client libraries, Terraform and Pulumi providers, the Cloud Foundation Toolkit, GKE and container tools, local emulators, Functions Framework and Cloud Run samples, data and BigQuery tools, Vertex AI and MCP tooling, security and FinOps utilities and learning material.
- [Awesome Craft Hardware](https://github.com/EdisonTKPcom/Awesome-Craft-Hardware) - A curated list of open-source tools for PCB, FPGA, ASIC and chip design.
- [Awesome Craft Hyperliquid](https://github.com/EdisonTKPcom/Awesome-Craft-Hyperliquid) - A curated list of verified open-source SDKs, node tools, analytics and community libraries for the Hyperliquid ecosystem.
- [Awesome Craft Jarvis](https://github.com/EdisonTKPcom/Awesome-Craft-Jarvis) - A curated list of open-source tools to run a personal JARVIS-style AI assistant locally, including dashboards, agent runtimes, voice, MCP connections and memory.
- [Awesome Craft Malaysia](https://github.com/EdisonTKPcom/Awesome-Craft-Malaysia) - A curated list of open-source tools useful to Malaysian SMEs, with verified MyInvois support called out separately.
- [Awesome Craft Mars](https://github.com/EdisonTKPcom/Awesome-Craft-Mars) - A curated list of open-source tools and open data for Mars missions and settlement planning.
- [Awesome Craft Neuro](https://github.com/EdisonTKPcom/Awesome-Craft-Neuro) - A curated list of open-source tools for brain-computer interfaces, electrophysiology and neurotechnology.
- [Awesome Craft Robotics](https://github.com/EdisonTKPcom/Awesome-Craft-Robotics) - A curated list of open-source robotics software and hardware, including Microduck, Unitree SDKs, open humanoids, arms, simulation and middleware.
- [Awesome Craft SecondBrain](https://github.com/EdisonTKPcom/Awesome-Craft-SecondBrain) - A curated list of open-source tools for a personal second brain, including knowledge apps, LLM memory layers, RAG over notes, capture tools, MCP servers and knowledge graphs.
- [Awesome Craft Solana](https://github.com/EdisonTKPcom/Awesome-Craft-Solana) - A curated list of verified open-source Solana clients, SDKs, frameworks, explorers and program libraries.
- [Awesome Craft Space](https://github.com/EdisonTKPcom/Awesome-Craft-Space) - A curated list of open-source tools for spaceflight and rockets, covering orbit simulation, telemetry, launch data and more.
- [Awesome Craft Starlink](https://github.com/EdisonTKPcom/Awesome-Craft-Starlink) - A curated list of open-source tools for Starlink and other LEO satellite internet systems.
- [Awesome Craft Web3](https://github.com/EdisonTKPcom/Awesome-Craft-Web3) - A curated list of open-source DEX protocol code, self-custody software, indexers, frameworks and Blockchain infrastructure.

## Star history

[![Star History Chart](https://api.star-history.com/chart?repos=EdisonTKPcom/Awesome-Craft-AI&amp;type=Date)](https://www.star-history.com/#EdisonTKPcom/Awesome-Craft-AI&Date)

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

<div align="center">

If this list is useful, give it a ⭐ so others can find it.

</div>
