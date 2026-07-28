<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Architecture</h1><p>The architecture of <strong>Eye of Horus</strong> is designed around a modular, deterministic, and extensible pipeline. Each subsystem has a clearly defined responsibility, allowing the language, compiler, runtime, and developer tooling to evolve independently while maintaining a coherent execution model.</p><p>Rather than treating compilation and execution as isolated stages, Eye of Horus views them as successive transformations of a spatial model.</p><hr><h1>Architectural Overview</h1><p>The complete processing pipeline is illustrated below.</p><pre><code class="language-text">                    Source Code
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
</code></pre><p>Each stage performs a single responsibility before handing control to the next component.</p><hr><h1>High-Level Components</h1><p>Eye of Horus is composed of several major subsystems.</p>
Component | Responsibility
-- | --
Lexer | Converts source text into lexical tokens.
Parser | Builds the Abstract Spatial Syntax Tree.
Semantic Analyzer | Validates language rules and symbol relationships.
Intermediate Representation | Produces a compiler-friendly internal model.
Optimizer | Improves performance while preserving semantics.
Runtime | Executes spatial programs.
Pulse Engine | Synchronizes deterministic execution.
Standard Library | Provides reusable language functionality.
Tooling | Supports formatting, diagnostics, testing, and documentation.

<hr><h1>Future Architecture</h1><p>The long-term roadmap envisions additional capabilities, including:</p><ul><li><p>distributed pulse execution</p></li><li><p>heterogeneous hardware acceleration</p></li><li><p>parallel spatial scheduling</p></li><li><p>visual programming interfaces</p></li><li><p>plugin-based compiler extensions</p></li><li><p>multiple compilation targets</p></li><li><p>integrated simulation environments</p></li></ul><p>These enhancements build upon the existing modular architecture without altering its core principles.</p><hr><h1>Summary</h1><p>Eye of Horus is not a monolithic compiler but a collection of specialized systems working together to transform spatial programs into deterministic computational worlds.</p><p>Each layer contributes to a clear separation between language design, compilation, optimization, and execution, providing a foundation that can scale from research prototypes to production-quality implementations.</p><hr><h2>Related Pages</h2><ul><li><p>Home</p></li><li><p>Getting Started</p></li><li><p>Language Concepts</p></li><li><p>Spatial Execution Model</p></li><li><p>Compiler Architecture</p></li><li><p>Memory Model</p></li><li><p>Pulse Engine</p></li><li><p>Repository Structure</p></li></ul><hr><p><em>The architecture described in this document represents the conceptual foundation of Eye of Horus. While implementation details may evolve, the guiding principles of modularity, determinism, and spatial computation remain central to the project’s vision.</em></p></body></html><!--EndFragment-->
</body>
</html>