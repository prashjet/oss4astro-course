---
orphan: true
---

# Walkthrough: Continuous integration

This walkthrough follows the live demo using
[sequence](https://github.com/prashjet/sequence).

Run the commands from the repository root. For your own course project, adapt
the paths, tools and Python versions to your package.

## 1. Set up

Let's start `sequence` where we left off after the code quality lecture,
at commit `f558d8b`.

```bash
git clone https://github.com/prashjet/sequence.git
cd sequence
git switch -c ci f558d8b
uv sync --locked
```

If you already have a checkout, run `git fetch origin` and start at `git switch`.
To follow along with the PR demo, clone a practice repository you control with
`main` at `f558d8b`.

Run the existing tests and doctests before adding the workflow.

```bash
uv run --locked pytest --doctest-modules src/sequence tests
```

## 2. Our first GitHub Actions workflow

GitHub Actions are defined in YAML files inside `.github/workflows`. Create this
directory, then create the file `.github/workflows/ci.yml`:

```yaml
name: CI
on:
  pull_request:
    branches:
      - main
jobs:
  checks:
    name: Development checks
    runs-on: ubuntu-latest
    steps:
      - name: Say hello
        run: echo "Hello, world!"
```

YAML uses indentation to group settings. Use spaces and keep keys at the same
level aligned. A dash starts an item in a list, such as a branch or a step.

- The top-level `name` appears in the **Actions** tab. Under `on`, the
  `branches` filter refers to the PR's **base** branch. Opening a PR to
  `main` or pushing a new commit to its branch triggers a run.
- `checks` is the job ID. Its `name` is what we'll see in the GitHub
  interface. `runs-on` selects a hosted Ubuntu runner, and `run` sends a
  command to its shell.

```bash
git add .github/workflows/ci.yml
git commit -m "Add a first CI workflow"
git push -u origin ci
```

On GitHub, open **Pull requests → New pull request**. Set **base** to `main`
and **compare** to `ci`, then create the PR.
Leave it open through section 5.

Open the PR's **Checks** tab and select **Development checks**, or open the
**Actions** tab and select the new **CI** run. Open the **Say hello** step
and find `Hello, world!` in the log. At this point the green check tells us
the command completed successfully.

## 3. Running our tests remotely

Replace `.github/workflows/ci.yml` with the following:

```yaml
name: CI
on:
  pull_request:
    branches:
      - main
permissions:
  contents: read
jobs:
  checks:
    name: Development checks
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@v10.4.2
      - name: Install the project
        run: uv sync --locked
      - name: Run tests and doctests
        run: uv run --locked pytest --doctest-modules src/sequence tests
```

`uses` calls an action. Its `with` block supplies inputs to that action.
Checkout puts the code for the PR on the runner. It needs `contents: read`,
and we tell it to leave no Git credentials behind for later steps. Astral's
setup action installs uv and makes it available on the command path.

`run` executes a shell command. Here uv uses the project's `.python-version`
(`3.13`) and recreates the environment from `uv.lock`, including the default
development dependency group. `--locked` makes uv fail if the lockfile needs
updating. We also pass it to `uv run` so subsequent invocations enforce the same
constraint. Pytest collects the tests in `tests` and the docstring examples in
the package.

Tags such as `@v7` can move when the maintainer publishes a compatible
update. A release tag such as `@v10.4.2` names a specific release.
The version after `@` selects the action,
and the lockfile controls the package dependencies.

[GitHub workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · [Astral's GitHub Actions guide](https://docs.astral.sh/uv/guides/integration/github/) · [uv locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/)

```bash
git add .github/workflows/ci.yml
git commit -m "Run tests and doctests in CI"
git push
```

Return to the same PR, open the new run and expand **Run tests and doctests**.
Compare the pytest summary with the one from your local run.

## 4. Automating our development checks

Last lecture we put five commands in `scripts/pre_pr_check.sh`. Keep that
script for local development. In CI, use `ruff format --check` and `ruff check`
so the runner reports formatting and lint errors without editing the code.
Use the same type-check, test and documentation paths as the local script.

```yaml
name: CI
on:
  pull_request:
    branches:
      - main
permissions:
  contents: read
jobs:
  checks:
    name: Development checks
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@v10.4.2
      - name: Install the project
        run: uv sync --locked
      - name: Check formatting
        run: uv run --locked ruff format --check
      - name: Lint
        run: uv run --locked ruff check
      - name: Check types
        run: uv run --locked ty check src
      - name: Run tests and doctests
        run: uv run --locked pytest --doctest-modules src/sequence tests
      - name: Build the documentation
        run: uv run --locked sphinx-build -b html docs docs/_build/html
```

Replace the workflow with this version. Each check has its own step so we can
see where the job fails. By default, a failed step prevents the later steps
in that job from running.

In the demo package's `README.md`, add this paragraph to **Development →
Pre-PR checks**, after the existing explanation of the local script:

```md
GitHub Actions runs formatting, linting, type checks, tests, and the Sphinx build on pull requests to `main`.
```

This time, before pushing the updated workflow and README, let's run our local pre-PR routine defined last lecture.

```bash
./scripts/pre_pr_check.sh
```

Once the checks pass and you've reviewed any changes, commit the workflow and README.

```bash
git add .github/workflows/ci.yml README.md
git commit -m "Run development checks in CI"
git push
```

On the PR, wait for all five steps to pass.

## 5. Investigating a failing workflow

In `src/sequence/__init__.py`, inside `fibonacci`, change the starting values
from `a, b = 0, 1` to `a, b = 0, 2`. This will provoke a test to fail (namely `test_first_six_terms` in
`tests/test_fibonacci.py`).

Push it to the open demo PR and keep the expected values in the tests as they are.

```bash
git add src/sequence/__init__.py
git commit -m "Demonstrate a failing Fibonacci check"
git push
```

1. On the PR, open **Checks → Development checks** for the latest commit.
2. Check that the formatting, lint and type steps passed. Expand the failed
   **Run tests and doctests** step.
3. Find `test_first_six_terms` in `tests/test_fibonacci.py`. The expected
   list starts `[0, 1, 1, ...]`, but the actual list starts `[0, 2, 2, ...]`.
   The doctest for `fibonacci(6)` should also fail. The documentation step
   is skipped because the test step failed.

Change the line back to `a, b = 0, 1`, then run the checks locally and push:

```bash
./scripts/pre_pr_check.sh
git add src/sequence/__init__.py
git commit -m "Restore the Fibonacci starting values"
git push
```

Check the new run on the PR. A push tests the new commit. The failed run
still appears under **Actions** as a record of what happened.

Once CI passes again after the Fibonacci fix, merge the `ci` pull request
into `main` on GitHub.

## 6. Protecting the main branch

We just waited for CI to pass before merging into main. Right now, that’s a choice. GitHub would also let us merge with failing checks or push directly to main. Let’s use a ruleset to require a pull request and passing CI checks for every change to main.

With repository admin access, go to **Settings → Rules → Rulesets** and
select **New ruleset → New branch ruleset**.

1. Give the ruleset a name, such as `Protect main`, set **Enforcement status**
   to **Active**, and target the default branch (`main`).
2. Enable **Require a pull request before merging**. Use zero required
   approvals for the solo demo and leave the bypass list empty.
3. Enable **Require status checks to pass**. Choose **Add checks**, search
   for `Development checks`, select the check reported by GitHub Actions,
   then create the ruleset.

[Creating repository rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository) · [Troubleshooting required checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)

Let's try the rule with a small README change. Now when we open a PR to `main`, GitHub lists the required check
and blocks merging until it passes. Once green, we can merge the PR.

## 7. Testing in different environments

Our one job uses Ubuntu and the Python version in `.python-version`. Let's
keep formatting, linting, type checking and the Sphinx build together, and
run the tests on more than one Python version.

```bash
git switch main
git pull --ff-only origin main
git switch -c ci-test-matrix
```

Both `pyproject.toml` and `uv.lock` specify `requires-python = ">=3.13"`.
We'll test 3.13, the minimum version, and 3.14. The matrix lists the versions
we exercise in CI. It leaves the package's Python requirement and the
developer default in `.python-version` as they are.

Replace `.github/workflows/ci.yml`:

```yaml
name: CI
on:
  pull_request:
    branches:
      - main
permissions:
  contents: read
jobs:
  quality:
    name: Code quality
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@v10.4.2
      - name: Install the project
        run: uv sync --locked
      - name: Check formatting
        run: uv run --locked ruff format --check
      - name: Lint
        run: uv run --locked ruff check
      - name: Check types
        run: uv run --locked ty check src
      - name: Build the documentation
        run: uv run --locked sphinx-build -b html docs docs/_build/html
  tests:
    name: Tests (Python ${{ matrix.python-version }})
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.13", "3.14"]
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@v10.4.2
        with:
          python-version: ${{ matrix.python-version }}
      - name: Install the project
        run: uv sync --locked
      - name: Run tests and doctests
        run: uv run --locked pytest --doctest-modules src/sequence tests
```

`strategy.matrix` expands the testing job into one job per listed version.
GitHub evaluates `${{ matrix.python-version }}` separately for each
job, and the setup action uses that input to select Python for uv, overriding
the default from `.python-version`. `fail-fast: false` lets the other test
jobs finish if one fails.

The quality and test jobs can run in parallel. Each runs on its own hosted
runner with a fresh workspace, so each needs its own checkout and environment.
[GitHub matrix guide](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations) · [Astral's Python matrix example](https://docs.astral.sh/uv/guides/integration/github/#multiple-python-versions)

```bash
git add .github/workflows/ci.yml
git commit -m "Test multiple Python versions in CI"
git push -u origin ci-test-matrix
```

Open a PR from `ci-test-matrix` to `main`. In **Checks**, find **Code quality**
and the two Python test jobs. The merge box can still show **Development
checks** as expected because the ruleset still requires it. We'll update
the ruleset after the final set of jobs has reported.

### Add operating systems

In the `tests` job, replace the settings from `name` through `matrix` with
the following excerpt. Keep the existing `steps` below it and leave the
`quality` job on Ubuntu.

```yaml
    name: Tests (${{ matrix.os }}, Python ${{ matrix.python-version }})
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.13", "3.14"]
        os: [ubuntu-latest, macos-latest, windows-latest]
```

GitHub creates a job for every combination, so two versions and three
operating systems give us six test jobs. Each uses the same lockfile, and uv
selects the locked dependencies and distributions for that environment.

```bash
git add .github/workflows/ci.yml
git commit -m "Exercise the test suite on Linux, macOS, and Windows"
git push
```

Once the new checks pass, edit `Protect main` under **Settings → Rules → Rulesets**.
Replace **Development checks** with **Code quality** and the six **Tests (…)**
checks shown on the PR. Save the ruleset, then merge the PR once GitHub shows
all required checks have passed.

## 8. More resources

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [GitHub Actions workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [Using uv in GitHub Actions](https://docs.astral.sh/uv/guides/integration/github/)
- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
