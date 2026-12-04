---
orphan: true
---

# Walkthrough: Continuous integration

This walkthrough follows the live demo using
[sequence](https://github.com/prashjet/sequence) at commit `f558d8b`, the result of
the code quality lecture. Run shell commands from the repository root.

The commands, filenames and PRs below are for the demo. To follow along, use a
repository you control with that starting commit on its default branch, `main`.
For your own course project, adapt the paths, tools and Python versions to your
package. The project requirements ask you to use PRs for changes, document your
pre-PR routine and publish your documentation. You can use equivalent tools.

## 1. Set up

In the demo checkout, `origin` is the repository where we'll open the PRs. If
you've just cloned your practice repository, start after the `cd` step.

```bash
git clone https://github.com/prashjet/sequence.git
cd sequence
git switch main
git pull --ff-only origin main
git switch -c ci
uv sync --locked
uv run --locked pytest --doctest-modules src/sequence tests
```

The example assumes `origin/main` is at the lecture starting point. If upstream
has moved on, use a practice copy initialized at `f558d8b` so the examples match.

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
update. A release tag such as `@v10.4.2` names a specific release. Pin an
action to its full commit SHA when you want an immutable reference. The version after `@` selects the action,
and the lockfile controls the package dependencies. [GitHub workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · [Astral's GitHub Actions guide](https://docs.astral.sh/uv/guides/integration/github/) · [uv locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/)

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
The demo Sphinx build reports an existing warning about the missing
`_static` directory and still produces the site.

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
GitHub Actions runs formatting, linting, type checks, tests (including
doctests), and the Sphinx build on pull requests to `main`. See the pull
request's Checks tab for results and logs.
```

```bash
./scripts/pre_pr_check.sh
git status --short
```

Review any changes reported by `git status` before committing.

```bash
git add .github/workflows/ci.yml README.md
git commit -m "Run development checks in CI"
git push
```

On the PR, wait for all five steps to pass.

## 5. Investigating a failing workflow

In `src/sequence/__init__.py`, inside `fibonacci`, change the starting values
from `a, b = 0, 1` to `a, b = 0, 2`. Both values are still integers and the
line follows the formatting and lint rules. Which test should catch it?

This is the deliberate failure in the demo. Push it to the open demo PR and
keep the expected values in the tests as they are.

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

## 6. Protecting the main branch

Once the first PR is green, confirm **Files changed** contains the workflow
and README updates. Merge the PR using GitHub's merge controls.

With repository admin access, go to **Settings → Rules → Rulesets** and
select **New ruleset → New branch ruleset**.

1. Give the ruleset a name, such as `Protect main`, set **Enforcement status**
   to **Active**, and target the default branch (`main`).
2. Enable **Require a pull request before merging**. Use zero required
   approvals for the solo demo and leave the bypass list empty.
3. Enable **Require status checks to pass**. Choose **Add checks**, search
   for `Development checks`, select the check reported by GitHub Actions,
   then create the ruleset.

GitHub looks for a recent successful run when offering checks to require.
If the check is missing, verify its exact name on the first PR and get a
fresh successful run on a PR in this repository. [Creating repository rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository) · [Troubleshooting required checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)

Let's try the rule with a small README change. Start from the updated
`main`, then add a sentence under **Development** saying that `sequence`
requires Python 3.13 or newer.

```bash
git switch main
git pull --ff-only origin main
git switch -c document-python-requirement
# Edit README.md.
git add README.md
git commit -m "Document the minimum Python version"
git push -u origin document-python-requirement
```

Open a PR from `document-python-requirement` to `main`. Look at the merge
box while the check is queued or running. GitHub lists the required check
and blocks merging until it passes. Once green, merge the PR.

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
Bracket notation is a compact YAML list. Quoting each version keeps it a
string. GitHub evaluates `${{ matrix.python-version }}` separately for each
job. The setup action uses that input to select Python for uv, overriding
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

Wait for the six test jobs and **Code quality** to pass on the same PR.
Return to **Settings → Rules → Rulesets** and edit `Protect main`. Add
**Code quality** and the six new test checks from GitHub Actions using the
exact names shown on the PR. Remove **Development checks** in the same
edit and save. This changes the rule for all PRs targeting `main`, so finish
the migration before opening other PRs. Return to the matrix PR, confirm
the new required checks are green, then merge it. Future job renames or
matrix changes may require another ruleset update.

## 8. Continuous deployment of documentation

The CI workflow already builds the Sphinx site on PRs. Let's add a second
workflow to publish it after a change reaches `main`.

On GitHub, go to **Settings → Pages**, then under **Build and deployment**
set **Source** to **GitHub Actions**. Use a practice repository with Pages
available on your plan. Set up the workflow below in your checkout.

```bash
git switch main
git pull --ff-only origin main
git switch -c deploy-documentation
```

Create `.github/workflows/docs.yml`:

```yaml
name: Deploy documentation
on:
  push:
    branches:
      - main
permissions: {}
jobs:
  build:
    name: Build site
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@v10.4.2
      - name: Install the project
        run: uv sync --locked
      - name: Build the documentation
        run: uv run --locked sphinx-build -b html docs docs/_build/html
      - name: Upload the site
        uses: actions/upload-pages-artifact@v5
        with:
          path: docs/_build/html
  deploy:
    name: Publish site
    needs: build
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

Under `push`, the branch filter selects commits pushed to `main`, including
merges. The build job packages the generated HTML as a Pages **artifact**,
a bundle of files attached to the workflow run. `needs: build` makes the
deploy job wait for a successful build, and the deploy action reads that
artifact from the run.

Only the build job reads the source. Only the deploy job gets `pages: write`
to publish the site and `id-token: write` to request the short-lived token
Pages uses to verify the deployment. `environment` records the deployment
under `github-pages`. The deploy step's `id` lets the environment link use
the `page_url` output. [Custom GitHub Pages workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) · [Upload Pages artifact](https://github.com/actions/upload-pages-artifact/releases) · [Deploy Pages](https://github.com/actions/deploy-pages/releases)

```bash
git add .github/workflows/docs.yml
git commit -m "Publish Sphinx documentation to GitHub Pages"
git push -u origin deploy-documentation
```

1. Open a PR from `deploy-documentation` to `main`. In **Checks**, find
   **Build the documentation** inside **Code quality**. The PR runs CI and
   the deployment workflow runs after the merge.
2. Merge once the required checks pass. In **Actions → Deploy
   documentation**, open the run for the merge. Check the build and
   publish jobs and find the Pages artifact on the run summary.
3. Open the deployment URL from the run or **Settings → Pages**. Check
   that the home page, API reference and worked example load.

## More resources

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [GitHub Actions workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [Using uv in GitHub Actions](https://docs.astral.sh/uv/guides/integration/github/)
- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)