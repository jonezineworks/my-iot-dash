# Token-Saving Tools Cheatsheet (On-Demand)

Read this file **only** when invoking `graphify`, `markitdown`, or `rederive`.

## 1. `graphify` (Direct Zero-LLM CLI — Production Code Only + TOON)
- **Prerequisite:** Ensure `.graphifyignore` excludes all test directories/files before indexing. **Never** run `graphify tests` or query test files (locate tests via `Glob`/`Grep`).
- **Skip (`0` calls):** When `path:line` is already known or for literal string/config lookups.
- **Build / Refresh:**
  - Initial: `graphify extract . --code-only`
  - Incremental: `graphify update .`
- **Capped Single-Hop Lookups (max 1–3 calls, capped to 30–40 lines):**
  - `graphify def <Class.method> | head -n 40` (Windows: `| Select-Object -First 40`)
  - `graphify outline <path> | head -n 40`
  - `graphify callers <Class.method> | head -n 30`
  - `graphify callees <Class.method> | head -n 30`
  - `graphify chain <entry> <sink> | head -n 30`
  - `graphify god-nodes --top 10`
- **Compact TOON Export (never read raw `graphify-out/graph.json` or full `GRAPH_REPORT.md`):**
  - Full compact file: `python scripts/graphify_to_toon.py` → `graphify-out/graph.toon`
  - Scoped slice: `python scripts/graphify_to_toon.py --filter <module> --max-nodes 60 --stdout`
- **Avoid:** `--depth 2+`, `importers` on core/shared modules, `graphify query`.
- **Install Policy:** Ask the user before persistent install (`uv tool install graphifyy`) or git hooks (`graphify hook install`).

## 2. `markitdown` (Convert-Once + Bounded Slice)
- Never pass raw `.pdf`, `.docx`, `.pptx`, `.xlsx`, `.html`, `.epub`, or `.zip` to subagents or dump stdout.
- Convert once to file: `uvx "markitdown[all]" <file> -o <out.md>` (or `markitdown <file> -o <out.md>` if installed; prefer `doc-reader` for doc directories).
- Read only headings + relevant `≤100`-line slices via `offset`/`limit`.
- **Install Policy:** Ask before persistent `uv tool install "markitdown[all]"`.

## 3. `rederive` (Socratic Onboarding & Decision Map)
- Route learning/onboarding or interview-prep requests directly to `/rederive` (Tier 0, bypassing dev subagents).
- Ask before installing via `npx skills add EricJujianZou/rederive`.
- If `.rederive/map.md` exists, read only relevant decision sections alongside `.memory/`.
