---
orphan: true
---

# Package design

Structure, namespaces and public APIs

## From research code to reusable software

As a software project grows:

- More functionality is added.
- Different parts of the code become interdependent.
- Multiple developers may contribute.
- Users need to discover and access functionality.

A well-designed package structure helps both
developers and users navigate the software.

**Software organisation is a design decision.**

## Anatomy of a Python project

![Project structure](figs/project_structure.png){width=460px}

A distinction between:

- **The project:** everything needed to develop,
  maintain and distribute the software.
- **The importable package:** the Python code and
  associated resources made available for import.

Not everything in a repository needs to be installed
into a user's Python environment.

## Modules, packages and subpackages

![Package hierarchy](figs/package_hierarchy.png){width=500px}

- **Module:** a unit of Python code, commonly a single `.py` file.
- **Package:** a special type of module that can contain
  other modules and packages.
- **Subpackage:** a package contained within another package.

Packages allow us to organise functionality hierarchically.

## An example: Astropy

Astropy organises functionality into subpackages
according to scientific domain.

- `astropy.units` — units and quantities
- `astropy.coordinates` — astronomical coordinates
- `astropy.time` — times and time scales
- `astropy.cosmology` — cosmological models
- `astropy.io` — input and output
- `astropy.table` — tabular data

The package structure helps users discover functionality.

**How might you organise your own software project?**

## Namespaces

A **namespace** is a mapping from names to objects.

Different modules have their own namespaces, allowing
the same name to refer to different objects.

```python
import numpy
import math

numpy.sqrt(4)
math.sqrt(4)
```

Namespaces help us to:

- Avoid naming conflicts.
- Group related functionality.
- Make the origin of objects explicit.

## Importing functionality

Different import statements introduce different names
into the current namespace.

```python
import astropy.units
astropy.units.km
```

```python
import astropy.units as u
u.km
```

```python
from astropy.units import km
km
```

These all access the same object, but introduce
different names into the current namespace.

## The role of `__init__.py`

In a regular Python package, `__init__.py`:

- Identifies a directory as a package.
- Contains code executed when the package is first imported.
- Can populate the package's namespace.

It can be completely empty.

However, we can also use it to deliberately design
how users access functionality within our package.

## Modularisation

**Modularisation** is the process of dividing software
into components with distinct responsibilities.

Two important concepts:

- **Cohesion:** how closely related the functionality
  within a component is.
- **Coupling:** how strongly different components
  depend on one another.

![Cohesion and coupling](figs/cohesion_coupling.png){width=460px}

We generally aim for **high cohesion and low coupling**,
making components easier to understand, test, modify
and reuse.

## What is an API?

An **Application Programming Interface (API)** defines
how other code interacts with our software.

For a Python library, this includes:

- Available functions, classes and methods.
- Import paths.
- Accepted arguments.
- Return values.
- Expected behaviour.

The **public API** is the interface that we intend
users to rely on.

## Interface versus implementation

Consider three possible import paths for the same
functionality:

```python
from astrotools.dynamics.integrators import integrate
```

```python
from astrotools.dynamics import integrate
```

```python
from astrotools import integrate
```

**Which interface would we like to provide to our users?**

The public API need not mirror the internal
organisation of the software.

## Public and internal functionality

Python uses naming conventions to distinguish
public and internal functionality.

```python
def integrate(...):
    ...

def _validate_initial_conditions(...):
    ...
```

A leading underscore indicates that an object is
intended for internal use.

This convention also applies to modules, e.g.
`_validation.py`.

Internal functionality remains accessible, but users
should not rely on it remaining unchanged.

## Refactoring without breaking users

**Refactoring** is the process of improving the internal
structure of software without changing its observable
behaviour.

![Refactoring and the public API](figs/refactoring_public_api.png){width=500px}

A well-designed public API allows us to change the
internal organisation without requiring users to
modify their code.

Automated tests help us verify that the expected
behaviour is preserved.

## Live demo

Let's demo this using the `sequence` package.

````{only} revealjs
```{raw} html
<a href="../../../lectures/08_packaging/walkthrough.html">Walkthrough</a>
```
````

```{only} html and not revealjs
[Walkthrough](walkthrough.md)
```

## Three levels of software organisation

**Project structure**

- How developers organise the project.

**Package structure**

- How Python code is organised into modules and subpackages.

**Public API**

- How users interact with the software.

These three structures are related, but they need not
mirror one another.

## Project requirements

- Organise your source code into logically coherent modules.
- Give individual modules clear responsibilities.
- Define a clear and documented public API.
- Distinguish public from internal functionality.

Your package structure should reflect the nature and
complexity of your software.

**Avoid unnecessary complexity.**

## More resources

- [Python tutorial: Modules](https://docs.python.org/3/tutorial/modules.html)
- [The Python import system](https://docs.python.org/3/reference/import.html)
- [Python Packaging User Guide: src layout vs flat layout](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/)
- [PEP 8: Public and internal interfaces](https://peps.python.org/pep-0008/#public-and-internal-interfaces)
