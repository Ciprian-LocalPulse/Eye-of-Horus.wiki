<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1><p>Welcome to <strong>Eye of Horus</strong>.</p><p>This guide introduces the project structure, development workflow, and the recommended setup for contributors and researchers.</p><hr><h1>Before You Begin</h1><p>Eye of Horus is currently an experimental programming language under active development.</p><p>The project focuses on language research, compiler engineering, runtime architecture, and spatial computation. Features and APIs may change as the language evolves.</p><p>A basic understanding of the following topics is recommended:</p><ul><li><p>Rust</p></li><li><p>Git and GitHub</p></li><li><p>Compiler fundamentals</p></li><li><p>Programming language concepts</p></li><li><p>Command-line development</p></li></ul><hr><h1>Clone the Repository</h1><p>Clone the repository using Git:</p><pre><code class="language-bash">git clone https://github.com/&lt;organization&gt;/eye-of-horus.git
cd eye-of-horus
</code></pre><hr><h1>Project Structure</h1><pre><code>eye-of-horus/
│
├── compiler/
├── runtime/
├── parser/
├── lexer/
├── standard-library/
├── examples/
├── tests/
├── docs/
├── assets/
├── scripts/
└── Cargo.toml
</code></pre><p>Each directory has a dedicated responsibility.</p>
Directory | Purpose
-- | --
compiler | Core compiler implementation
parser | Source code parser
lexer | Lexical analysis
runtime | Pulse execution engine
standard-library | Built-in language functionality
examples | Example programs
tests | Automated test suite
docs | Technical documentation
assets | Images and supporting files

<hr><h1>Keeping Your Fork Updated</h1><pre><code class="language-bash">git remote add upstream https://github.com/&lt;organization&gt;/eye-of-horus.git

git fetch upstream

git checkout main

git merge upstream/main
</code></pre><hr><h1>Recommended Reading</h1><p>Before contributing, consider reading the following documentation:</p><ul><li><p>Language Concepts</p></li><li><p>Project Architecture</p></li><li><p>Spatial Execution Model</p></li><li><p>Compiler Architecture</p></li><li><p>Design Principles</p></li><li><p>Contributing Guide</p></li></ul><hr><h1>Need Help?</h1><p>If you encounter problems:</p><ul><li><p>Search existing GitHub Issues.</p></li><li><p>Review the project documentation.</p></li><li><p>Open a new Issue with detailed reproduction steps.</p></li><li><p>Include your operating system, compiler version, and relevant logs.</p></li></ul><hr><h1>Next Step</h1><p>Continue with <strong>Language Concepts</strong> to understand the core ideas behind Eye of Horus before exploring the compiler and runtime internals.</p><hr><h2>Related Pages</h2><ul><li><p>Home</p></li><li><p>Language Concepts</p></li><li><p>Project Architecture</p></li><li><p>Compiler Architecture</p></li><li><p>Repository Structure</p></li><li><p>Contributing</p></li><li><p>FAQ</p></li></ul><hr><p><em>Eye of Horus is built as an open research platform. Every contribution—whether code, documentation, testing, or design feedback—helps shape the future of spatial programming.</em></p></body></html><!--EndFragment-->
</body>
</html>