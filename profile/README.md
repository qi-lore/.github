# qi-lore

**Go-native infrastructure for agentic and LLM systems.**

Lightweight agents, RAG, and reasoning orchestration — channeling raw LLM power into reliable systems.

---

## About

**qi-lore** is a solo-developer project. I build **LLM and agentic infrastructure in Go** — small, dependency-conscious libraries and frameworks for prompts, workflows, MCP, and the plumbing around them.

You can find me here:

- GitHub: [@hIMEI29A](https://github.com/hIMEI29A)
- X (Twitter): [@qi_lore_dev](https://x.com/qi_lore_dev)

---

## Stack

- Language: **Go**
- Agentic harness: **OpenCode v2**
- Frameworks: **OpenSpec**, **SpecKit**
- Preferable LLM: **DeepSeedk v4.1-Flash**

---

## Repositories

| Repository | Description | Stack |
|---|---|---|
| [**zamnius**](https://github.com/qi-lore/zamnius) | A recoverable multi-agent workflow framework in Go. Describe a workflow as an ordered list of phases; Zamnius validates it, runs the phases in order, fans out into concurrent branches, joins results, and records every step in a durable, verifiable audit trail. If the process dies mid‑run, a fresh process resumes from the same state without repeating recorded side effects. | Go 1.26+ · MIT |
| [**qi-prompt**](https://github.com/qi-lore/qi-prompt) | A provider‑agnostic Go library that models a prompt as a typed, measurable, and optimizable record — not an opaque string. Components are individually typed and comparable; measurable parts project onto a numeric `Measure`, composing into a single weighted loss so prompts can be scored, compared, and improved through the `Optimizer` interface. No provider SDK is imported. | Go · Apache‑2.0 |
| [**qi-mcp-sdk**](https://github.com/qi-lore/qi-mcp-sdk) | A Golang MCP SDK with no external dependencies. Package layout includes `auth`, `client`, `core`, `middleware`, `server`, and `transport`, with a middleware chain and goroutine‑leak‑tested transports. | Go · Apache‑2.0 |
| [**qi-json2**](https://github.com/qi-lore/qi-json2) | A zero‑dependency JSON library on Go with an `encoding/json`‑compatible API. Drop‑in `Marshal` / `Unmarshal` / `Encoder` / `Decoder` surface; faster than `encoding/json` on the same documents and comparable to `mailru/easyjson` with fewer allocations where it does not cost throughput. Optional code generation via `qi-json2-gen` for hot types. | Go 1.24+ · Apache‑2.0 |

---

## What ties these projects together

Every repository in **qi-lore** is built around the same constraints:

- **Go‑native.** The entire stack is written in Go and designed to feel like Go — small interfaces, explicit composition, no magic.
- **Dependency discipline.** Zero external dependencies in the shipped modules wherever possible. The benchmark harness in `qi-json2` lives in a separate, non‑shipped module precisely so the runtime stays dependency‑free.
- **Compatibility first, purity second.** `qi-json2` mirrors `encoding/json`; `qi-prompt` renders to provider payloads through a `Renderer` interface without importing any provider SDK. You can adopt one piece without rewriting the rest.
- **Measurable, not opaque.** Prompts are typed records with numeric projections (`qi-prompt`). Workflows are auditable phase sequences with recoverable state (`zamnius`). MCP interactions go through a middleware chain (`qi-mcp-sdk`). Nothing is a black box.
- **Reliability over demos.** `zamnius` is built around recoverability and audit reconstruction — not just “it ran once.” `qi-json2` ships a parity gate that asserts identical bytes against `encoding/json` and `easyjson` before any benchmark number is trusted.

---

## Getting started



---

## License

Each repository carries its own license (Apache‑2.0 for most, MIT for `zamnius`). See the `LICENSE` file in the respective repository.
