# conscience

A [Claude Code](https://claude.com/claude-code) skill that acts as a sparring
partner while you write, review and design code. It flags three temptations,
folklore lines, speculative abstraction and unexamined convenience, and makes
you argue them out before they enter the code.

It is a lens, not a rulebook. Every rule in it can lose the argument on its
merits. Its roots are in Casey Muratori's writing on compression-oriented
programming and reusable components, and the reference files record where the
school's own critics push back.

## When it triggers

- Designing an abstraction, module, helper, interface or option.
- Adding a dependency or adopting a framework.
- Choosing dynamic dispatch or polymorphism.
- Making a memory, data-layout, batching or API-shape decision.
- Reviewing code that smells of premature abstraction or copied config.
- Asking to flag and discuss, spar, or apply "the conscience".

## Install

```text
/plugin marketplace add <path-or-url-of-this-repository>
/plugin install conscience@conscience
```

## Layout

- `skills/conscience/SKILL.md`: the operational summary the agent loads.
- `skills/conscience/reference/`: the full principles, the pattern catalog and
  the lineage and sources.
- `evals/`: trigger cases for the skill's description.

## License

MIT. See `LICENSE`.
