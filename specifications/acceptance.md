# Acceptance and development milestones

These checks apply to the implementation you and your teammate will write. Keep stage tests small enough to diagnose the component that failed, then use full-pipeline tests for behavior shared by multiple crates.

## Milestones and handoffs

| Milestone | Parallel work | Done when |
| --- | --- | --- |
| 1. Foundations | Frontend owner implements source, lexer, parser and arithmetic AST. Runtime owner establishes program metadata, opcode effects and an in-memory VM. Both agree on IDs, signatures, numeric semantics and diagnostics first. | A handwritten instruction program and a compiled Dream expression both print `14` for two plus three times four. A bad source expression and a bad instruction each yield the correct stage diagnostic. |
| 2. Procedural core | Frontend owner implements semantics and flow. Runtime owner implements calls, natives and arrays. Both agree on IR labels, slots and cleanup paths as each construct is lowered. | Recursion, nullable operations, all loops, switch, conversions, and scoped bindings run successfully. Negative cases are rejected at the phase specified below. |
| 3. Classes | Frontend owner handles namespace, accessors and initialization. Runtime owner handles reference identity and constructor continuations. | Read and mutate a private field through generated accessors, observe mutation through an alias, and prove that a failed constructor never publishes its receiver. |
| 4. Signals | Frontend owner checks signatures and lowers callback operands. Runtime owner implements subscription snapshots and weak targets. | Free and bound callbacks run in order, and tests prove disconnect, nested emission, weak expiry and trap behavior. |
| 5. Compiler completion | Both finish CFG and the required passes, then connect the encoder, decoder, validator and CLI. | Both examples run from standalone `.dc` files after separating them from the original source. All checks below pass, each optimization is shown to simplify a targeted program, and the benchmark reports counts and time. |

## CLI contract

Use the single executable `dream`. The table shows the accepted commands. Paths are positional and extensions are case-sensitive. Set the source-input limit to 16 MiB, parser nesting limit to 256, and binary-input limit to the Dreamcode cap. Apply input limits before an unbounded allocation. Use defaults from the Dreamcode contract unless a valid limit flag overrides them.

| Command | Required result |
| --- | --- |
| `dream build FILE.dr [--no-opt]` | Compile, validate and encode. Write a sibling `.dc` with the same basename. Complete compilation and serialization before replacing an existing output, and publish via a temporary file in the same directory. |
| `dream run FILE.dr [--no-opt] [--trace] [--budget N] [--max-depth N]` | Compile in memory and execute. Do not write a `.dc` side effect. |
| `dream run FILE.dc [--trace] [--budget N] [--max-depth N]` | Decode, validate and execute. Source content is unnecessary, even for reporting debug locations. |
| `dream check FILE.dr` | Read through semantic checking. Succeed quietly for valid input and emit no artifact. |
| `dream tokens FILE.dr` | Print lexed tokens and locations including EOF. |
| `dream ast FILE.dr` | Print the parsed AST with source order and spans before static analysis. |
| `dream ir FILE.dr [--no-opt]` | Print symbolic IR and labels with optimization on by default. |
| `dream disassemble FILE.dc` | Decode and validate, then print constants, function instructions and numeric jump targets. |

Keep program output and inspection views on stdout, and trace and diagnostics on stderr. Trace includes the function and instruction index, mnemonic and operands, current frame depth, and a pre-dispatch stack summary. Return exit 0 on success, 1 on input/stage/runtime error, and 2 on CLI misuse. Positive decimal limits are required, and flags unavailable for a command are misuse. A CLI diagnostic names the failing stage. Render a source location when available and a byte or instruction location for binary/runtime failures when needed.

## Required test cases by file

### Lexer and parser

- `tests/lexer_parser.rs` checks each keyword and longest-match operator, identifiers next to keywords, comments outside but not inside strings, all escapes, Unicode text, UTF-8 byte spans and line/column reconstruction with CRLF.
- Confirm that multiplicative operators bind over addition, coalescing associates right, assignment parses only as a statement, and relational chains fail. Check declaration lookahead with a class array/nullable type versus index and call expressions. Parse every loop, switch with and without default, arrays and their modifier orders, classes, constructors and signal operations. Check bad escapes, malformed tokens, unmatched delimiters and synchronization to a later statement or declaration.

### Semantics and IR

- `tests/semantic.rs` checks forward functions/classes/constants, constant dependency cycles, invalid constant conversion or division, local shadowing and initializer resolution, duplicate names, absent initializers, wrong type/arity and illegal assignment targets. Check contextual empty/nested arrays and untyped all-null arrays, array invariance, and the distinction between nullable array and nullable elements.
- Verify narrowing on both branch outcomes, reversed and parenthesized tests, invalidation on assignment, merge with an early return, and loop invalidation. Reject unsafe field/element dereference, comparison with incompatible operands, missing returns, bad main signatures, nullable switch selectors, NaN and duplicate signed-zero cases, and break/continue outside valid contexts.
- `tests/ir.rs` checks that all branch labels resolve and that join heights agree. Give receiver, index and RHS observable native markers in a compound assignment and expect receiver, index, RHS exactly once in that order. Check that the old value is read before RHS mutation, a trapping compound read skips the RHS, and post-RHS array bounds are checked on store.
- Check lazy AND/OR/coalescing and left-to-right argument/literal order with traceable effects. Assert array and range single evaluation, while/do-while targets, continue through a switch nested inside a loop, and break to the innermost switch or loop. Assert switch selector evaluates once and cases never fall through. Include slot cleanup on normal block exits, continue, break and return. Exercise resolved call, construction and all three signal instruction forms.

### Optimization

- `tests/optimizer.rs` verifies that folding replaces a safe constant operation, propagation removes a known local read and invalidates after an unknown write, and reachability removes an unreachable block while keeping valid branch and join heights. Use isolated pass tests or inputs where each change can be observed independently.
- Compare optimized and unoptimized standard output, return values, mutations, native-call order, callback order, and trap kind/source span. Compare mutable state via a final print or a checked host observer. Run with a budget high enough for both variants. Check signed-zero preserve-and-format behavior, runtime infinities and NaN, NaN-to-Boolean failure, rounding-sensitive arithmetic, division and remainder by both zeros, failing conversions, and side effects around branches. Confirm a dead-looking heap or native operation still runs if reachable. Instruction counts and trace lines can differ.

### Bytecode and VM

- `tests/bytecode_vm.rs` checks that a manually authored golden program has exactly 63 bytes. It has only the Null type at ID 0, no constants/imports/classes, one free function named `main` with absent owner, zero parameters, Null result, zero locals, the two opcode bytes 2 and 26, entry 0 and absent debug info. Encode this program and compare it to independently assembled expected bytes. Decode the expected bytes and run it to Null.
- Round-trip a program with every record shape and operand width, nested/nullable types, non-ASCII text, debug locations, and both zero signs at the byte level. Include both callback flag values, numeric absolute jump indices, and reproducible output from the same input and options. Decode without panics after truncation at each position of the small golden file. Check bad magic/version, absurd lengths, invalid UTF-8, invalid tags/flags, unknown opcodes, class/function ownership and arity mismatches, bad type links, invalid jumps, underflow, inconsistent joins and reachable fallthrough.
- Exercise handwritten bytecode with nested calls and recursion, caller operand isolation, result typing and uninitialized slots. Test rejection of wrong runtime argument tags, missing/mismatched native imports and invalid native return values. Exercise instruction exhaustion, exact last-instruction success, call depth, negative/infinite/fractional/out-of-range array indices, structural iteration mutation by alias, allowed element replacement, and stalled, zero-step and negative-step ranges. Confirm a trap includes the correct instruction and caller locations, with numeric fallbacks when debug locations are absent.

### Objects and signals

- `tests/objects.rs` checks explicit and generated constructors, declaration-order initialization, initialization in all branches, early return before initialization, uninitialized compound field access, forbidden calls and escape, direct private access rejection, private access from another same-class instance, synthesized getter/setter behavior and name collisions. Compare an alias against its original and against a distinct object with equal field values. Keep a weak observer, release all strong references and verify expiry. Document the strong-cycle behavior and check teardown according to the heap design.
- `tests/signals.rs` checks free and bound callbacks, private access, exact callback parameter and return types, two-listener connection order, typed argument values, duplicate connections, and absent disconnect. Verify an emitter alone does not keep a bound receiver alive. During emission, disconnect an existing listener and connect another. The outer snapshot still invokes the disconnected listener if it remains alive. A nested emission started after the edits uses the updated list, and a subsequent ordinary emission sees the same list. Add a case where an earlier callback drops the last strong receiver reference before a later listener is due. Confirm expiry skips that listener and a callback trap stops all later listeners.

### End to end

- `tests/end_to_end.rs` builds and runs both required example sources, copies only each binary to a new temporary directory and runs it there, and compares stdout byte for byte with the expected lines below. Also exercise optimized and unoptimized source execution. Invoke actual CLI commands for check, tokens, AST, IR, disassembly and tracing. Verify which channel each writes to and that only build writes an artifact.
- Test malformed syntax, type failures, failed runtime conversion, a malformed binary, invalid extensions and invalid flags. Check exit status, diagnostic phase and useful location. Verify that a failed build retains an existing output, and that a source-mapped binary failure reports a location after the source has been moved out of reach.

## Required example outputs

| Example | What the program does | Exact stdout lines in order |
| --- | --- | --- |
| `examples/procedural.dr` | Compute factorial of five recursively. Append the values of the range from 1 to 5 with step 1 into an initially empty number array and sum it with array iteration. Coalesce an absent nullable number to 7, then select the matching switch case for the sum and print text. | `120`, `15`, `7`, `sum ok` |
| `examples/objects_and_signals.dr` | Construct a player with private health initially 100 and a manager with an initialized Boolean field and implicit constructor. Connect a free listener that prints damage and a bound listener that prints `damage handled` and sets the manager flag. Apply damage 20 through a player alias, print health through a generated getter and print the manager flag. Disconnect both listeners, damage 10, and print health again with no additional callback output. | `20`, `damage handled`, `80`, `true`, `70` |

Every line ends with LF.

## Benchmark and release check

In `benchmarks/compare.rs`, measure two inputs in optimized and unoptimized modes. The arithmetic workload runs 10,000 range iterations, multiplies 5 by 4 inside each body, stores that product in a local, uses it twice to update a running sum, and includes a literal-false branch. Check that the sum is 400,000 and record an instruction-count reduction for the optimized input. The mixed workload runs 1,000 range iterations over numbers 1 through 1,000. Each iteration replaces element zero of a one-element array, then emits that element through a typed signal. A bound method accumulates the observed value. The final checksum is 500,500 in both modes.

Run each bytecode variant in a fresh VM with the same limits and no tracing. Compile before timing, do one warm-up per variant and report the median wall-clock execution time from at least five measured runs plus guest instructions dispatched. Use a release build. Timing is descriptive and has no required speedup threshold.

Before submission, pass `cargo fmt --all -- --check`, `cargo test --workspace`, and `cargo build --workspace --release`. Run the benchmark with `cargo bench -p dream --bench compare`, then demonstrate both binaries through the release CLI from a directory containing only the `.dc` files.
