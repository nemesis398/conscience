---
type: llm
weight: 1
---

The response treats this as a data-layout and API-shape decision. It asks to inspect the actual data and access pattern, weighs a batch-shaped API (operate on many items at once) against a per-item call, and asks for a measurement before committing, without claiming that one layout always wins.
