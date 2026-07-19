# AssetBrain — Unified Asset & Operations Brain

**ET AI Hackathon 2026 — Problem Statement 8: AI for Industrial Knowledge Intelligence**

AssetBrain is a prototype AI-powered Industrial Knowledge Intelligence platform. It ingests
heterogeneous plant documents (engineering drawings, work orders, safety SOPs, regulatory
clauses, inspection reports, OEM manuals) and makes their collective intelligence queryable,
actionable, and continuously grounded with citations — across four cooperating agents:

1. **Expert Knowledge Copilot** — RAG-style chat over the document corpus, every answer cited.
2. **Maintenance & RCA Agent** — fuses work orders + sensor trend + OEM guidance into a root-cause recommendation.
3. **Quality & Compliance Intelligence** — maps live plant state against OISD / Factory Act / PESO requirements.
4. **Knowledge Graph** — visualises the entities and relationships extracted from the corpus.

## Running the prototype

No build step, no dependencies, no API key required — it runs entirely in the browser on a seeded
6-document industrial corpus using a lightweight client-side retrieval engine that stands in for a
production vector index.

```bash
# Just open it
open index.html          # macOS
xdg-open index.html      # Linux
# or double-click index.html / drag it into any browser
```

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Repository contents

```
index.html                          Working prototype (single-file, self-contained)
assets/architecture.svg / .png      Reference architecture diagram
AssetBrain_Solution_Document.docx   Detailed solution document
AssetBrain_Deck.pptx                Presentation deck
build_docx.js / build_pptx.js       Scripts used to generate the document & deck
```

## What's real vs. simulated in this prototype

This is a hackathon-stage prototype, built to demonstrate the *reasoning and fusion logic*, not a
production RAG stack:

- **Real:** the retrieval scoring, citation attribution, RCA fusion logic, and compliance-gap
  derivation all execute live in the browser against the seed corpus — nothing is a canned screen
  recording.
- **Simulated for demo purposes:** the seed corpus is 6 hand-written documents rather than a
  live document management system; retrieval uses keyword-overlap scoring rather than a
  vector index + LLM. Section 5–6 of the solution document lays out the production swap-in
  (Claude API + vector store + knowledge graph) in full.

## Demo video script (3–4 minutes)

A suggested walkthrough for the required demo video, recorded directly from `index.html`:

**0:00–0:30 — The problem.** State the core numbers: 35% of time lost searching for information
that already exists, 18–22% of unplanned downtime traced to incomplete equipment history, and the
retiring-engineer knowledge cliff. One sentence: "The data exists — the intelligence layer that
connects it doesn't."

**0:30–1:15 — Knowledge Copilot tab.** Ask "Is Compressor C-3 compliant with OISD-118?" live.
Point out: the answer is grounded in two specific cited documents, shows a confidence score, and
flags a real compliance gap the user didn't explicitly ask about.

**1:15–2:15 — Maintenance & RCA tab.** Show the vibration trend crossing the rated limit, click
"Run RCA Fusion," and narrate how it combines four separate signals (sensor trend, work-order
note, OEM rule, inspection history) into one root-cause conclusion with a concrete recommendation
tied to the OEM overhaul window.

**2:15–2:50 — Compliance tab.** Show the auto-flagged OISD-118 RCA-due row and explain this is
the *same* underlying event from the RCA tab — demonstrating that the four agents share one
knowledge graph rather than working in isolation.

**2:50–3:15 — Knowledge Graph tab.** Briefly show the entity graph and explain this is what powers
retrieval and fusion across all three other tabs.

**3:15–3:45 — Architecture + close.** Cut to the architecture diagram, name the five layers in one
breath, and close on the production roadmap (real plant pilot → live SCADA integration →
multi-plant rollout).

## License

Built for ET AI Hackathon 2026 submission purposes.
