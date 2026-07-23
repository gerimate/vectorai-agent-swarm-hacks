# Actian VectorAI DB Guide - Agent Swarms Hackathon

Quick reference for the Agent Swarms Hackathon, Friday, July 24, 2026, San Francisco. Hosted by tokens&. Maintained by the Actian VectorAI DB team.

---

## The Actian Track: Best Use of Actian VectorAI Database

**Prize pool: $1,000**

| Place | Prize |
|---|---|
| 🥇 1st | $500 |
| 🥈 2nd | $300 |
| 🥉 3rd | $200 |

*(Prizes are per team, not per person — solo entries take the full amount.)*

**The only hard rule:** Actian VectorAI Database has to be a real, working part of your stack — not a last-hour swap-in over a cloud vector DB you already had running.

We're not prescribing a narrow use case. If it's agent memory, RAG, semantic search, retrieval for a multi-agent system, or something else entirely that meaningfully depends on vector search, it's fair game. Given the theme of the day, agent-memory and multi-agent retrieval builds are a natural fit, but we're not gatekeeping — surprise us.

**Submission requirements:**
- Public GitHub/GitLab repo
- A working demo (live link or video)
- A few sentences on how VectorAI DB is actually used in the stack

Find Siam at the Actian booth if you want a second pair of eyes before you submit.

---

## What's Next: $10K Virtual Hackathon in September

We're running a bigger community hackathon in September. Fully virtual, on our Discord, with a $10,000 grand prize (single winner, no runner-ups).

![VectorAI DB Virtual Hackathon in September](vectoraidb-virtual-hackathon.png)

- **Build window:** September 4–25, 2026
- **Registration opens:** August 17
- **Format:** 100% online, hosted on Discord - [join here](https://discord.gg/432A2M63Py)
- **Prize:** $10,000, one winner takes all

Full rules, theme, and judging criteria drop when registration opens, the Discord is where it'll be posted first.

---

## What is VectorAI DB?

A portable, embeddable vector database built for AI workloads that need to run reliably outside a centralized cloud — edge, on-prem, disconnected, or cloud, same APIs throughout. No re-architecting as you move from prototype to production.

**It does not ship an embedding model.** Bring your own (sentence-transformers, OpenAI embeddings, CLIP, whatever fits your stack) — VectorAI DB handles storage and search, you handle the embeddings.

**gRPC under the hood:** the Python client wraps it, you shouldn't need to touch it directly. `UNAVAILABLE`/timeout errors are connection issues (server not reachable); other gRPC-wrapped errors (not found, dimension mismatch, unimplemented) are code/data issues, not networking.

---

## What You Can Build

VectorAI DB is the storage-and-retrieval layer. Pair it with an embedding model:

- **Agent memory**: give a multi-agent system persistent, queryable memory instead of context-window-only recall.
- **RAG**: chunk, embed, retrieve to ground generation. `all-MiniLM-L6-v2` (384d, cosine) is the fast default; `all-mpnet-base-v2` (768d) if you want higher-quality retrieval and can eat the latency.
- **Semantic search**: any corpus, indexed and searched by meaning.
- **Recommendation / similarity**: nearest-neighbor over item or user-preference embeddings.
- **Multimodal search**: CLIP (`openai/clip-vit-base-patch32`, 512d) for cross-modal text/image retrieval.
- **Code search**: `microsoft/codebert-base` (768d) for natural-language queries over a codebase.

All models above are free on Hugging Face via `pip install sentence-transformers` or `pip install transformers`.

---

## Get Access

Community Edition: 5,000 vectors. Free trial key unlocks 1M — sent by email right after signup, usually within minutes.

👉 [Get the trial key here](https://www.actian.com/databases/vectorai-db/)

**Gotcha:** the 5,000-vector cap is enforced across all your collections combined, and the check runs periodically in the background — not instantly. A write can succeed and then start failing shortly after with no warning. If writes mysteriously start failing mid-hack, check your total vector count before assuming it's a bug (deletes still work even over the limit, so you can trim back down without waiting).

---

## Quickstart

Install to first query in under 10 minutes.

**Requirements:** Python 3.10+ (validated on 3.10–3.14).

```bash
pip install actian-vectorai-client
```

```bash
docker pull actian/vectorai:latest
docker run -d --name vectorai \
  -v ./local_data:/var/lib/actian-vectorai \
  -p 6573-6575:6573-6575 \
  -e ACTIAN_VECTORAI_ACCEPT_EULA=YES \
  actian/vectorai:latest
```

- REST: port **6573**
- gRPC: port **6574**
- Local UI: port **6575**

```python
from actian_vectorai import VectorAIClient, VectorParams, Distance, PointStruct

with VectorAIClient("localhost:6574") as client:
    info = client.health_check()
    print(f"Connected to {info['title']} v{info['version']}")

    client.collections.create(
        "products",
        vectors_config=VectorParams(size=128, distance=Distance.Cosine),
    )

    client.points.upsert("products", [
        PointStruct(id=1, vector=[0.1] * 128, payload={"category": "books"}),
    ])

    results = client.points.search("products", vector=[0.1] * 128, limit=5)
    for r in results:
        print(f"[{r.id}] score={r.score:.4f} payload={r.payload}")
```

### Pattern: Hybrid Fusion

Blend dense (semantic) and sparse (keyword-style) search, or merge two queries into one ranked list:

```python
from actian_vectorai import reciprocal_rank_fusion, distribution_based_score_fusion

dense  = client.points.search("col", vector=dense_query,  limit=50)
sparse = client.points.search("col", vector=sparse_query, limit=50)

# Reciprocal Rank Fusion
fused = reciprocal_rank_fusion([dense, sparse], limit=10, weights=[0.7, 0.3])

# Distribution-Based Score Fusion
fused = distribution_based_score_fusion([dense, sparse], limit=10)
```

Both run client-side in the SDK (see Known Issues) — expected behavior, not a bug.

---

## Known Issues / First-Hour Gotchas

- **`ENGINE_NOT_INITIALIZED`**: expected immediately after container start, retry with backoff.
- **Linux/WSL2 permissions**: container runs as UID 999. Permission errors on your mounted volume → `chown -R 999:999 ./local_data` on the host.
- **EULA env var naming differs by install method**: Docker uses `ACTIAN_VECTORAI_ACCEPT_EULA=YES`; the native Linux installer uses `ACCEPT_ACTIAN_VECTORAI_EULA=YES` (word order swapped). Easy to copy-paste the wrong one between guides.
- **Grouped search not implemented server-side** (`search/groups`, `query/groups` both error).
- **Dynamic field-index creation not implemented**: declare indexes via `PayloadSchema` at collection creation time.
- **Collection aliases not implemented server-side.**
- **Hybrid fusion (RRF/DBSF) is client-side only** — documented SDK behavior, not a server capability.
- Writes silently failing mid-hack? Check total vector count against the 5,000-vector Community Edition cap before assuming it's a bug.

---

## What's Next: $10K Virtual Hackathon in September

We're running a bigger community hackathon in September — fully virtual, on our Discord, with a **$10,000 grand prize** (single winner, no runner-ups). Nothing's officially announced yet, so details and exact dates are still being finalized, but if you build something you're proud of this weekend, it's worth staying in the loop: the Discord is the first place we'll post when it goes live.

---

## Where to Get Help

- **Siam:** on-site all day, technical questions, live demos, and submission sanity-checks. Find them at the Actian booth.
- **Discord:** [join here](https://discord.gg/432A2M63Py) — active during and after the event, and where the September hackathon will be announced first.
- Something here wrong or out of date? Open a PR or ping Gergely on Discord (repo owner) — this file is the source of truth.
- Got feedback? [Fill out this quick form](https://forms.gle/9fRbZ6U4dvzcRxo8A), takes 2 minutes and helps us improve the product.
