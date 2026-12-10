---
orphan: true
---

# Walkthrough: Package design

This walkthrough follows the live demo using [sequence](https://github.com/prashjet/sequence).

We will reorganise an existing package while maintaining its public interface. Along the way, we will deliberately introduce more structure than is necessary for such a small package, in order to explore the mechanics of modules, subpackages and imports.

## 1. Set up

Start from commit `5cdfee2`, which includes the CI changes from the previous lecture. Create a branch for the package design demo and install the locked dependencies with uv.

```bash
git clone https://github.com/prashjet/sequence.git
cd sequence
git switch -c lecture-08-packaging 5cdfee2
uv sync --locked
```

If you already have a checkout, run `git fetch origin` from its repository root, then run the branch and sync commands above.

Run the existing tests and doctests before changing the package structure.

```bash
uv run --locked pytest --doctest-modules src/sequence tests
```

## 2. Explore namespaces and imports

Our package currently defines three sequence generators directly in `src/sequence/__init__.py`: `even`, `geometric` and `fibonacci`.

Start an interactive Python session from the project root:

```bash
uv run python
```

```python
import sequence
import sys

print(sequence.__file__)
print(*sys.path, sep="\n")
```

`__file__` tells us where the imported package came from. `sys.path` contains locations used by Python's path-based import mechanism. Our editable installation makes the source package available without having to copy it into the environment every time we edit it. Editable installations can use path entries or other import mechanisms, depending on the build backend.

What names are available in the package's namespace?

```python
print([name for name in vars(sequence) if not name.startswith("_")])
```

`vars(sequence)` gives us the dictionary of names in the module's namespace. Now compare:

```python
from sequence import fibonacci
from sequence import fibonacci as fib

print(sequence.fibonacci(6))
print(sequence.fibonacci is fibonacci)
print(fibonacci is fib)
```

These imports bind different names in our current namespace, but the names refer to the same function object.

Exit Python with `exit()`.

## 3. Module execution and caching

Add the following temporary statement immediately after the module docstring in `src/sequence/__init__.py`:

```python
print("Initialising sequence")
```

Start a fresh session with `uv run python`.

```python
import sequence
import sequence
```

**Predict:** how many times will the message appear?

Python normally executes a module's code only on its
first import. The module is then cached and reused
by subsequent imports.

This means that changes to the source code may not
be reflected in an already running Python session.

Remove the temporary print statement and exit the
Python session. Use fresh sessions in the following
sections whenever testing changes to imports.

## 4. Separate package initialisation from implementation

At present, importing `sequence` executes the file containing all three generators. Let's separate the implementation from the package initialisation.

Create `src/sequence/generation.py`. Move the three existing function definitions, including their complete docstrings, into this file. Keep the package docstring in `__init__.py`, but temporarily remove the function definitions from it.

Our structure is now:

```text
src/
└── sequence/
    ├── __init__.py
    ├── analysis.py
    ├── generation.py
    └── py.typed
```

In a fresh Python session:

```python
import sequence
print([name for name in vars(sequence) if not name.startswith("_")])

from sequence.generation import fibonacci
print(fibonacci(6))
```

Now try:

```python
from sequence import fibonacci
```

This is expected to raise `ImportError`. A package does not automatically expose every function defined in its submodules.

Run the original test suite from the terminal after exiting Python:

```bash
uv run --locked pytest --doctest-modules src/sequence tests
```

We expect failures or collection errors because we have broken the existing public import paths. Moving the code alone has not yet achieved a behaviour-preserving refactoring.

### Restore the public API

Edit `src/sequence/__init__.py` so that it retains its package docstring and includes:

```python
from .generation import even, fibonacci, geometric

__all__ = ["even", "fibonacci", "geometric"]
```

This is **re-exporting**: the function objects are defined in one module, but names referring to them are also made available in another namespace.

In a fresh session:

```python
from sequence import fibonacci
from sequence.generation import fibonacci as fib

print(fibonacci is fib)
print(fibonacci(6))
```

The original import path works again. `__all__` declares the names used by `from sequence import *` and helps communicate our intended public interface. It does not prevent explicit access to other names.

Exit Python and run the tests again. They should now pass.

## 5. Imports between modules

Inspect the input validation in `geometric` and `fibonacci`. Both reject non-integer values (including booleans) and negative integers. They differ slightly in their exception messages. The `even` function has different behaviour and should remain unchanged.

We could simply extract a helper in `generation.py`. To demonstrate imports between modules, however, create `src/sequence/_validation.py` instead:

```python
def _validate_n(n: int, *, punctuation: str = "") -> None:
    """Check that n is a non-negative integer, excluding bool."""
    if not isinstance(n, int) or isinstance(n, bool):
        raise TypeError(f"n must be an integer{punctuation}")
    if n < 0:
        raise ValueError(f"n must be non-negative{punctuation}")
```

In `generation.py`, add an import at the top (after the module docstring, if present):

```python
from ._validation import _validate_n
```

Replace only the existing validation blocks in the two functions:

- In `geometric`, use `_validate_n(n, punctuation=".")`.
- In `fibonacci`, use `_validate_n(n)`.

Leave the remaining function bodies and docstrings unchanged. The punctuation parameter is only needed to preserve the original error messages during this exercise; we might choose to standardise those messages in a separate change.

We now have:

```text
src/
└── sequence/
    ├── __init__.py
    ├── _validation.py
    ├── analysis.py
    ├── generation.py
    └── py.typed
```

### Absolute versus relative imports

The import we just used is relative to the current package:

```python
from ._validation import _validate_n
```

An equivalent absolute import is:

```python
from sequence._validation import _validate_n
```

Both work when the module is imported as part of the installed package. The relative form expresses the relationship between the sibling modules; the absolute form spells out the package name.

Try both forms, retaining the relative import afterwards. Run the tests again.

### Public and internal names

A leading underscore communicates that a module or function is intended for internal use. It is a convention, not a restriction enforced by Python.

In a fresh Python session:

```python
from sequence._validation import _validate_n

_validate_n(3)
```

Although the helper remains accessible, the leading underscore indicates that it is intended for internal use.

## 6. Introduce a subpackage

For this small library, a single generation module would be sufficient. Nevertheless, let's explore how to introduce another level of organisation.

Rename `generation.py` temporarily to a file outside `src/sequence/`, then create a directory called `generation` inside `src/sequence/`. Move the existing `even` and `geometric` definitions (with their docstrings) into `generation/elementary.py`, and `fibonacci` into `generation/recursive.py`. Here, `recursive` refers to the sequence's recurrence relation, not the implementation using recursion.

Do not leave both `generation.py` and the `generation/` directory in the package. Remove the temporary copy once the move is complete.

Add a docstring and the following import to both new modules (only `geometric` uses the helper in `elementary.py`):

```python
from .._validation import _validate_n
```

The first dot refers to the current package (`sequence.generation`); two dots refer to its parent (`sequence`).

Create `generation/__init__.py`:

```python
"""Sequence generation functions."""

from .elementary import even, geometric
from .recursive import fibonacci

__all__ = ["even", "fibonacci", "geometric"]
```

Our top-level `sequence/__init__.py` does not need to change. Its import from `.generation` now refers to a subpackage rather than a single module.

The final structure is:

```text
src/
└── sequence/
    ├── __init__.py
    ├── _validation.py
    ├── analysis.py
    ├── generation/
    │   ├── __init__.py
    │   ├── elementary.py
    │   └── recursive.py
    └── py.typed
```

In a fresh Python session, check the three import paths:

```python
from sequence import fibonacci
from sequence.generation import fibonacci as fib
from sequence.generation.recursive import fibonacci as implementation

print(fibonacci is fib is implementation)
print(fibonacci(6))
```

The same function is available through multiple namespaces. Notice how the public import path is independent of the location of the implementation.

Inspect the loaded modules:

```python
import sys

print([name for name in sys.modules if name.startswith("sequence")])
```

Importing the top-level package executes the re-export statements, which in turn load the subpackage and its implementation modules.

**Discussion:** have we improved the design by introducing a subpackage? For this example, probably not. We are demonstrating the mechanics so that we can use them when they are warranted in larger projects.

## 7. Circular imports

Our current dependency direction is straightforward: the package initialisers import the generators, and the generators import the validation helper.

Temporarily add this statement near the top of `generation/recursive.py`:

```python
from sequence import fibonacci
```

What happens when we try to import `sequence` in a fresh session?

```bash
uv run python -c "import sequence"
```

An import error is expected: the top-level package is still being initialised, and its `fibonacci` name has not yet been bound. The import chain has come back to a partially initialised package.

Remove the temporary import and try again. A useful design principle is to let implementation modules import the dependencies they actually need, rather than importing them through an API that is itself constructed from those modules. Not every circular import fails, but cycles can make initialisation order difficult to reason about.

## 8. Verify the refactoring

Run the quality-check script developed in the preceding lectures.

```bash
./scripts/pre_pr_check.sh
```

We have substantially changed the internal organisation
of our package, but our existing tests should still pass
without modification. We've changed the internal structure of our package without requiring users to change their code.

Also inspect the generated documentation to ensure that
the public API is still presented as intended.

Once the checks pass and you've reviewed your changes, commit them, open a pull request and merge it into main once the CI checks pass.

## More resources

- [Python tutorial: Modules](https://docs.python.org/3/tutorial/modules.html)
- [The Python import system](https://docs.python.org/3/reference/import.html)
- [PEP 8: Public and internal interfaces](https://peps.python.org/pep-0008/#public-and-internal-interfaces)
- [IPython autoreload](https://ipython.readthedocs.io/en/stable/config/extensions/autoreload.html)
- [Python Packaging User Guide: src layout vs flat layout](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/)
- [Martin Fowler: Definition of refactoring](https://martinfowler.com/bliki/DefinitionOfRefactoring.html)
