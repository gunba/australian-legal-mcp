# Australian Legal MCP

Australian Legal MCP provides source-grounded search and retrieval across ten
official Australian legal sources. One Rust executable, `legal-mcp`, serves MCP,
searches a prebuilt immutable corpus, and contains the maintainer-only source and
corpus pipeline.

> Legal research infrastructure, not legal or tax advice. Verify source
> material, status, and point-in-time applicability before relying on an answer.

## Architecture

The production catalogue contains:

- `ato`, `frl`, `federal-court`, `high-court`, and `nsw-caselaw`;
- `nsw-legislation`, `qld-legislation`, `wa-legislation`,
  `sa-legislation`, and `tas-legislation`.

Every request selects exactly one registered source. Omission is an error; the
server never silently federates or defaults to ATO.

The local RTX maintainer PC owns acquisition, OCR, normalization, embedding,
ANN construction, validation, and rebuilds. It produces a complete generation
containing:

- one source-qualified SQLite `legal.db`;
- one deterministic `ann/<source>.ann` per source;
- one deterministic source-only `lexical/<source>.db` per source;
- the pinned ONNX model and tokenizer;
- `generation.json`, binding every file, source, lexical index, vector set,
  schema, and model.

A validated generation is activated atomically and deployed to an external
XFS/reflink corpus volume on an Akamai Cloud (Linode) VPS. Restricted rsync
seeds from a CoW clone and transmits only changed blocks. The serving runtime
never scrapes, embeds, builds, or publishes corpus/model artifacts. GitHub
Releases remain binary-only; a separately attested GHCR image contains runtime
software but no corpus or model artifacts.

Keyword search is strict: every effective query term must match. It uses one
immutable source-only SQLite FTS5 sidecar, then hydrates only selected winners
from `legal.db`. Sidecars contain compact filter/mapping metadata and
contentless chunk/title FTS tables, never payload text, HTML, URLs, assets, or
embeddings. Semantic search exactly scans a source-scoped mmap flat int8
sidecar through one bounded four-thread pool, then reranks selected candidates
from authoritative normalized int8 vectors in SQLite. Bodies remain cleaned
structural HTML; FTS and embeddings use source-derived plain text.

For hosted operation, a non-root, read-only OCI container publishes only
`127.0.0.1:51235` behind host Caddy. Public `/mcp` requires individually
revocable API keys, exact single-tenant Entra bearer validation, or both; hosted
startup fails closed without authentication. The same image/volume contract can
later move to Azure. Local development may run `legal-mcp mcp`. See
[DEPLOYMENT.md](DEPLOYMENT.md) and [MICROSOFT_COPILOT.md](MICROSOFT_COPILOT.md).

## Exactly seven MCP tools

1. `search` — source-scoped keyword, vector, or hybrid search.
2. `get_chunks` — read typed chunk references as grouped, bounded pages.
3. `get_asset` — resolve retained source-qualified image assets.
4. `get_doc_anchors` — page through in-document anchors, history/related links,
   and reverse citations.
5. `get_definition` — find statutory definitions, with a labelled ordinary
   meaning fallback.
6. `stats` — return compact generation, count, type, and search-policy status.
7. `fetch` — page through a live official document from a canonical legal URI.

Responses preserve typed `DocumentId`, `ChunkRef`, and `AssetRef` identities.
Internal links remain deterministic references. `fetch` accepts only:

```text
legal://<source>/<percent-encoded-native-id>[?pit=<value>&view=<value>]
```

The native ID is one percent-encoded path segment with uppercase hexadecimal
escapes, for example:

```text
legal://ato/PAC%2F1?pit=20200101000000&view=HISTFT
```

Context-safe defaults and hard limits prevent one tool call from consuming a
model's context window:

- search starts at `k=8` and rejects `k>20`;
- `get_chunks` accepts at most 20 references, returns at most 20,000 characters
  by default, and rejects more than 50,000 characters;
- `get_asset` rejects assets larger than 5 MiB;
- `get_doc_anchors` returns at most 50 items by default and rejects more than
  100; and
- `fetch` returns at most 20,000 characters by default and rejects more than
  50,000 characters.

When `meta.next_cursor` is present, call the same tool with the same arguments
and that cursor. Start with default limits rather than requesting the maximum.
Set `include_snippet=false` when search will be followed by `get_chunks`.

## Client installation

Binary releases contain the executable, checksums, CPU ONNX Runtime library,
licenses, and the version-matched hosting bundle. Verify the archive against
`SHA256SUMS`, then keep
`legal-mcp` and its ONNX Runtime library together in a stable directory on
`PATH`. Release archives target Linux x86-64 (glibc 2.27+), macOS arm64, and
Windows x86-64. Windows requires the current Microsoft Visual C++ 2015–2022
Redistributable because the official ONNX Runtime DLL imports `MSVCP140` and
`VCRUNTIME140`; this dependency is not bundled. Run `legal-mcp verify-runtime`
from the extracted directory before installation to prove the packaged shared
library loads on that host.

The hosted Streamable HTTP service is the default client path; it does not
require the Australian Legal MCP plugin or a local corpus. See
[CLIENT_SETUP.md](CLIENT_SETUP.md) for tested setup instructions for Pi, Claude
Code, Codex, ChatGPT, Claude custom connectors, the OpenAI Responses API, and
Microsoft Copilot. The live validation endpoint currently uses individually
revocable API keys; cloud connectors and end-user enterprise integrations must
use the documented OAuth/Entra path.

Local maintainers may still register the binary directly over stdio:

```json
{
  "mcpServers": {
    "australian-legal-local": {
      "command": "legal-mcp",
      "args": ["mcp"]
    }
  }
}
```

Local stdio requires the complete local runtime generation selected by
`LEGAL_MCP_DATA_DIR`. Never expose container port 51235 publicly.

## Search policy

`mode=hybrid` combines BM25 and vector retrieval; `mode=keyword` uses BM25;
`mode=vector` uses the semantic index. Semantic modes fail clearly when model or
ANN validation fails. Strict hosted startup materialises each source's immutable
default eligibility bitmap and faults validated ANN pages before readiness, so
the first broad source scan does not inherit cold database work.

The ATO policy is current-guidance-first:

- edited private advice (`EV`) is included only when explicitly requested;
- non-legislation material before `2000-01-01` requires `include_old=true`;
- legislation is exempt from that date cutoff;
- `current_only=true` excludes withdrawn and superseded rulings.

`types` accepts exact source type codes or `*` globs. Use `stats` to discover
available source/type values. The ordinary-meaning fallback uses Open English
WordNet 2024 under CC-BY 4.0; `LEGAL_MCP_DICTIONARY_PATH` may select another
approved JSON, JSONL, or TSV dictionary.

## Immutable runtime generations

`LEGAL_MCP_DATA_DIR` selects only a runtime root. A serving root has this shape:

```text
runtime/
├── generations/
│   └── <generation-id>/
│       ├── generation.json
│       ├── legal.db
│       ├── ann/<source>.ann
│       ├── lexical/<source>.db
│       ├── model.onnx
│       └── tokenizer.json
├── lifecycle/
│   ├── active-generation
│   ├── LOCK
│   └── LIFECYCLE_LOCK
└── state/
    ├── SERVER_LOCK
    ├── http.json          # local stdio/backend mode only
    └── server.log         # local background backend only
```

Generation directories are real, non-symlink, read-only directories.
`lifecycle/active-generation` is the atomic switch. Lifecycle commands are:

```bash
legal-mcp activate --generation-dir /same/filesystem/complete-generation
legal-mcp verify
legal-mcp rollback --generation <generation-id>
legal-mcp prune-generations --keep-inactive 1
```

There is no runtime `update`, corpus downloader, offline bundle, corpus package,
or GitHub corpus-release path.

Software version 0.20.2 supports only schema 12. Active generation
`624e214456dbb58b5ac231be5f296fa6079c49b9cb6e57fc8a22f1a5116dca33`
contains 409,549 documents, 7,588,730 chunks/embeddings, and 20,943 definitions.
Its ten source-scoped flat-int8 ANN sidecars and ten lexical SQLite sidecars
passed strict local, image, production, HarbourGrid, and cold reboot checks.
Exact document-scoped lexical searches preserve glob, percent-wildcard,
case-insensitive, and missing-scope semantics.

Schema-11 v22 generation
`937683b86190ea9bc51f1607c8d517d4848a6f4db413fcc41d8116995e61d939`
requires its matching v0.19.11 binary and remains installed as the paired
rollback. Arroy v20 is also retained. The v19 schema-10 parent remains installed
locally with its matching v0.18.1 binary/image as a disaster-recovery fallback;
a schema-11 binary deliberately rejects schema 10.

There is no schema projection or compatibility command. Build future schema-12
generations from the committed source workspaces.

## Maintainer data and builds

All persistent project data is ignored by Git and consolidated beneath
`data/`:

```text
data/
├── sources/             # ten current official-source workspaces
├── source-snapshots/    # rollback, failed refresh, and legacy stores
├── models/              # pinned unpacked model inputs
├── builds/              # resumable/inactive generation builds
├── runtime/             # locally active immutable generations
├── cache/               # disposable embedding/TensorRT acceleration
├── runs/                # acquisition state and durable pending work
├── logs/                # build, activation, and service evidence
├── validation/          # retained validation-only layouts
└── archive/             # non-canonical historical diagnostics
```

Each authoritative source workspace remains flat:
`state.json`, `documents/`, `assets/`, and temporary `staging/`. Full repairs
build a fresh complete source set, atomically exchange the whole set, and retain
the prior set under `source-snapshots/`. Corpus builds never scrape; they consume
only committed source workspaces.

Routine local build and activation:

```bash
cargo build --release --features cuda
scripts/maintainer-sync.sh
```

Fresh full repair:

```bash
scripts/maintainer-sync.sh --full
```

CoW/delta deployment of the locally active generation:

```bash
scripts/deploy-generation.sh \
  --host legal-mcp-publisher@HOST
```

Schema-12 generation
`624e214456dbb58b5ac231be5f296fa6079c49b9cb6e57fc8a22f1a5116dca33`
is active on the Linode with exact v0.20.1 host tools and verified image
`ghcr.io/gunba/australian-legal-mcp@sha256:54c719eb0ffd01302b2329baa30fa3a7e5dbfa07be3dc31e440d6a2e8166d4e4`.
The v0.19.11/schema-11 v22 pair and Arroy v20 remain installed for rollback.

Public HarbourGrid, all-seven-tool/all-ten-source retrieval, exact Caddy routes,
live empty capability sets, API-key authentication, and cold reboot recovery
passed. Current client key IDs are `local-pi` and `work-laptop`;
`enterprise-laptop` and `second-client` are revoked. The current Pi install
passed an authenticated schema-12 stats call. Plaintext credentials are not
stored in this repository or the Obsidian vault.

The maintainer pipeline requires the pinned model in
`data/models/mdbr-leaf-ir-standard`, CUDA/TensorRT ONNX Runtime, Google
Chrome/Chromium for Federal Court, and `unrtf`, `antiword`, `soffice`,
`pdftotext`, `pdftoppm`, and `tesseract`. Serving is CPU-safe and requires none
of the acquisition or GPU tools.

## Development gates

```bash
cargo fmt --all -- --check
cargo test --locked --workspace --all-features
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo audit
cargo deny check advisories
python3 -m unittest \
  tests/test_azure_generation_transport.py \
  tests/test_configure_azure_host.py \
  tests/test_manage_api_keys.py \
  tests/test_remote_mcp.py \
  tests/test_render_microsoft_integrations.py
# Validate infra/linode with the lock-pinned Linode provider.
tofu -chdir=infra/linode init -backend=false -lockfile=readonly
tofu -chdir=infra/linode validate
LEGAL_MCP_DATA_DIR="$PWD/data/runtime" scripts/smoke.sh
```

See [CLIENT_SETUP.md](CLIENT_SETUP.md) for client and enterprise Obsidian/Pi
setup, [docs/validation](docs/validation/README.md) for benchmark and HarbourGrid
validation evidence, [MAINTENANCE.md](MAINTENANCE.md) for maintainer operations,
[CURRENT_STATE.md](CURRENT_STATE.md) for the implementation snapshot,
[DEPLOYMENT.md](DEPLOYMENT.md) for Akamai/Linode OCI hosting, and
[MICROSOFT_COPILOT.md](MICROSOFT_COPILOT.md) for Entra/Copilot onboarding.

## License

The software is MIT licensed. Source material remains subject to each official
publishing authority's terms. MongoDB mdbr-leaf-ir is Apache-2.0 licensed.
