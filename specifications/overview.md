# Dream Compiler

Dream is a statically typed scripting language. The Rust compiler translates a single UTF-8 Dream source file (`.dr`) to Dreamcode (`.dc`). A standalone stack VM loads and runs the binary without the original source. Both are part of this assignment.

The repository starts with a Cargo Hello World binary. The file plan gives both contributors the contracts for the compiler workspace they will build by hand.

## Start here

1. Read the [original specification](source-specification.pdf) for the assignment scope and §4 grammar.
2. Review the [language decisions](language.md) and [Dreamcode and VM contract](dreamcode.md) together. The original PDF is Draft 0.1. These Markdown documents select concrete v1 implementation defaults where the draft leaves decisions open. Record any changes in the affected contracts before either side implements them.
3. Follow the [file-by-file plan](files.md) to create the Cargo workspace and agree on the cross-crate interfaces. Use the [acceptance plan](acceptance.md) for milestones, handoff checks, and test cases.

## First shared milestone

Use stable Rust with Cargo and Rust edition 2021. Pick contributor roles together. One person can own source through typed AST and the other can own Dreamcode and the VM. Agree on common types, IDs, diagnostics, and instruction contracts first. Then independently build a lexer/parser for basic expressions and a VM capable of running an in-memory arithmetic program. Meet at the first full source-to-VM smoke test.

The assignment requires the full procedural core, classes and accessors, signals, the native interface, three optimization passes, standalone binary Dreamcode, CLI and debug commands, examples, and tests. The PDF §2 lists secondary optimizations, stretch features, and exclusions. Engine integration is future work.
