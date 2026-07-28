

The architecture of **Eye of Horus** is designed around a modular, deterministic, and extensible pipeline. Each subsystem has a clearly defined responsibility, allowing the language, compiler, runtime, and developer tooling to evolve independently while maintaining a coherent execution model.

Rather than treating compilation and execution as isolated stages, Eye of Horus views them as successive transformations of a spatial model.

---

# Architectural Overview

The complete processing pipeline is illustrated below.

```text
                    Source Code
                         │
                         ▼
                 Lexical Analysis
                         │
                         ▼
                      Parser
                         │
                         ▼
         Abstract Spatial Syntax Tree (ASST)
                         │
                         ▼
               Semantic Analysis
                         │
                         ▼
            Intermediate Representation (IR)
                         │
                         ▼
                 Optimization Passes
                         │
                         ▼
                  Runtime Execution
                         │
                         ▼
                    Pulse Engine
                         │
                         ▼
              Spatial State Evolution
```

Each stage performs a single responsibility before handing control to the next component.

---

# High-Level Components

Eye of Horus is composed of several major subsystems.

| Component | Responsibility |
|----------|----------------|
| Lexer | Converts source text into lexical tokens. |
| Parser | Builds the Abstract Spatial Syntax Tree (ASST). |
| Semantic Analyzer | Validates language rules and symbol relationships. |
| Intermediate Representation | Produces a compiler-friendly internal model. |
| Optimizer | Improves performance while preserving semantics. |
| Runtime | Executes spatial programs. |
| Pulse Engine | Synchronizes deterministic execution. |
| Standard Library | Provides reusable language functionality. |
| Tooling | Supports formatting, diagnostics, testing, and documentation. |

---

# Layered Design

Eye of Horus follows a layered architecture.

```text
+--------------------------------------+
| Developer Tools                      |
+--------------------------------------+
| Standard Library                     |
+--------------------------------------+
| Runtime & Pulse Engine               |
+--------------------------------------+
| Intermediate Representation          |
+--------------------------------------+
| Semantic Analysis                    |
+--------------------------------------+
| Parser                               |
+--------------------------------------+
| Lexer                                |
+--------------------------------------+
| Source Code                          |
+--------------------------------------+
```

Each layer communicates only through well-defined interfaces.

This minimizes coupling and simplifies maintenance.

---

# Source Layer

The source layer contains the developer-written program.

Its only responsibility is to express computational intent using the Eye of Horus language.

The compiler is responsible for interpreting this intent.

---

# Lexical Analysis

The lexer converts raw text into a sequence of tokens.

Typical tokens include:

- Identifiers
- Keywords
- Literals
- Operators
- Delimiters
- Attributes
- Annotations

The lexer performs no semantic reasoning. It simply transforms source text into a structured token stream that the parser can understand.

---

# Parsing

The parser transforms the token stream into an **Abstract Spatial Syntax Tree (ASST)**.

Unlike traditional Abstract Syntax Trees, the ASST preserves spatial semantics.

Typical node types include:

- Entity declarations
- Coordinate definitions
- Constraints
- Relationships
- Pulse declarations
- Spatial expressions

The ASST becomes the canonical representation of every program.

---

# Semantic Analysis

Semantic analysis validates program correctness before execution.

Responsibilities include:

- Symbol resolution
- Scope validation
- Type checking
- Coordinate validation
- Relationship verification
- Constraint consistency
- Dependency analysis

Only semantically valid programs continue through the compilation pipeline.

---

# Intermediate Representation

After semantic validation, the compiler transforms the ASST into an **Intermediate Representation (IR)**.

The IR is independent of source syntax and optimized for compiler transformations.

Benefits include:

- Simplified optimization
- Backend independence
- Easier debugging
- Multiple compilation targets
- Stable compiler passes

---

# Optimization Pipeline

Optimization improves execution efficiency while preserving deterministic behavior.

Possible optimization passes include:

- Dead entity elimination
- Constant propagation
- Constraint simplification
- Spatial locality optimization
- Relationship pruning
- Pulse scheduling
- Graph simplification

Every optimization must preserve observable program behavior.

---

# Runtime

The runtime hosts the computational universe.

Primary responsibilities include:

- Entity management
- Spatial indexing
- Coordinate updates
- Relationship tracking
- Resource management
- Constraint evaluation
- State evolution

The runtime executes the optimized intermediate representation rather than interpreting source code directly.

---

# Pulse Engine

The Pulse Engine is the heart of execution.

Each pulse performs the following sequence.

```text
Evaluate Entities
        │
        ▼
Resolve Constraints
        │
        ▼
Update Relationships
        │
        ▼
Move Entities
        │
        ▼
Commit New State
```

Every pulse produces a new deterministic spatial configuration.

---

# Standard Library

The standard library provides reusable language functionality.

Future modules may include:

- Mathematics
- Geometry
- Collections
- Networking
- Time
- Serialization
- Visualization
- Concurrency

Keeping the standard library separate from the compiler core ensures a clean architecture.

---

# Developer Tooling

A modern programming language requires professional tooling.

Planned tools include:

- Formatter
- Linter
- Package Manager
- Documentation Generator
- Language Server
- Debugger
- Profiler
- Test Runner

These tools rely on the same language specification to provide a consistent developer experience.

---

# Extensibility

Every architectural layer is designed to evolve independently.

Possible future extensions include:

- Alternative parsers
- Additional optimization passes
- Multiple runtime implementations
- Plugin-based compiler extensions
- Experimental execution engines
- Alternative code generation backends

The modular architecture minimizes the impact of future changes.

---

# Architectural Principles

The architecture follows several core engineering principles.

| Principle | Description |
|-----------|-------------|
| Single Responsibility | Every subsystem has one clearly defined responsibility. |
| Modularity | Components remain loosely coupled and independently maintainable. |
| Determinism | Execution is fully reproducible. |
| Separation of Concerns | Parsing, compilation, optimization, and execution remain isolated. |
| Extensibility | New capabilities integrate without redesigning the system. |
| Maintainability | Clear interfaces simplify long-term development. |

---

# Long-Term Vision

The architecture is designed to support future research in:

- Distributed execution
- Parallel Pulse Engines
- Heterogeneous hardware acceleration
- GPU-assisted computation
- Visual programming environments
- AI-assisted optimization
- Simulation frameworks
- Large-scale spatial computing

The current architecture intentionally leaves room for these future capabilities.

---

# Summary

Eye of Horus is not simply a compiler.

It is a complete computational ecosystem where language design, compiler engineering, optimization, runtime execution, and spatial reasoning operate together through clearly separated architectural layers.

This modular approach enables long-term maintainability, deterministic execution, and continuous evolution while preserving the core philosophy of spatial-first programming.

---

## Related Pages

- Home
- Getting Started
- Language Concepts
- Spatial Execution Model
- Compiler Architecture
- Memory Model
- Pulse Engine
- Repository Structure

---

## License

Copyright © 2026 Ciprian Ștefan Pleșca.

Licensed under the Apache License 2.0.

See the `LICENSE` file for complete licensing information.

---

## Contributing

Contributions are welcome through GitHub Issues, Discussions, and Pull Requests.

Please review the contribution guidelines before submitting changes.

---

*Eye of Horus is an open research initiative dedicated to advancing the future of spatial programming languages through transparent design, deterministic execution, and community-driven innovation.*