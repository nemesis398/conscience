# conscience

A sparring partner while you design code. It asks whether a line or an abstraction is really needed. A skill for [Claude Code](https://claude.com/claude-code).

## Why

Some code gets in without anybody having decided it: a line copied because it was always there, an abstraction for a second case that never comes, a framework for one small job. conscience flags these three, folklore lines, speculative abstraction and unexamined convenience, and makes you argue them out first.

It's a lens, not a rulebook. Every rule in it can lose the argument. Its roots are in Casey Muratori's writing on compression-oriented programming and reusable components, and the reference files record where the school's own critics push back.

## An example

> I want to pull in a 40 MB framework to parse one YAML key in a script. Flag and discuss the dependency before I add it.

From the answer:

> You need one key from one YAML file, in one script. That is a single use. A framework is built for the customer who has not arrived. […] Standing question: what is the second occurrence?
>
> I am not objecting on speed. […] The cost that survives is comprehension and lock-in: […]
>
> If the framework is already part of the project, or the team already knows it, the incremental cost is near zero and consistency wins.

It argues, and it says where it would lose. This is one of the cases in [evals/](evals), and the quote is the skill's real answer, shortened.

## When it triggers

- Designing an abstraction, module, helper, interface or option.
- Adding a dependency or adopting a framework.
- Choosing dynamic dispatch or polymorphism.
- Making a memory, data-layout, batching or API-shape decision.
- Reviewing code that smells of premature abstraction or copied config.
- Asking to flag and discuss, spar, or apply "the conscience".

## Install

```text
/plugin marketplace add nemesis398/conscience
/plugin install conscience@conscience
```

## Layout

- `skills/conscience/SKILL.md`: the operational summary the agent loads.
- `skills/conscience/reference/`: the full principles, the pattern catalog and
  the lineage and sources.
- `evals/`: trigger cases for the skill's description.

## License

[MIT](LICENSE)
