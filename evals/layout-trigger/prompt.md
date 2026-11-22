---
max_turns: 4
allowed_tools: [Skill]
---

We store each particle as an object with position, velocity, color, an `alive` flag and a pointer to its emitter, and update them in a loop of 500k per frame. I am about to design the new batch API for it: one `update(Particle&)` call per particle. How should the data and the API be shaped?
