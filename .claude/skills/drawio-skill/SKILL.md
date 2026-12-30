---
name: drawio-skill
description: "Generate .drawio XML diagrams and export editable PNG/SVG/PDF via the local draw.io CLI."
disable-model-invocation: true
---
# Draw.io Diagrams

Generate `.drawio` XML files and export locally via the draw.io CLI (`-x -e` embeds editable XML; use `.drawio.png` / `.drawio.svg`). For detailed XML structure, layout rules, and CLI flags, read targeted slices of `references/full-guide.md`.

## When to Use vs. Route Elsewhere
- **Use for:** Architecture, network, UML, ERD, swimlanes, or diagrams needing branded/cloud shapes and editable PNG/SVG/PDF exports.
- **Route elsewhere:** Casual whiteboard sketches → Excalidraw; git-native Markdown diagrams → Mermaid.

## Bundled Resources (Read On Demand Only)

| Resource | When to Read / Run |
| :--- | :--- |
| `references/diagram-types.md` | Specific diagram conventions (ERD, UML, sequence, architecture, ML/DL, flowchart) |
| `references/shapes.md` + `scripts/shapesearch.py` | Official `style=` lookup across 10k+ AWS/Azure/GCP/K8s/Cisco/UML/BPMN/ER shapes |
| `scripts/aiicons.py` | AI/LLM brand logos (`--embed` to inline) |
| `references/autolayout.md` | Large/layout-heavy diagrams (>15 nodes) via Graphviz autolayout |
| `scripts/{py,js,go,rust}imports.py` · `pyclasses.py` | Extract code import graphs or Python class hierarchies for autolayout |
| `scripts/validate.py` | Fast structural lint (dangling edges, duplicate IDs, broken parents, overlaps) |
| `scripts/repair_png.py` | Run after every `-e` PNG export to fix draw.io's truncated IEND chunk |
| `scripts/encode_drawio_url.py` | Browser-fallback diagrams.net URL (`--edit`) if CLI is unavailable |
| `references/style-presets.md` · `style-extraction.md` | Custom style presets |
| `references/troubleshooting.md` | Export failures or rendering glitches |

## Quick CLI Export
```bash
# Linux / macOS: `drawio` | Windows: `"C:\Program Files\draw.io\draw.io.exe"`
drawio -x -f png -e -s 2 -b 20 -o out.drawio.png diagram.drawio
python scripts/repair_png.py out.drawio.png
```
