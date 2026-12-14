# Project Requirements

The project will be assessed based on your GitHub repository (60%) and a final presentation (40%). The repository assessment will be graded across the following 6 categories, with 10 points per category:

| Assessment category | Points |
|---|---:|
| Git, development workflow and continuous integration | 10 |
| Environment management and reproducibility | 10 |
| Documentation and usability | 10 |
| Testing | 10 |
| Code quality and package design | 10 |
| Publishing and sharing research software | 10 |
| **Total** | **60** |

The requirements listed below will guide the assessment. Marks will be awarded taking into account both the fulfilment of the requirements and the quality of their implementation.

Any point marked (*) is optional - you can obtain full marks without fulfilling these. All other points are required, however you are free to choose alternative tools if you prefer. In that case, please explain your choice of tooling when submitting your project.

**Final Submission**: submit a copy of this Project Requirements page to Moodle before the submission deadline (31/01/27), with the following additions:
- a link to the *GitHub release* corresponding to your final submission at the top of the form,
- for each of the requirements listed below, indicate whether they are:
  - [x] fulfilled
  - [~] paritally fulfilled
  - [ ] not fulfilled
- briefly explain any partially fulfilled or unfulfilled requirements. You do not need to provide a written explanation for every fulfilled requirement,
- provide links to relevant evidence where helpful.

Your repository will be assessed as submitted at the deadline, so please ensure that your final release, documentation and any relevant links are accessible.

## git & GitHub

- use Git & GitHub for version control,
- use PR (pull requests) for every new feature, bug fix etc
  - do not commit or push directly to main
  - keep individual PRs *well-scoped* i.e. as small as possible to implement a single useful modification...
- collaborate at least once via GitHub issues & PRs:
  - pick a partner in the class,
  - raise an issue in your repository describing some change you would like to make (keep it simple!)
  - invite a colleague from this class to address the issue,
  - to do this: fork your partner's repo, make the change, raise a PR
  - provide a link to the relevant issue and pull request

## Python environments and dependencies

Your project must be structured as an **installable Python package**, with its
environment and dependencies managed reproducibly.

Requirements:

- **Package structure:** Organize your code as an installable Python package, with
  appropriate `[build-system]` configuration in `pyproject.toml`.
- **Installation:** The package must be installable from a fresh clone using
  `pip install .`, without requiring `uv`.
- **Dependencies:** Declare runtime dependencies in `pyproject.toml`, distinguishing
  them from development dependencies (such as testing and documentation tools).
- **Reproducibility:** Include a lockfile (`uv.lock` or equivalent) in the Git
  repository.
- **Environment isolation:** Use an isolated Python environment for development. Do not
  commit `.venv/` or other generated environments.
- **Documentation:** Provide README instructions explaining how to install and use the
  package, and how to recreate the development environment.

## Documentation

- **README:** Explain what the package does, how to install it, and how to get a first
  result. Include a quick-start example with expected output, alongside the development
  environment instructions above.
- **Docstrings:** Document public functions and classes using a consistent style.
  Explain inputs, outputs, units, and relevant assumptions or restrictions. Include
  defaults and exceptions where useful.
- **Documentation site:** Provide a usage guide and API reference, and publish the site
  online. Publishing will be covered in the later lectures on continuous integration and
  publishing a release; for now, build and inspect the site locally.
- **Worked example:** Include a complete example with the imports, accessible data if
  needed, expected output, and an explanation of the result.

## Testing

- Write automated tests for your Python code using **pytest**.
- Achieve **at least 75% line coverage** across your package, measured using
  `pytest-cov` (or an equivalent coverage tool).
- In your **final presentation**, present one representative test from your test suite.
  Explain what behaviour it checks, why you chose it, and what kind of bug it would
  catch.
- (*) Include executable examples in your docstrings and test them using
  `pytest --doctest-modules`.
- (*) Use **Hypothesis** (or an equivalent tool) for property-based testing.

## Code quality: type hints, formatting, linting

- Add type hints to function and method signatures throughout your codebase. Annotate
  parameters and return values.
- Use Ruff to format and lint your code. Before submitting, run `ruff format --check`
  and `ruff check` from the repository root.
- Use `ty` to type-check your package.
- Implement a (test, format, lint, type-check) routine to run before every pull request. Describe this routine in your documentation.

## Continuous Integration

- a CI workflow which runs automatically on pull requests including:
  - automated checks for formatting, linting and typing,
  - automated execution of your tests,
  - automated checks that your documentation builds successfully,
- tests running on multiple supported Python versions and/or operating systems,
- a protected `main` branch, requiring successful CI checks before merging pull requests

## Package Design

- Organise your source code into logically coherent modules.
- Give individual modules clear responsibilities.
- Define a clear and documented public API.
- Distinguish public from internal functionality.
- **Avoid unnecessary complexity:** don't introduce unwarranted structure

Your package structure should reflect the nature and complexity of your software.

## Publishing and sharing your software

- **Documentation deployment**: Publish your documentation online and automate its deployment using GitHub Actions.
- **Release**: Create a versioned GitHub release with release notes.
- **Citation**: Provide a `CITATION.cff` file containing appropriate citation metadata.
- **Licensing**: Include an appropriate open-source licence.
- **Contribution guidelines**: Explain how others can contribute to your project, either in the `README` or in a separate `CONTRIBUTING.md` file.
- (*) Archive a release using Zenodo and obtain a DOI.
- (*) Publish your package on PyPI.
