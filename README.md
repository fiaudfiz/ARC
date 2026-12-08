# ARC

### A lightweight, extensible and generic testing framework for C

**ARC** is an open-source testing framework designed to make testing C applications simpler, more flexible and more reliable.

Its goal is to provide a generic testing infrastructure capable of handling everything from simple assertions to complex data structures, custom comparisons and recursive object graphs.

Rather than imposing knowledge of application-specific types, libtester provides an extensible engine that allows developers to define how their data should be tested.

> Write your tests. Define your types. Let libtester handle the execution.

---

## Table of Contents

- [Overview](#overview)
- [Design Philosophy](#design-philosophy)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Generic Comparison Engine](#generic-comparison-engine)
- [Structure Descriptors](#structure-descriptors)
- [Complex Data Structures](#complex-data-structures)
- [Assertions](#assertions)
- [Test Execution](#test-execution)
- [Error Handling](#error-handling)
- [Project Structure](#project-structure)
- [Build and Installation](#build-and-installation)
- [Usage](#usage)
- [Testing libtester](#testing-libtester)
- [Roadmap](#roadmap)
- [Design Constraints](#design-constraints)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Testing C applications can become increasingly difficult as projects grow in complexity.

Different applications use different structures, data representations, memory layouts and comparison rules.

A testing framework should not need to understand every possible user-defined structure to test it.

**ARC aims to solve this problem through a modular architecture based on generic interfaces, callbacks and user-defined type descriptors.**

The framework is designed to support:

- Primitive types.
- User-defined structures.
- Nested structures.
- Arrays and dynamically allocated memory.
- Linked lists and trees.
- Complex recursive structures.
- Cyclic graphs.
- Custom comparison logic.
- Automated and parametrized tests.

The framework itself is intended to remain independent of the applications using it.

## Design Philosophy

libtester is built around five principles.

### 1. Genericity

The framework must not depend on application-specific data types.

Users should be able to test their own structures without modifying the library.

### 2. Extensibility

The framework must support custom comparators and extensible type descriptions.

Developers should be able to introduce new comparison behaviours without changing the core engine.

### 3. Modularity

Each component should have a clearly defined responsibility.

The test runner, assertion engine, comparison engine and reporting system should remain independent modules.

### 4. Reliability

Testing infrastructure must itself be thoroughly tested.

Memory safety, predictable error handling and well-defined execution behaviour are fundamental requirements.

### 5. Portability

The initial implementation targets Linux, with future support for macOS.

The core library should avoid unnecessary operating-system dependencies.

---

## Key Features

The following features describe the project's intended scope. Implementation status is tracked in the roadmap.

| Feature | Description |
|---|---|
| Test runner | Register and execute test cases |
| Test suites | Organize tests into logical groups |
| Assertions | Validate conditions and expected results |
| Native comparators | Compare primitive C types |
| Custom comparators | Define application-specific comparison logic |
| Type descriptors | Describe user-defined structures |
| Recursive comparison | Compare nested structures |
| Pointer comparison | Support explicit pointer policies |
| Cycle detection | Prevent infinite recursive comparisons |
| Fixtures | Manage test initialization and cleanup |
| Timeout handling | Detect tests that exceed execution limits |
| Isolation | Protect individual tests from crashes |
| Reporting | Generate readable test reports |
| JSON output | Export machine-readable results |
| JUnit XML | Integrate with CI platforms |

---

## Architecture

libtester follows a modular architecture.

Each module handles a specific responsibility and communicates through defined interfaces.

### Core modules

| Module | Responsibility |
|---|---|
| Test Runner | Test registration, suites and execution |
| Assertion Engine | Assertions and validation |
| Comparison Engine | Native and custom comparisons |
| Type Descriptor Engine | User-defined structure descriptions |
| Execution Engine | Isolation, signals and timeouts |
| Reporting Engine | Results, statistics and exports |

### High-level architecture

```text
                  USER APPLICATION
                         |
                         v
                  PUBLIC API
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      TEST RUNNER   ASSERTION ENGINE  DESCRIPTORS
          |              |              |
          |              +------+-------+
          |                     |
          |                     v
          |              COMPARISON ENGINE
          |                     |
          |          +----------+----------+
          |          |          |          |
          |          v          v          v
          |       NATIVE     CUSTOM     RECURSIVE
          |     COMPARATORS COMPARATORS COMPARISON
          |                     |
          +----------+----------+
                     |
                     v
              EXECUTION ENGINE
                     |
                     v
               REPORTING ENGINE
                     |
                     v
                 TEST RESULTS
```

The internal implementation should remain hidden behind the public API.

---

## Generic Comparison Engine

The Comparison Engine is one of the central components of libtester.

It provides three comparison mechanisms.

### Native comparisons

Built-in comparators are provided for common C types.

Examples:

- `int`
- `unsigned int`
- `long`
- `float`
- `double`
- Strings
- Fixed-size arrays

Floating-point comparisons should support configurable tolerances.

### Custom comparisons

Users can provide their own comparison functions.

```c
typedef bool (*tester_compare_fn)(
    const void *actual,
    const void *expected,
    void *user_data
);
```

This allows libtester to compare arbitrary user-defined structures without knowing their internal representation.

The framework is responsible for invoking the callback and handling its result.

### Descriptor-based comparisons

Users can describe their structures through the public descriptor API.

The Comparison Engine can then recursively compare their fields without requiring a custom comparator for every structure.

---

## Structure Descriptors

C does not provide native runtime reflection for inspecting arbitrary structure fields.

libtester therefore uses explicit structure descriptors.

Descriptors provide the metadata required to compare user-defined types.

A descriptor may contain:

- Structure name.
- Total structure size.
- Number of fields.
- Field names.
- Field offsets.
- Field sizes.
- Field types.
- Comparison options.
- References to nested descriptors.

### Example

Consider the following structure:

```c
typedef struct s_player
{
    int health;
    int level;
    float speed;
} t_player;
```

The intended public API will allow users to describe it through macros.

```c
TESTER_STRUCT_DESC(player_desc, t_player,
    TESTER_FIELD_INT(t_player, health),
    TESTER_FIELD_INT(t_player, level),
    TESTER_FIELD_FLOAT(t_player, speed)
);
```

The descriptor is then reusable across multiple tests.

**Note:** This syntax represents the intended API design and may evolve before the first stable release.

### Nested structures

Descriptors should be composable.

```c
typedef struct s_position
{
    float x;
    float y;
} t_position;

typedef struct s_player
{
    int health;
    t_position position;
} t_player;
```

The position descriptor can be reused inside the player descriptor.

This avoids duplicating comparison logic.

### Supported field categories

The planned descriptor system includes:

| Field category | Description |
|---|---|
| Integer | Integer fields |
| Floating point | Float and double fields |
| String | Character strings |
| Structure | Nested structures |
| Array | Fixed-size arrays |
| Pointer | Pointer fields |
| Custom | User-defined comparison |

---

## Complex Data Structures

libtester aims to support comparisons of more complex structures.

### Linked lists

The framework should be able to compare nodes recursively while respecting pointer policies.

### Trees

Binary trees and other recursive structures should be supported through nested descriptors.

### Graphs

Graphs introduce additional challenges because nodes can reference previously visited nodes.

A naive recursive comparison could result in infinite recursion.

libtester therefore plans to implement a comparison context.

### Comparison Context

The context is responsible for maintaining the state of a recursive comparison.

It should track:

- Previously visited object pairs.
- Current recursion depth.
- Maximum recursion depth.
- Maximum number of visited pairs.
- Comparison errors.
- Comparison options.

### Pointer policies

Pointer behaviour must be explicitly defined.

| Policy | Behaviour |
|---|---|
| Identity | Compare memory addresses |
| Shallow | Compare pointer-level information without recursively following the object |
| Deep | Recursively compare pointed objects |

Pointer policies should be declared explicitly for each pointer field.

### Graph comparison

Two graph comparison modes are planned:

**Content comparison**

Compares the values reachable through the graph.

**Topology comparison**

Compares values and graph relationships, including shared references and object correspondence.

Topology comparison is more demanding and requires maintaining mappings between objects.

---

## Assertions

The Assertion Engine provides a consistent interface for validating test results.

Planned assertions include:

| Assertion | Description |
|---|---|
| `TESTER_ASSERT_TRUE` | Assert that a condition is true |
| `TESTER_ASSERT_FALSE` | Assert that a condition is false |
| `TESTER_ASSERT_EQ` | Assert equality |
| `TESTER_ASSERT_NE` | Assert inequality |
| `TESTER_ASSERT_NULL` | Assert a NULL pointer |
| `TESTER_ASSERT_NOT_NULL` | Assert a non-NULL pointer |
| `TESTER_ASSERT_NEAR` | Assert approximate numerical equality |

Two assertion behaviours are planned.

**ASSERT**

Stops the current test immediately after a failure.

**EXPECT**

Records the failure while allowing the current test to continue.

Assertions should report their source file, line number and relevant comparison information.

---

## Test Execution

Tests are organized into suites.

The initial design uses explicit test registration rather than automatic discovery.

This makes test execution predictable and portable.

An illustrative API:

```c
TESTER_TEST(vector_creation)
{
    /* Test implementation */
}

TESTER_TEST(vector_normalization)
{
    /* Test implementation */
}
```

The tests are then explicitly registered with a suite.

The runner is responsible for:

- Executing registered tests.
- Tracking their results.
- Handling failed assertions.
- Recording execution duration.
- Producing final statistics.

---

## Error Handling

Comparison results must distinguish between equality, inequality and execution errors.

A simple boolean is insufficient for complex comparisons.

The planned internal result model is:

```c
typedef enum e_tester_compare_result
{
    TESTER_EQUAL,
    TESTER_NOT_EQUAL,
    TESTER_COMPARE_ERROR
} t_tester_compare_result;
```

This distinction is important.

For example, reaching the maximum recursion depth does not mean two objects are different.

It means the comparison could not be completed under the current configuration.

The framework should preserve this distinction throughout its reporting system.

---

## Project Structure

The proposed repository organization:

```text
libtester/
|
|-- include/
|   |-- libtester.h
|   |-- tester_test.h
|   |-- tester_assert.h
|   |-- tester_compare.h
|   |-- tester_descriptor.h
|   |-- tester_config.h
|
|-- src/
|   |-- core/
|   |-- assertions/
|   |-- comparison/
|   |-- descriptors/
|   |-- execution/
|   |-- reporting/
|
|-- tests/
|   |-- unit/
|   |-- integration/
|   |-- regression/
|
|-- examples/
|   |-- basic/
|   |-- structures/
|   |-- graphs/
|
|-- docs/
|
|-- Makefile
|-- README.md
|-- LICENSE
```

Public headers define the API contracts.

Internal headers and source files contain implementation details and should not be required by library users.

---

## Build and Installation

The initial implementation is intended to use a Makefile-based build system.

The target library format is a static archive:

```text
libtester.a
```

Planned development commands:

```bash
make
make test
make clean
make re
```

The library should be usable without requiring an external testing framework.

The initial target is Linux with GCC and Clang.

macOS support is planned for a later stage.

---

## Usage

The following examples illustrate the intended user experience. They are design examples, not yet a guarantee of the released API.

### Basic test

```c
#include <libtester.h>

TESTER_TEST(addition)
{
    TESTER_ASSERT_EQ(2 + 2, 4);
}
```

### Custom structure comparison

```c
typedef struct s_vector
{
    float x;
    float y;
    float z;
} t_vector;

bool compare_vector(
    const void *actual,
    const void *expected,
    void *user_data
);
```

The user can then provide this comparator to the Comparison Engine.

### Descriptor-based comparison

```c
TESTER_STRUCT_DESC(vector_desc, t_vector,
    TESTER_FIELD_FLOAT(t_vector, x),
    TESTER_FIELD_FLOAT(t_vector, y),
    TESTER_FIELD_FLOAT(t_vector, z)
);
```

The descriptor can be reused to compare multiple vector instances.

---

## Testing libtester

A testing framework must be tested thoroughly.

The library will use itself where appropriate, alongside independent testing tools.

The planned testing strategy includes:

### Unit testing

- Assertion correctness.
- Test registration.
- Comparison primitives.
- Custom callbacks.
- Descriptor validation.
- Recursive comparison.
- Error handling.

### Integration testing

- Multiple test suites.
- Complex structures.
- Nested descriptors.
- Pointer policies.
- Reporting output.
- Complete execution workflows.

### Memory and robustness testing

- AddressSanitizer.
- UndefinedBehaviorSanitizer.
- Valgrind.
- Fuzz testing.
- Invalid descriptors.
- Malformed user inputs.
- Recursive structures and cycles.

### Continuous Integration

GitHub Actions will eventually automate:

- Compilation.
- Unit tests.
- Integration tests.
- Sanitizer checks.
- Regression tests.
- Platform compatibility checks.

---

## Roadmap

The project is currently in the design and specification phase.

| Version | Planned scope | Status |
|---|---|---|
| 0.1 | Core runner and assertions | Planned |
| 0.2 | Native and custom comparators | Planned |
| 0.3 | Structure descriptors | Planned |
| 0.4 | Recursive comparison and cycle detection | Planned |
| 0.5 | Fixtures and execution isolation | Planned |
| 0.6 | JSON and JUnit reporting | Planned |
| 0.7 | Fuzzing and benchmarking extensions | Planned |
| 1.0 | Stable API, documentation and CI | Planned |

The roadmap may evolve as the architecture is validated.

---

## Design Constraints

The initial implementation follows these constraints.

| Category | Target |
|---|---|
| Language | C99 minimum |
| Initial platform | Linux |
| Future platform | macOS |
| Compilers | GCC and Clang |
| Dependencies | No mandatory external dependencies |
| Build system | Make |
| Library format | Static library |
| Public API | Headers and macros |
| Memory ownership | User retains ownership of tested objects |
| Thread safety | No global thread-safety guarantee in the initial version |

### Important limitations

libtester cannot guarantee that arbitrary user-provided pointers are valid.

It cannot automatically discover arbitrary C structure definitions.

Deep comparisons require valid memory and correctly declared descriptors.

The framework does not automatically manage the lifetime of user-owned objects.

These limitations are intentional and should be clearly documented.

---

## Contributing

Contributions are welcome.

Before submitting changes, contributors should:

1. Follow the project's coding conventions.
2. Keep public API changes documented.
3. Add unit tests for new functionality.
4. Add regression tests for fixed bugs.
5. Ensure the project builds successfully.
6. Verify that existing tests continue to pass.

For significant architectural changes, opening an issue or discussing the proposal before implementation is recommended.

### Development principles

- Keep modules independent.
- Avoid unnecessary dependencies.
- Prefer explicit behaviour over hidden mechanisms.
- Document ownership and lifetime rules.
- Test edge cases and failure conditions.
- Maintain compatibility whenever possible.

---

## License

The project license will be specified before the first public release.

---

## Project Status

**Development stage: Design / Pre-alpha**

libtester is currently being designed.

Its public API, internal architecture and module contracts are being established before implementation begins.

Features and examples described in this document represent the intended design and may change during development.

---

**libtester — Making C testing more generic, extensible and accessible.**
