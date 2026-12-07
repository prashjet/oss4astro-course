---
orphan: true
---

# Continuous integration

## Our development workflow so far

Before opening a pull request, we perform a number of checks:

- format the code,
- lint the code,
- check the types,
- run the tests,
- build the documentation.

Last week, we grouped these commands into a script to make
this process easier.

**What are the limitations of this approach?**

## Limitations of manual checks

- Contributors might forget to run the checks.
- Contributors might ignore failing checks.
- Contributors might have different development environments.
- Passing checks on one machine does not guarantee passing
  checks on another.
- Changes that work on separate branches might be incompatible
  when combined.

**Can we automate this process?**

## Continuous integration (CI)

Continuous integration is a software development practice in
which contributors integrate small, frequent changes into a
shared codebase, using automated checks to detect problems early.

![Continuous integration](figs/continuous_integration.png)

The objectives are to:

- detect problems as early as possible,
- reduce the manual effort required to integrate contributions,
- maintain a working shared codebase.

## What can we automate?

| Tool | Check |
| --- | --- |
| `ruff format --check` | Code formatting |
| `ruff check` | Linting |
| `ty check` | Type checking |
| `pytest` | Software behaviour |
| `sphinx-build` | Documentation builds |

We can also run these checks in different environments:

- different operating systems,
- different Python versions,
- different dependency versions.

## GitHub Actions

[GitHub Actions](https://docs.github.com/en/actions) is an
automation platform integrated into GitHub.

It allows us to automatically execute commands on remote
machines in response to events in our repository.

Examples of events:

- opening or updating a pull request,
- pushing commits to a branch,
- publishing a release.

Although commonly used for CI, GitHub Actions is a
general-purpose automation platform.

## Anatomy of a workflow

![Anatomy of a workflow](figs/workflow_anatomy.png)

| Term | Meaning |
| --- | --- |
| Event | Something that triggers a workflow |
| Workflow | An automated process |
| Job | A collection of steps |
| Runner | The machine executing a job |
| Step | An individual operation within a job |
| Action | A pre-written task that can be used as a step in a workflow. |

## Live demo

Let's demo this using the `sequence` package.

````{only} revealjs
```{raw} html
<a href="../../../lectures/07_continuous_integration/walkthrough.html">Walkthrough</a>
```
````

```{only} html and not revealjs
[Walkthrough](walkthrough.md)
```

## Project requirements

- a CI workflow which runs automatically on pull requests including:
  - automated checks for formatting, linting and typing,
  - automated execution of your tests,
  - automated checks that your documentation builds successfully,
- tests running on multiple supported Python versions and/or operating systems,
- a protected `main` branch, requiring successful CI checks before merging pull requests
