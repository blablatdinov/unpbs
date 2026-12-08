# Trace Cost

Trace Cost (TC) is a static-analysis metric for Python code. It estimates how hard it is
to discover and understand the dependencies of a syntactic unit: a function, a method,
a class, or a module. The analyzer reports lint-style diagnostics with a full
explanation of every contribution, and aggregates results per project.

> **Status.** This document is the specification of the metric. It is
> implementation-independent: the current MVP is a Python prototype that reports raw
> `fan_in` / `fan_out` for functions in one file, and the target implementation is a CLI
> written in Rust with tree-sitter. Every number in this document is provisional until
> calibrated on a real codebase.

## Contents

1. [What Trace Cost measures](#1-what-trace-cost-measures)
2. [Non-goals](#2-non-goals)
3. [Terms](#3-terms)
4. [Units of analysis](#4-units-of-analysis)
5. [Dependency kinds](#5-dependency-kinds)
6. [Formulas](#6-formulas)
7. [Default weights (provisional)](#7-default-weights-provisional)
8. [Project aggregation](#8-project-aggregation)
9. [Diagnostics](#9-diagnostics)
10. [Worked examples](#10-worked-examples)
11. [Known limitations of v1](#11-known-limitations-of-v1)
12. [Open questions](#12-open-questions)
13. [Examples as tests](#13-examples-as-tests)

---

## 1. What Trace Cost measures

Classical fan-in / fan-out counts *how many* dependencies a unit has. Trace Cost counts
*how expensive it is to trace them*. The distinction matters:

```python
def main():
    baz(foo(bar()))       # all three dependencies are visible at the call site
```

```python
def main():
    baz()                 # bar and foo are reached through other units


def baz():
    foo()


def foo():
    bar()
```

Both programs have the same dependency graph. The second one is harder to read, because
a developer has to navigate through three files to learn that `main` depends on `bar`.
Trace Cost assigns a higher transitive cost to the second program and no transitive cost
to the first one.

Two rules follow from this definition:

- **Visible dependencies are cheap.** A call nested inside an expression in the unit's
  own body is a direct dependency. Syntax does not create a navigation cost.
- **Indirection is expensive.** A dependency reached through the body of another unit
  must be traced. Its cost grows with the number of unit boundaries crossed.

TC is a *vector plus a composite*. Each dependency kind has its own submetric, so a
diagnostic can explain why a number went up. The composite `TC` is the weighted sum used
for thresholds and project aggregation.

## 2. Non-goals

Trace Cost is **not** a structural coupling metric and is **not** a replacement for
CBO, RFC, LCOM, or fan-in / fan-out. Those measure the size of a dependency surface;
TC measures the effort of discovering it.

TC does not:

- predict defects or change-proneness;
- measure runtime coupling or actual call frequency;
- analyze third-party code or standard-library internals (the analyzer stops at the
  project boundary);
- replace architectural review, naming, or API design.

A low TC does not guarantee low structural coupling. A high TC does not imply a bug.

## 3. Terms

| Term | Meaning |
| --- | --- |
| **Unit** | A named analysis target: function, method, class, or module. |
| **Symbol** | A named definition that a unit can depend on: function, method, class, module-level name, or protocol. |
| **Edge** | A directed dependency from a unit to a symbol. |
| **Distance** | Number of *unit boundaries* crossed on a path from the analyzed unit to a reached unit. A call in the unit's own body has distance 1, including calls nested inside expressions. |
| **Occurrence** | One syntactic use of a symbol inside one unit. |
| **Direct edge** | Distance 1. |
| **Transitive edge** | Distance ≥ 2, reached through the bodies of other units. |
| **Visible** | Present in the body of the unit under analysis, including nested calls inside expressions. |
| **Protocol** | A `typing.Protocol` or abstract base class used as an annotation. |
| **Unresolved** | A dependency the analyzer cannot statically attribute to a symbol. It contributes 0 to TC and produces a `warning`. |

## 4. Units of analysis

| Unit | Has its own TC | Notes |
| --- | --- | --- |
| Function | yes | Includes top-level functions. |
| Method | yes | Counted independently from its class. |
| Nested function | no | Its dependencies belong to the enclosing unit. A nested function cannot be reached from outside, so it creates no navigation boundary. |
| Class | yes | Its TC is built from inheritance, annotations in its body, and dependencies in its body (decorators, attribute defaults). Methods are **not** aggregated into it: they are separate units. |
| Module | yes | Only when it contains executable top-level code. A file consisting of definitions only has no module TC. |
| Lambda | no | Part of the enclosing unit, direct edges. |
| Comprehension | no | Part of the enclosing unit, direct edges. |

Incoming uses of a unit (its fan-in) are reported in explanations, but they do not
increase that unit's own TC. TC is always computed from the perspective of the unit that
*has* the dependency.

## 5. Dependency kinds

| Kind | Submetric | Trigger | Weight rule |
| --- | --- | --- | --- |
| Call | `tc.call` | Calling a function or method defined in the analyzed project | 1.0 per distinct target, subject to repeat weighting |
| Member call | `tc.call` | `arg.mthd()` where `arg` has an annotation | Same as a call, multiplied by the annotation discount (1.0 concrete, 0.5 protocol) |
| Global | `tc.global` | Reading a module-level name from a different scope | 1.0 per distinct name, subject to repeat weighting |
| Type | `tc.type` | A class/protocol used in a parameter, return, or attribute annotation | 1.0 concrete class, 0.5 protocol, subject to repeat weighting |
| Inheritance | `tc.inherit` | A class deriving from another class | `member_count(ancestor) × β^(d−1)` for every ancestor |
| Transitive | `tc.transitive` | A unit reached through another unit's body | 0 up to `D`, then `k × (d − D)` by default |

Notes on individual kinds:

- **Globals.** There is no discount for `Final`, literals, or enums. Immutability solves
  mutation, but not dependency injection: a module-level value cannot be replaced per
  test or per implementation. A local constant inside the unit is not a dependency.
- **Protocols.** A dependency on a protocol is cheaper than a dependency on a concrete
  class, because it does not bind the unit to one implementation. The discount applies
  to the *annotation edge* and to *member calls through that annotation*. It does not
  remove the edge: `arg.mthd()` is still a dependency on the `TypeA` contract.
- **Inheritance.** A class depends on **all** ancestors, not only its direct parent:
  `C` must uphold `A`'s contract even when `B` is in between. Only members *declared* on
  an ancestor are counted at that ancestor's depth, so one inherited method is not
  charged twice. The class's own methods are separate units and are not charged here.
- **Aliases.** `func = bar; func()` is not recognized as a call to `bar` in v1. See
  [Known limitations](#11-known-limitations-of-v1).
- **Dynamic access.** `importlib.import_module(...)`, `getattr(obj, name)`, `setattr`,
  and similar constructs produce a `warning`. They contribute 0 to TC. While such a
  warning is present, TC is a **lower bound**, not a complete score.

## 6. Formulas

All symbols below are configuration parameters; see
[Default weights](#7-default-weights-provisional).

### 6.1 Repeat weighting

Repeated use of the *same* symbol inside the *same* unit grows sublinearly:

```
w(n) = ln(1 + n) / ln(2)
```

| n | 1 | 2 | 3 | 5 | 10 |
| --- | --- | --- | --- | --- | --- |
| w(n) | 1.00 | 1.58 | 2.00 | 2.58 | 3.46 |

`w(1) = 1`, `w(n) < n`, and each additional occurrence adds less than the previous one.
The exact function is provisional; any monotone function with those three properties
can replace it. Occurrences in *different* units are never merged: if `bar` is called by
both `foo` and `baz`, each unit pays for its own call, and the total grows linearly.

The repeat function applies to call, global, and type edges. It does not apply to
inheritance or transitive edges.

### 6.2 Call coupling

For a unit `U`:

```
tc.call(U) = Σ over distinct direct call targets T:
                 w_call × w(n_U(T)) × discount(T)
```

`discount(T)` is 1.0 when the target is resolved from a concrete class annotation and
0.5 when it is resolved through a protocol. Calls to names defined outside the analyzed
project do not create edges and do not stop analysis of other edges.

### 6.3 Global coupling

```
tc.global(U) = Σ over distinct module-level names G: w_global × w(n_U(G))
```

### 6.4 Type coupling

```
tc.type(U) = Σ over distinct annotated types T: type_weight(T) × w(n_U(T))
```

`type_weight(T)` = 1.0 for a concrete class, 0.5 for a protocol or abstract base class.
Type complexity (mutable versus immutable containers, nesting depth of generic types)
is not yet weighted — see [Open questions](#12-open-questions).

### 6.5 Inheritance coupling

For a class `C`, with ancestors ordered by depth `d ≥ 1`:

```
tc.inherit(C) = Σ over ancestors A at depth d:
                    own_member_count(A) × β^(d − 1) × base_weight(A)
```

`own_member_count(A)` counts members declared directly on `A`, not members inherited by
it. `base_weight(A)` is 0.5 when `A` is a protocol or abstract base class, otherwise
1.0. `β = 1.5` by default. At `d = 1` the multiplier is 1, so the base cost equals the
number of inherited members; deeper ancestors compound exponentially.

Inheritance and transitive calls deliberately use **different** formulas. Inheritance
accumulates obligations (deeper is worse by construction), while transitive calls hide
dependencies (deeper is worse only past an allowed depth). They may diverge further in
future versions, so they must stay separate submetrics.

### 6.6 Transitive coupling

For a unit `U`, let `d_min(U, S)` be the shortest distance from `U` to a unit `S` reached
through the bodies of other units, with `d ≥ 2`. Each reachable `S` is counted once, at
its shortest distance; paths are not enumerated.

```
penalty(d) = 0,                  if d ≤ D
             k × (d − D),        if d > D          (growth = "linear")
             β_t × (d − D),      if d > D          (growth = "exponential")

tc.transitive(U) = Σ over reachable S: penalty(d_min(U, S))
```

Defaults: `D = 2`, `k = 2.0`, `growth = "linear"`. `D` is the allowed decomposition
depth: one or two intermediate units are normal and carry no transitive cost. Past
`D`, cost rises steeply, so deep chains are visible. `growth = "exponential"` is
available as a configuration option.

A transition into a third-party library or an `unresolved` symbol terminates the chain
and emits the warning `chain not traced`. The terminated chain contributes no transitive
cost, but the warning prevents the result from being read as complete.

### 6.7 Composite

```
TC(U) = tc.call(U) + tc.global(U) + tc.type(U) + tc.inherit(U) + tc.transitive(U)
```

All five submetrics are reported even when the composite is below a threshold.

## 7. Default weights (provisional)

These values are placeholders derived from synthetic examples. They are not calibrated
and must not be used as CI gates before calibration on a real codebase.

| Parameter | Symbol | Default | Rationale |
| --- | --- | --- | --- |
| Call weight | `w_call` | 1.0 | Baseline dependency. |
| Global read weight | `w_global` | 1.0 | Same cost as a call: no context, no injection point. |
| Concrete annotation weight | `type_concrete` | 1.0 | Same cost as a call. |
| Protocol annotation weight | `type_protocol` | 0.5 | Decoupled from a concrete implementation. |
| Protocol member-call discount | `member_protocol` | 0.5 | The contract is still a dependency, but a weaker one. |
| Repeat function | `repeat_fn` | `ln(1+n)/ln(2)` | Sublinear within one unit. |
| Inheritance base | `β` | 1.5 | Compounding, but below 2 to avoid explosions. |
| Allowed transitive depth | `D` | 2 | Two levels of indirection are acceptable. |
| Transitive step penalty | `k` | 2.0 | Steep growth past the allowed depth. |
| Transitive growth | `growth` | `linear` | `exponential` available as an option. |

Configuration shape (conceptual; the final format follows the CLI implementation):

```toml
[trace-cost.weights]
call = 1.0
global = 1.0
type_concrete = 1.0
type_protocol = 0.5
member_protocol = 0.5
inheritance_base = 1.5
transitive_allowed_depth = 2
transitive_step_penalty = 2.0
transitive_growth = "linear"
repeat_fn = "log2p1"
```

Thresholds are configured per submetric and for the composite. No calibrated defaults
exist yet; an unconfigured analyzer reports measurements without failing.

## 8. Project aggregation

A project is the set of files reachable from the path passed to the CLI. The analyzer
never enters third-party packages.

For every metric (each submetric and the composite), the project report contains:

- `mean` — average value across all units;
- `max` — highest value and the unit that produced it;
- `count_above_threshold` — number of units that exceeded the configured threshold.

There is deliberately no `sum`: it would make large projects look worse than small ones
regardless of design quality. Classes and their methods are counted as separate units,
but class TC does not include method TC, so no dependency is charged twice.

## 9. Diagnostics

Output follows lint conventions:

```
app/service.py:42:5: TC.transitive = 6.0 (limit 4.0)
  main reaches 2 dependencies indirectly through other units.
    main -> cli.run              distance 1   direct, visible
    cli.run -> service.process   distance 2   allowed
    service.process -> repo.load distance 3   +2.0
    repo.load -> driver.fetch    distance 4   +4.0
  hint: dependencies beyond depth 2 are not visible at the call site.
        Pass them explicitly or flatten the call chain.
```

Every diagnostic contains:

1. file, line, column, submetric, value, and the exceeded limit;
2. the **attribution**: which symbol contributed how much, and at what distance or
   depth;
3. for call chains, the full path from the analyzed unit to the hidden dependency;
4. for inheritance, the ancestor, its depth, and its declared member count;
5. for repeated usage, every occurrence and the marginal weight of each one;
6. for an `unresolved` or dynamic dependency, a `warning` stating that TC is a lower
   bound.

A machine-readable output format is planned; the lint-style text format is normative.

## 10. Worked examples

The numbers below use the provisional defaults. They are illustrative, not golden
values; golden values will be attached to the example fixtures described in
[Examples as tests](#13-examples-as-tests).

### Direct call

```python
def bar():
    return 0


def foo():
    bar()
```

`tc.call(foo) = 1.0`, `TC(foo) = 1.0`. `bar` has no outgoing dependency.

### Repeated call inside one unit

```python
def foo():
    bar() + bar()
```

`tc.call(foo) = w(2) = 1.58`, not `2.0`. A third call would bring it to `2.00`.

### Renaming an alias (known gap in v1)

```python
def foo():
    func = bar
    func() + func()
```

No edge to `bar` is recorded in v1. `func()` is `unresolved` and emits a warning. This
is a real way to lower the reported score and is tracked as an open problem.

### Chain of calls

```python
def bar(): ...
def foo(): bar()
def baz(): foo()
def main(): baz()
```

For `main`: `baz` is a direct edge (1.0), `foo` is at distance 2 (allowed, 0.0), `bar`
is at distance 3 (+2.0). `TC(main) = 3.0`.

### Visible nesting

```python
def main():
    baz(foo(bar()))
```

All three calls are direct: `tc.call(main) = 3.0`, `tc.transitive(main) = 0`. With the
current defaults this happens to equal the chain above; the difference appears on longer
chains. For `main -> a -> b -> c -> d`, the score is `1.0 + 2.0 + 4.0 = 7.0`.

### Inheritance

```python
class A:
    def mthd(self): ...


class B(A):
    def run(self): ...


class C(B):
    def run(self): ...
```

`tc.inherit(B) = 1` (`A` at depth 1: 1 member × 1.5⁰).
`tc.inherit(C) = 1 × 1.5⁰ + 1 × 1.5¹ = 2.5` (`B` at depth 1, `A` at depth 2).

### Concrete class annotation

```python
class A:
    def mthd(self): ...


def foo(arg: A):
    arg.mthd()
```

`tc.type(foo) = 1.0` (edge to `A`) and `tc.call(foo) = 1.0` (member call resolved to
`A.mthd` through the annotation).

### Protocol annotation

```python
class TypeA(typing.Protocol):
    def mthd(self): ...


class A(TypeA):
    def mthd(self): ...


def foo(arg: TypeA):
    arg.mthd()
```

`tc.type(foo) = 0.5` and `tc.call(foo) = 0.5`. The edge points to the `TypeA` contract,
not to `A`; `A` contributes its own inheritance cost.

### Global constant

```python
TIMEOUT = 5


def foo():
    httpx.get('https://example.com', timeout=TIMEOUT)


def bar():
    httpx.get('https://example.com', timeout=TIMEOUT)
```

`tc.global(foo) = 1.0`, `tc.global(bar) = 1.0`. The two reads are in different units and
are not merged. `TIMEOUT` has high fan-in, but fan-in does not raise its own TC.

### Types

```python
def first(arg: tuple[str]) -> int: ...
def second(arg: list[str]) -> dict[int, str]: ...
```

Both annotations create type edges. Mutability and container nesting are not yet
weighted, so `second` is not penalized more than `first` today. This is an explicit
gap, not a design decision — see [Open questions](#12-open-questions).

### Dynamic access

```python
import importlib

module = importlib.import_module('other')
instance = module.A()
```

`warning: unresolvable dynamic access; TC is a lower bound`. No edge to `other.A` is
created.

## 11. Known limitations of v1

These are deliberate scope decisions. They must stay visible so that a future Rust
implementation does not silently invent behavior.

1. **Aliases are not resolved.** Any local name bound to another name is treated as an
   unresolved symbol. Renaming a dependency lowers the reported TC. This is the most
   significant known gap.
2. **No type inference.** `var = bar()` does not propagate `bar`'s return annotation to
   `var`. Uses of `var` therefore do not create a type edge. The note about DTO
   attribution is aspirational, not implemented.
3. **No function values passed as arguments.** `def apply(f): f()` produces an
   unresolved call.
4. **No analysis of third-party code.** The chain ends at the project boundary with a
   `chain not traced` warning.
5. **Dynamic access is unresolvable** and produces a warning instead of a number.
6. **No type-complexity weighting** for mutable containers or nested generics.
7. **Weights and thresholds are uncalibrated.** All concrete numbers are provisional.

Because of (1), (2), and (4), TC must be interpreted as a lower bound whenever the
diagnostics contain `warning`.

## 12. Open questions

- **Repeat function.** `ln(1+n)/ln(2)` is a placeholder. It needs calibration against
  developer judgment: does a second call feel 1.6 times as expensive, or barely more
  expensive than the first?
- **Alias resolution.** At which depth should aliases be followed, and how should
  `partial`, function arguments, and `self.f = bar` be handled? Closing this gap is a
  priority for v2.
- **Type inference.** Should one-step inference from a called function's return
  annotation be added, or should explicit annotations be mandatory?
- **Type complexity.** How should `tuple[str]` differ from `list[str]`, and how should
  nested containers be weighted? Should immutable types receive a discount?
- **Transitive growth.** `linear` versus `exponential` past `D`, and the value of `D`,
  require data from real projects.
- **Inheritance weight.** Whether `β` should depend on the number of methods visible in
  the subclass, and how protocols in base-class position should be treated.
- **Thresholds.** No default should be shipped as a CI gate until it has been measured
  across several codebases of different sizes and domains.

## 13. Examples as tests

The snippets in this document are currently illustrative. The intended arrangement is:

- every snippet that carries a concrete expected score is duplicated in a fixture file
  under `docs/examples/` with a companion expected-results file;
- the fixture ID is referenced from the README so that code and expectation can be
  checked for drift;
- the test runner reads the fixtures and verifies both the submetric values and the
  attribution paths produced in the diagnostics;
- snippets without an expected score stay inline as pure illustration and marked as
  such.

This keeps the README readable while making the specification executable later.
