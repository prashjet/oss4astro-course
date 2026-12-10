---
orphan: true
---

# Walkthrough: Package design

This walkthrough follows the live demo using
[sequence](https://github.com/prashjet/sequence).

## 1. Set up

Start from commit `5cdfee2`, which includes the CI changes from the previous
lecture. Create a branch for the package design demo and install the locked
dependencies with uv.

```bash
git clone https://github.com/prashjet/sequence.git
cd sequence
git switch -c lecture-08-packaging 5cdfee2
uv sync --locked
```

If you already have a checkout, run `git fetch origin` from its repository root,
then run the branch and sync commands above.

Run the existing tests and doctests before changing the package structure.

```bash
uv run --locked pytest --doctest-modules src/sequence tests
```
