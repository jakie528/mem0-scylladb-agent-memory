# Agent Memory with mem0 and ScyllaDB (Workshop Archive)

Complete workshop guide, step-by-step instructions, CQL traces, and runnable lab source code from the **Agentic Memory with ScyllaDB & Mem0** Instruqt workshop (hosted by Attila from ScyllaDB and Rudraj from Mem0).

> **Track:** `scylladb/mem0-scylladb-agent-memory`
> **Goal:** Give an AI support bot (`plushie-bot`) persistent, highly available memory with [mem0](https://github.com/mem0ai/mem0) backed by a 3-node ScyllaDB cluster + ScyllaDB Vector Store across 9 hands-on exercises (`00`–`08`).

---

## Documentation

- **[Complete Step-by-Step Workshop Guide](docs/WORKSHOP_GUIDE.md)** — Full walkthrough of all 9 exercises (`00`–`08`), commands, CQL statements, schema tables, "What happened", "Under the hood", and takeaways.
- **[Exercises & CQL Cheatsheet](docs/EXERCISES_CHEATSHEET.md)** — Quick-reference table of commands, ScyllaDB DDL/DML queries, `mem0` Python API patterns, and key architectural notes.
- **[Lab Technical README](lab/README.md)** — Stack versions, local execution details, monitoring setup, and LLM usage details.
- **[Raw Instruqt Assignment](docs/instruqt-assignment-raw.md)** — Unmodified assignment markdown exported directly from the Instruqt track.
- **[ScyllaDB Vector Search Filtering — Local Vector Indexes](https://cloud.docs.scylladb.com/stable/vector-search/vector-search-filtering.html#local-vector-indexes)** — Official ScyllaDB docs on local vector indexes and vector search filtering.

---

## Workshop Exercises (`00`–`08`)

| # | Exercise | Focus | Lab Files |
|---|---|---|---|
| **00** | Run the support bot (no memory) | Baseline Streamlit bot (`plushie-bot`) with ticket-scoped chat history only | [`lab/exercise/00-run-the-bot/`](lab/exercise/00-run-the-bot/) |
| **01** | Start the ScyllaDB cluster | 3-node ScyllaDB (`2026.3.4`) across 3 racks + Vector Store (`1.14.0`) + Prometheus/Grafana | [`lab/exercise/01-start-scylladb/`](lab/exercise/01-start-scylladb/) |
| **02** | Connect mem0 to ScyllaDB | Create RF=3 tablets keyspace (`plushie_shop`); `mem0` creates `memories`, `memories_entities`, and 12 indexes | [`lab/exercise/02-connect-mem0/`](lab/exercise/02-connect-mem0/) |
| **03** | Write memories with `add()` | Extract facts via LLM, embed with `BAAI/bge-small-en-v1.5` (384 dims), write vectors & entities to ScyllaDB | [`lab/exercise/03-add-memories/`](lab/exercise/03-add-memories/) |
| **04** | Read memories with `search()` | Standard memory loop (`search → prompt → LLM → add`) using [local vector index](https://cloud.docs.scylladb.com/stable/vector-search/vector-search-filtering.html#local-vector-indexes) (`ORDER BY vector ANN OF ?`) | [`lab/exercise/04-search-memories/`](lab/exercise/04-search-memories/) |
| **05** | Memory lifecycle | Human Rep Dashboard using `get_all()`, `update()`, `delete()`, `history()` (local SQLite), `delete_all()` | [`lab/exercise/05-memory-lifecycle/`](lab/exercise/05-memory-lifecycle/) |
| **06** | Metadata and filters | Attach `category` & `order_id` metadata; understand ScyllaDB `WHERE` filters vs client-side Python filters | [`lab/exercise/06-metadata/`](lab/exercise/06-metadata/) |
| **07** | Custom instructions | Control extraction with privacy instructions (`prompt=...` / `custom_instructions`) to prevent storing PII/health data | [`lab/exercise/07-custom-instructions/`](lab/exercise/07-custom-instructions/) |
| **08** | High availability | `ConsistencyLevel.QUORUM` (2/3 replicas), continuous HA check, stop/restart `scylla-3`, observe hinted handoff in Grafana | [`lab/exercise/08-high-availability/`](lab/exercise/08-high-availability/) |

---

## Stack

| Component | Details |
|---|---|
| **ScyllaDB** | `scylladb/scylla:2026.3.4` — 3 nodes (`rack1`, `rack2`, `rack3`), `--smp 1 --memory 1G`, RF=3, tablets enabled |
| **Vector Store** | `scylladb/vector-store:1.14.0` — in-memory ANN vector indexes synced via CDC |
| **Monitoring** | ScyllaDB Monitoring `4.16.3` (Prometheus + Grafana on `:3000`, 5s scrape interval) |
| **Memory Layer** | `mem0` with ScyllaDB provider (`zseta/mem0@5ffebb1`, PR `mem0ai/mem0#5373`) |
| **Embedder** | `BAAI/bge-small-en-v1.5` on CPU (384 dimensions, cosine similarity) |
| **LLM** | Instruqt: Claude Haiku 4.5 on Amazon Bedrock (`LLM_PROVIDER=bedrock`); Local/Fallback: Gemini (`GOOGLE_API_KEY`) |
| **UI** | Streamlit on `:8501` |

---

## Run Locally

Prerequisites: Docker, [uv](https://docs.astral.sh/uv/), and a free [Gemini API key](https://aistudio.google.com/apikey) (on Linux, you may need `sudo sysctl -w fs.aio-max-nr=1048576` for multi-node ScyllaDB).

```bash
cd lab
uv sync
exercise/00-run-the-bot/run.sh      # prompts for Gemini API key once, saves lab/.env
exercise/01-start-scylladb/run.sh   # starts 3-node ScyllaDB + Vector Store + Grafana (:3000)
exercise/02-connect-mem0/run.sh     # creates keyspace & mem0 schema
exercise/03-add-memories/run.sh     # open http://localhost:8501
```

To reset all stored memories and start fresh:

```bash
cd lab
./reset.sh         # drop memories (or ./reset.sh --all to also remove containers & monitoring)
```

---

## Repository Layout

```text
.
├── README.md                        # Overview & quickstart
├── docs/
│   ├── WORKSHOP_GUIDE.md            # Complete formatted step-by-step workshop guide
│   ├── EXERCISES_CHEATSHEET.md      # Commands, CQL DDL/DML, and mem0 API reference
│   └── instruqt-assignment-raw.md   # Raw Instruqt assignment markdown
├── lab/
│   ├── README.md                    # Technical lab documentation
│   ├── setup.sh / reset.sh / cqlsh.sh / build-instruqt.sh
│   ├── pyproject.toml / uv.lock
│   ├── common/                      # Shared config, LLM, memory, CQL tracer, Streamlit UI
│   └── exercise/                    # Exercises 00 through 08 (app.py, lab.md, run.sh, compose, CQL)
└── instruqt/                        # Original Instruqt track config, assignment, and setup scripts
```
