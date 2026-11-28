<div align="center">

<img src="https://raw.githubusercontent.com/anvesha-systems/.github/main/profile/banner.png" alt="Anvesha Systems: local-first AI search" width="100%"/>

### Local-first AI search: retrieval and LLM inference running on your own machine

**Rust · Tokio · WebAssembly · llama.cpp · LoRA · a custom binary IPC protocol**

[Website](https://anvesha-systems.github.io/anvesha) · [`nerve-ipc`](https://crates.io/crates/nerve-ipc) · [`nerve-ipc-core`](https://crates.io/crates/nerve-ipc-core)

</div>

---

## The idea

AI assistants usually ship your context to a server: the page you're on, what you've highlighted, what you ask. Anvesha keeps that context on your machine.

- **Inference runs locally.** A Rust daemon runs the model through Ollama or embedded llama.cpp. Nothing goes to a model API.
- **The privacy boundary is enforced in code.** The page URL, title, selected text and page content never leave the daemon. Only the query reaches web search.
- **Every request can be cancelled.** A request can be streamed, observed and cancelled at any point, with strict limits at every layer.

---

## Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser"]
        EXT["Extension UI"]
        TS["anvesha-extension-core<br/>TypeScript"]
        WASM["anvesha-client-core<br/>Rust → WASM"]
        EXT --> TS --> WASM
    end

    subgraph Machine["User's machine — 127.0.0.1 only"]
        NC["nerve-ipc-core<br/>auth · dispatch · lifecycle"]
        subgraph Daemon["anvesha-daemon (Rust / Tokio)"]
            CTX["BrowserContext<br/>privacy boundary"]
            ORCH["Orchestrator"]
            L1["L1 planner<br/>LoRA · temp 0.1"]
            L2["L2 generator<br/>LoRA · temp 0.8"]
            AS["AdapterStore<br/>atomic hot-swap"]
        end
        LLM["Local model<br/>Ollama or embedded llama.cpp"]
    end

    SEARCH["Web search<br/>Brave API · Anvesha Search"]

    WASM -- "NERVE binary frames<br/>WebSocket + token auth" --> NC
    NC --> ORCH
    ORCH --> CTX
    ORCH --> L1
    ORCH --> L2
    L1 --> LLM
    L2 --> LLM
    AS -. "active adapters" .-> LLM
    ORCH -- "derived query only" --> SEARCH
```

### One request, end to end

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (WASM client)
    participant D as anvesha-daemon
    participant M as Local LLM
    participant S as Web search

    B->>D: SEARCH_QUERY with query and page context (NERVE frame)
    Note over D: BrowserContext stays in the daemon
    D->>M: L1 planner: does this need a web search?
    M-->>D: retrieval plan (JSON)
    opt search needed
        D->>S: derived query only (no URL, title or page text)
        S-->>D: results
        D-->>B: SEARCH_RESULT
    end
    D->>M: L2 generator: answer from context and results
    loop token stream
        M-->>D: token
        D-->>B: AI_TOKEN (streamed)
    end
    B--)D: CANCEL (at any point)
    D-->>B: FINAL
```

---

## NERVE: the protocol underneath

Every component talks over **NERVE**, a binary IPC protocol built for local AI traffic, not general-purpose RPC.

| | |
|---|---|
| **Frame** | A fixed 20-byte little-endian header: `magic · version · type · flags · request_id · payload_len` |
| **Payload** | Bounded at 1 MiB per frame, with up to 1,024 requests in flight |
| **Semantics** | Streaming first (`STREAM` / `FINAL` flags) and immediate cancellation |
| **Decoding** | Single pass, using borrowed (zero-copy) frames |
| **Transports** | WebSocket for the browser and Unix domain sockets for local tools, sharing one dispatch path |
| **Security** | A per-install token and an Origin check at the WebSocket handshake |
| **Latency** | About 19 µs round-trip in local benchmarks |

---

## Model lifecycle

The L1 and L2 models are LoRA adapters that sit on top of one shared base model. They're trained by a config-driven pipeline and replaced on users' machines without restarting the daemon.

```mermaid
flowchart LR
    subgraph Train["anvesha-training-pipeline"]
        DP["data-prep<br/>Rust"] --> TR["4-bit LoRA fine-tune<br/>GGUF export"] --> EV["eval<br/>Rust · PROMOTE / REJECT"]
    end
    EV --> HF[("Adapter registry<br/>+ manifest")]
    HF --> UP["daemon updater<br/>download · SHA-256 verify"]
    UP --> SW["atomic rename swap<br/>active → previous"]
    SW --> RB["one-step rollback"]
```

- **Per-request adapters.** Each request loads its adapter (about 80 MB) and frees it afterwards, so the base model stays resident and peak memory is the base model plus one adapter.
- **Swaps are atomic `rename` operations, not copies.** An `sha256.json` ledger lets anyone verify the files on disk.
- **A rollback can always be reversed.** Running it twice re-applies the update.
- **Release cadence.** New L1 and L2 adapters are planned for release about every 15 days. The daemon's updater already checks the manifest every 24 hours (configurable), so each release reaches users within a day with no restart.

---

## Repositories

**Protocol**

| Repo | What it does | Status |
|---|---|---|
| [`nerve`](https://github.com/anvesha-systems/nerve) | `nerve-ipc`: wire format, codec, message schema and limits | v0.2 · on crates.io |
| [`nerve-core`](https://github.com/anvesha-systems/nerve-core) | `nerve-ipc-core`: auth, request lifecycle, cancellation, WebSocket and Unix domain socket servers | v0.1 · on crates.io |

**Client**

| Repo | What it does | Status |
|---|---|---|
| `anvesha-client-core` 🔒 | A Rust client core compiled to native code and to WASM. It handles NERVE encoding, request IDs and input sanitisation | Working |
| `anvesha-extension-core` 🔒 | A TypeScript layer that wires the WASM client to a WebSocket transport. TypeScript never builds raw frames | Working |
| [`Anvesha_Extension`](https://github.com/anvesha-systems/Anvesha_Extension) | Phase 1 prototype: a Rust → WASM sanitiser that strips prompt injection, and in-browser WebLLM | Prototype |

**Daemon & inference**

| Repo | What it does | Status |
|---|---|---|
| `anvesha-daemon` 🔒 | The local daemon: L1 → search → L2 orchestration, Ollama or llama.cpp backends, adapter hot-swap and an updater | Working |
| `nerve-ai-worker` 🔒 | A standalone native inference worker over Unix domain sockets | Early stage |
| `anvesha-training-pipeline` 🔒 | A config-driven LoRA training pipeline: Rust data-prep and eval, Python training, GGUF export | Working |

**Search**

| Repo | What it does | Status |
|---|---|---|
| [`anvesha_crawler`](https://github.com/anvesha-systems/anvesha_crawler) | A multi-threaded Rust crawler with a priority URL frontier, deduplication and per-domain rate limits | Core working, mock data |
| [`nerve-search-adapter`](https://github.com/anvesha-systems/nerve-search-adapter) | A search capability adapter. Takes `SEARCH_QUERY`, streams back `SEARCH_RESULT` and honours `CANCEL` | v0.1 |

**Web**

| Repo | What it does | Status |
|---|---|---|
| [`anvesha`](https://github.com/anvesha-systems/anvesha) | The project website (React, TypeScript, Vite) | Live |

🔒 = private while under active development

---

## Where things stand

**Working**
- The NERVE protocol and runtime, published as two crates
- End to end: a query goes from the WASM client to the daemon, through L1, search and L2, and the answer streams back as tokens, with cancellation
- Two inference backends: Ollama, and embedded llama.cpp with Metal and CUDA support
- L1 and L2 LoRA adapters, swapped atomically, checked against SHA-256 hashes, with rollback
- An automated pipeline that trains, evaluates and publishes adapters
- Criterion benchmarks for adapter hot-swap and inference latency

**Next**
- Deriving search queries privately from page context (V1 sends only the user's own query)
- Packaging the browser extension for production
- Anvesha Search: indexing real crawled data in place of the mock data
- A native inference worker over Unix domain sockets
- A scheduled 15-day release cycle for retrained adapters

---

<div align="center">

Built by [**Shreyas BK**](https://github.com/shreyas-bk24) · Rust systems engineer

</div>
