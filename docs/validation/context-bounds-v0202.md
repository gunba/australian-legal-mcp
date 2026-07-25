# v0.20.2 context bounds and cold-source validation

Date: 2026-07-25

Version 0.20.2 changes the runtime response contract without changing corpus
content, source isolation, ranking, or schema. Validation used schema-12
generation
`624e214456dbb58b5ac231be5f296fa6079c49b9cb6e57fc8a22f1a5116dca33`
with 409,549 documents and 7,588,730 chunks/embeddings.

## Hard limits

| Surface | Default | Hard limit |
|---|---:|---:|
| `search.k` | 8 hits | 20 hits |
| `get_chunks.chunks` | — | 20 references |
| `get_chunks.before` / `after` | 0 / 0 | 10 / 10 |
| `get_chunks.max_chars` | 20,000 | 50,000 |
| `get_asset` bytes | — | 5 MiB |
| `get_doc_anchors.max_items` | 50 | 100 |
| `fetch.max_chars` | 20,000 | 50,000 |

Oversized requests are rejected rather than silently clamped. Chunk, anchor,
and fetch continuations use opaque cursors bound to the immutable request.
Fetch cursors also bind the fetched content hash. Tests cover tampered,
cross-request, and content-stale cursors and lossless Unicode continuation with
no gaps or overlap.

## Context size

The v0.20.1 public audit measured about 29.1 KB for `stats`, 6.2 KB for an
eight-hit no-snippet search, and 21.689 KB for an eleven-chunk response. The
isolated v0.20.2 runtime measured:

| Response | v0.20.2 text | Change |
|---|---:|---:|
| `stats` | 4,576 bytes | about 84% smaller |
| eight-hit no-snippet search | 3,532 bytes | about 43% smaller |
| eleven-chunk context | 17,305 bytes | about 20% smaller |

The reduction comes from compact JSON, cached compact stats, removal of the ATO
prefix breakdown and generated follow-up calls, and one shared metadata record
per document in `get_chunks`. Typed identities, titles, dates, document types,
canonical URLs, anchors, requested flags, chunk order, and legal text remain.

The 41,063-character live-fetch fixture required nine pages at a deliberately
small 5,000-character test budget. Concatenating the pages reproduced the exact
fetched text. Eleven-chunk context required fifteen pages at a deliberately
small 1,000-character budget and also reproduced the unpaged 50,000-character
result exactly.

## Immutable metadata latency

The server renders public stats once after strict generation validation. Nine
isolated MCP calls measured 0.224 ms median and 0.697 ms p95. The previous live
v0.20.1 audit measured 3.125 s median and 3.563 s p95.

## First broad vector search

The live v0.20.1 audit observed a 36.348-second first Federal Court hybrid scan
and a 2.596-second first High Court scan. Reproduction against an isolated
strict-start process also showed first scans of 5,969.505 ms for Federal Court,
733.094 ms for High Court, and 2,398.450 ms for ATO. Timing showed that immutable
default eligibility materialization, not ranking or model inference, dominated
these tails.

Strict hosted startup now materializes and caches the default source-scoped
eligibility bitmap for all ten sources, then touches every validated ANN mapping
after database and model loading. After explicitly dropping 17,608,309,248
bytes of database and ANN files from the local page cache, the prewarm covered
1,973,139,968 ANN bytes and 7,024,854 eligible rows in 9,472 ms. The first broad
searches then measured:

| Source | First hybrid search |
|---|---:|
| Federal Court | 158.647 ms |
| High Court | 45.280 ms |
| ATO | 30.978 ms |

HarbourGrid now runs Federal Court and High Court broad-source probes before its
ordinary warmups and fails if either exceeds the 2,000 ms first-search budget.
The final five-repetition isolated run passed with zero failures: broad-first
maximum 157.003 ms, hybrid warm p95 25.381 ms, keyword warm p95 11.864 ms, and
retrieval p95 161.972 ms.

## Evidence

- Full Rust workspace tests, HTTP smoke tests, Python tests, formatting, Clippy,
  shell syntax, and tracked-file whitespace checks pass.
- The disposable-root authentication recovery, host-tool upgrade, empty-host
  bootstrap, and complete forward/rollback pair kill-point fixtures pass for
  v0.20.2.
- Isolated context evidence:
  `/home/jordan/.local/share/australian-legal-mcp/live/v0.20.1/v0202-isolated-context-validation-20260725.json`
- Isolated HarbourGrid evidence:
  `/home/jordan/.local/share/australian-legal-mcp/live/v0.20.1/v0202-isolated-harbourgrid-prewarm-20260725.json`
