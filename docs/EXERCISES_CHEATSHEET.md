# Exercises & CQL Cheatsheet

Quick reference for all commands, CQL DDL/DML queries, and `mem0` API calls used in the **Agent Memory with mem0 and ScyllaDB** workshop.

---

## Commands by Exercise

| # | Exercise | Command(s) |
|---|---|---|
| 00 | Run the support bot (no memory) | `cd ~/mem0-lab/lab/exercise/00-run-the-bot && ./run.sh` |
| 01 | Start the ScyllaDB cluster | `cd ~/mem0-lab/lab/exercise/01-start-scylladb && ./run.sh`<br>`docker exec scylla-1 nodetool status`<br>`~/mem0-lab/lab/cqlsh.sh` |
| 02 | Connect mem0 to ScyllaDB | `cd ~/mem0-lab/lab/exercise/02-connect-mem0 && ./run.sh`<br>`~/mem0-lab/lab/cqlsh.sh -e "DESCRIBE TABLE plushie_shop.memories"` |
| 03 | Write memories with `add()` | `cd ~/mem0-lab/lab/exercise/03-add-memories && ./run.sh`<br>`~/mem0-lab/lab/cqlsh.sh -e "SELECT id, payload FROM memories WHERE user_id = 'nora';"`<br>`~/mem0-lab/lab/cqlsh.sh -e "SELECT payload FROM memories_entities WHERE user_id = 'nora';"` |
| 04 | Read memories with `search()` | `cd ~/mem0-lab/lab/exercise/04-search-memories && ./run.sh` |
| 05 | Memory lifecycle (update/delete/history) | `cd ~/mem0-lab/lab/exercise/05-memory-lifecycle && ./run.sh` |
| 06 | Metadata and filters | `cd ~/mem0-lab/lab/exercise/06-metadata && ./run.sh`<br>`~/mem0-lab/lab/cqlsh.sh -e "SELECT payload FROM memories WHERE user_id = 'nora';" \| grep category` |
| 07 | Custom instructions | `cd ~/mem0-lab/lab/exercise/07-custom-instructions && ./run.sh`<br>`~/mem0-lab/lab/cqlsh.sh -e "SELECT payload FROM memories WHERE user_id = 'erik';"`<br>`~/mem0-lab/lab/cqlsh.sh -e "SELECT payload FROM memories WHERE user_id = 'nora';"` |
| 08 | High availability (QUORUM & failover) | `cd ~/mem0-lab/lab/exercise/08-high-availability && ./run.sh`<br>`~/mem0-lab/lab/exercise/08-high-availability/ha_check.sh`<br>`docker stop scylla-3 && docker exec scylla-1 nodetool status`<br>`docker start scylla-3` |

---

## ScyllaDB Schema Created by `mem0`

### Keyspace (3 replicas, tablets enabled, RF-rack-valid across 3 racks)

```sql
CREATE KEYSPACE IF NOT EXISTS plushie_shop
  WITH replication = {'class': 'NetworkTopologyStrategy', 'replication_factor': 3}
  AND tablets = {'enabled': true};
```

### Tables

```sql
CREATE TABLE plushie_shop.memories (
  id text PRIMARY KEY,
  vector VECTOR<FLOAT, 384>,
  user_id text, agent_id text, run_id text,
  payload text
);

CREATE TABLE plushie_shop.memories_entities (
  id text PRIMARY KEY,
  vector VECTOR<FLOAT, 384>,
  user_id text, agent_id text, run_id text,
  payload text
);
```

### Local Vector & Secondary Indexes (created for `user_id`, `agent_id`, `run_id` on both tables)

```sql
-- Local vector index (scoped per user_id)
CREATE CUSTOM INDEX memories_user_id_ann
  ON plushie_shop.memories ((user_id), vector, agent_id, run_id)
  USING 'vector_index'
  WITH OPTIONS = {'similarity_function': 'COSINE'};

-- Secondary index (for get_all())
CREATE INDEX memories_user_id_idx
  ON plushie_shop.memories (user_id);
```

---

## CQL Operations Executed by `mem0`

```sql
-- Write (add)
INSERT INTO plushie_shop.memories (id, vector, user_id, agent_id, run_id, payload)
VALUES (?, ?, ?, ?, ?, ?);

-- Vector ANN search (search)
SELECT id, similarity_cosine(vector, ?) AS score, payload
FROM plushie_shop.memories
WHERE user_id = ?
ORDER BY vector ANN OF ?
LIMIT 10;

-- Update (update)
UPDATE plushie_shop.memories SET vector = ?, ... payload = ? WHERE id = ?;

-- Delete (delete)
SELECT id, payload FROM plushie_shop.memories WHERE id = ?;
DELETE FROM plushie_shop.memories WHERE id = ?;
SELECT id, payload FROM plushie_shop.memories_entities WHERE user_id = ?;
DELETE FROM plushie_shop.memories_entities WHERE id = ?;
```

---

## `mem0` Python API Patterns

```python
# Add memory
memory.add(
    [{"role": "user", "content": text}, {"role": "assistant", "content": reply}],
    user_id=customer,
    agent_id=bot,
    run_id=ticket,
    metadata={"category": "billing", "order_id": "4821"},
    prompt=PRIVACY_INSTRUCTIONS,  # optional per-call custom instructions
)

# Search memory (semantic ANN lookup)
found = memory.search(
    text,
    filters={"user_id": customer, "category": "billing"},
    top_k=10,
)["results"]

# Lifecycle management
memory.get_all(filters={"user_id": customer})
memory.update(memory_id, text="Corrected fact")
memory.delete(memory_id)
memory.history(memory_id)  # backed by local SQLite (lab/.data/history.db), not ScyllaDB
memory.delete_all(user_id=customer)

# High availability consistency level
from cassandra import ConsistencyLevel
set_consistency(memory, ConsistencyLevel.QUORUM)
```

---

## Key Architectural Notes

1. **Standard Agent Memory Loop:** `search -> prompt -> LLM -> add`.
2. **Local Vector Indexes (`((user_id), vector, ...)`):** Keep vector searches isolated per tenant/customer so performance scales independently of total customer count.
3. **CDC Propagation:** `scylladb/vector-store:1.14.0` updates in-memory vector indexes asynchronously via CDC (~1 second after `add()`, `update()`, or `delete()`).
4. **Filter Execution Location:** `user_id`, `agent_id`, and `run_id` are real columns filtered in ScyllaDB's `WHERE` clause; custom `metadata` fields live inside the `payload` JSON column and are filtered client-side in Python by `mem0`.
5. **Append-Only Extraction (mem0 v3):** `add()` does not silently overwrite conflicting older facts; application UIs or lifecycle routines should handle updates/deletions.
6. **History Storage:** `history()` is stored locally in SQLite (`lab/.data/history.db`) on the application host, not replicated in ScyllaDB.
7. **High Availability:** RF=3 across 3 racks (`rack1`, `rack2`, `rack3`) + `QUORUM` consistency (2/3 replicas) tolerates losing a node/rack with zero downtime; hinted handoff & repair reconcile missed writes when the node returns.
