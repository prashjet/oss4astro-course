---
orphan: true
---

# Code quality
Linting, formatting, and type hints

## What can we check *before* running the code?

| Check | What does it check? | Tool |
|---|---|---|
| Formatting | Is the layout consistent? | Ruff |
| Linting | Are there likely mistakes, such as undefined names? | Ruff |
| Type checking | Do the types match what the code expects? | ty |

## Why do we do this?

Benefits:

- consistent style makes the code easier to read and changes easier to review,
- linters and type checkers can catch mistakes in code that the tests don’t exercise,
- type hints help readers see what a function expects and what it returns,
- removes friction from developing and using your software

## Live demo

Let's demo this using the `sequence` package

````{only} revealjs
```{raw} html
<a href="../../../lectures/06_code_quality/walkthrough.html">Walkthrough</a>
```
````

```{only} html and not revealjs
[Walkthrough](walkthrough.md)
```

## The Python type-checking game

How well can you reason about Python's type system?

Put your knowledge to the test with an interactive typing
game from Charlie Marsh, the founder of Astral (the team
behind `uv`, `ruff` and `ty`).

[Play the typing game](https://shark.fish/typing-game/)

## Project Requirements

- Add type hints to function and method signatures throughout your codebase. Annotate
  parameters and return values.
- Use Ruff to format and lint your code. Before submitting, run `ruff format --check`
  and `ruff check` from the repository root.
- Use `ty` to type-check your package.
- Implement a (test, format, lint, type-check) routine to run before every pull request. Describe this routine in your documentation.

## AI Coding Agents

Beyond generating code, AI coding agents can:

- Navigate and understand a codebase.
- Modify multiple files.
- Execute commands and inspect their output.
- Write and run tests.
- Iterate on their own implementations.

How does this change the role of the software developer?

## AI in Research Software: resources

- [Institute for Research Software](https://www.software.ac.uk/)
  - series of talks on [Good practice in RS development in the age of AI](https://www.eventbrite.co.uk/cc/good-practice-in-rs-development-in-the-age-of-ai-4885776/?_gl=1*1c5gk9g*_up*MQ..*_ga*MTYyOTMxMzg5NS4xNzk2MDMzMDY1*_ga_TQVES5V6SH*czE3OTYwMzMwNjUkbzEkZzEkdDE3OTYwMzMwNjUkajYwJGwwJGgwJGR5eVlvS2laM3QyUFZYNVJJRU1JM21rV1piaWVKdE8tRVdB)
  - today (30 Nov) at 16:00 CET: [Specifying, Verifying & Scaling Evaluation of AI-Assisted Research Software](https://www.eventbrite.co.uk/e/specifying-verifying-scaling-evaluation-of-ai-assisted-research-software-tickets-2003818411811)
- [Avoiding AI Brain Rot, Miles Cranmer](https://www.youtube.com/watch?v=uXC7OuCas2Q&t=80s)
- [On the state of mathematics and AI, Joseph Newton](https://www.youtube.com/watch?v=mM-j6xI2rsk&t=2760s)
