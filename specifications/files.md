# File-by-file implementation plan

Create the following files as you reach their milestones. Paths are relative to the project root. Every `src/lib.rs` owns its public entry points and module declarations. Keep helpers private unless another module needs them. Use structured success and error results at each stage. The names in this plan identify responsibilities and data exchanged between the two contributors. Rust function signatures and implementation details are yours to write.

The project has nine packages. Prefix library package names with `dream-` and use `dream` for the CLI package and binary. Use ordinary path dependencies between the packages shown below. The compiler stages are library crates, and the CLI is their composition root. The CLI needs a small library target so integration tests can call the pipeline without a subprocess. Build compiler algorithms and dispatch by hand.

## Root and documentation

| File | Requirements |
| --- | --- |
| `README.md` | Minimal Rust Hello World example. |
| `specifications/overview.md` | Project goal, reading order, and first work split. |
| `specifications/source-specification.pdf` | Original Draft 0.1, kept unchanged for the grammar, assignment scope and provenance. |
| `specifications/language.md` | Source, type, flow and runtime behavior decisions supplementing PDF §3–4. |
| `specifications/dreamcode.md` | Exact binary layout, instruction set, limits, and compiler/VM shared call and native contracts. |
| `specifications/files.md` | This inventory and cross-crate ownership. Update it if you agree to change the file split. |
| `specifications/acceptance.md` | Milestone gates, required test cases, example behavior and benchmark acceptance. |
| `Cargo.toml` | Initially the Hello World package. When the CLI crate is created, convert this to a virtual workspace, list the package paths, use resolver 2, and share edition 2021 through workspace package metadata. |
| `src/main.rs` | Standalone Hello World starter. Remove this root binary when the CLI crate takes over. |
| `Cargo.lock` | Cargo-generated resolution for the whole workspace. Track it once Cargo creates it, since this workspace delivers a binary. |
| `.gitignore` | Ignore root Cargo build output, generated `.dc` outputs, benchmark scratch output if created, and local editor/system metadata. |

## Shared contracts

| File | Requirements |
| --- | --- |
| `crates/common/Cargo.toml` | Package `dream-common`, inherited edition, no internal dependencies. |
| `crates/common/src/lib.rs` | Export span/source data, staged diagnostics, typed ID definitions, structural types, primitive constants, and shared numeric semantics. |
| `crates/common/src/source.rs` | Own source identity, display name, valid source text, and line index. Convert half-open byte ranges to display locations with the language's newline and Unicode rules. Report invalid UTF-8 at its first bad byte. |
| `crates/common/src/diagnostic.rs` | Own phase, stable diagnostic kind, message, optional primary and secondary spans, and optional runtime frames. Format with file/line/column when available and with a byte or instruction location otherwise. Keep all printing in the CLI or caller. |
| `crates/common/src/ids.rs` | Define distinct identifiers for bindings, functions, classes and source files. Keep IR labels and local slots distinct in their owning layers. Allocate or convert using checked integer operations. |
| `crates/common/src/types.rs` | Define structural types and immutable primitive constants. Supply equality and assignability rules, nullable/array operations, and deterministic display. Leave AST context and runtime heap tags to their owners. |
| `crates/common/src/numeric.rs` | Implement shared primitive arithmetic, numeric comparisons, conversions and numeric formatting from the language contract. Return a cause on failed operations so callers attach their own diagnostics. |

## Lexer and parser

| File | Requirements |
| --- | --- |
| `crates/lexer/Cargo.toml` | `dream-lexer` depends on common. |
| `crates/lexer/src/lib.rs` | Accept a validated source, return ordered tokens with spans, EOF and diagnostics. Implement comments, whitespace, longest match, ASCII names, keywords, UTF-8 text scanning, escape decoding and finite decimal literal conversion. Advance after bad input. |
| `crates/lexer/src/token.rs` | Define every token kind required by PDF §4, plus EOF. Carry decoded literal values and identifier spelling separately from the token's source span. Provide stable names for diagnostics and the tokens command. |
| `crates/parser/Cargo.toml` | `dream-parser` depends on common and lexer. |
| `crates/parser/src/lib.rs` | Define the token cursor and parsing entry point. Return a span-bearing AST or diagnostics. Own token expectations, synchronization, nesting limits with a structured error, token consumption invariants and debug rendering. |
| `crates/parser/src/ast.rs` | Represent every §4 declaration, member, type modifier, statement, expression and assignment operator. Preserve source order and spans for names, operators and receiver/index expressions. Keep call and member syntax unresolved. |
| `crates/parser/src/declarations.rs` | Parse top-level declarations, all class members, parameters, type modifiers and return types. Keep visibility and constructor syntax. Recover at class-member and top-level boundaries. |
| `crates/parser/src/statements.rs` | Parse blocks, local declarations, assignments, expression statements, all loops, switch, return, break and continue. Own declaration-versus-expression lookahead and enforce switch default position. |
| `crates/parser/src/expressions.rs` | Implement Pratt parsing with §4 precedence and associativity, postfix chains, array literals, conversions, and relational-chain rejection. Leave lvalue and call resolution to semantics. |

## Semantic analysis

| File | Requirements |
| --- | --- |
| `crates/semantic/Cargo.toml` | `dream-semantic` depends on common and parser. |
| `crates/semantic/src/lib.rs` | Accept the AST and user-visible native signatures (with the print prelude). Collect names, resolve declarations, evaluate constants, check bodies and run flow analysis. Return the fully resolved program or diagnostics. |
| `crates/semantic/src/symbols.rs` | Own top-level, class and lexical scope tables, deterministic ID assignment, member lookup and scope operations. Resolve signatures and types in declaration order after collecting names. Detect duplicates, namespace conflicts and bad main signatures. |
| `crates/semantic/src/typed.rs` | Define the resolved AST, with spans, static types, IDs, destination and call kinds, branch/loop exits, native signatures, and field initializer values. Represent a bound callback by its method ID and one receiver expression. Distinguish array operations, constructor calls and signal operations. Give IR enough information to lower scope cleanup and generated members without re-resolving names. |
| `crates/semantic/src/expressions.rs` | Check operator operands, array contexts, null handling, conversions, lvalues, member visibility, calls, array built-ins and signals. Check callback exactness and evaluate a receiver only as an expression node whose single evaluation lowering must preserve. |
| `crates/semantic/src/statements.rs` | Check declarations, initializer-before-binding, assignment mutability, returns, statement expression types and loop/switch legality. Resolve break/continue destinations and iteration bindings. Feed flow analysis with the required edge and scope data. |
| `crates/semantic/src/flow.rs` | Own flow facts and reachable edges for returns, nullable bindings and initialized constructor fields. Iterate loop facts to a fixed point and intersect facts at joins. Make narrowing facts available during expression checking. Validate constructor reads and all reachable exits. |
| `crates/semantic/src/constants.rs` | Resolve full dependencies between global constants, diagnose cycles, and evaluate portable primitive constants for globals, fields and switch cases. Share primitive rules with optimizer and VM, preserve language evaluation order, and diagnose any evaluated trap in these contexts. |
| `crates/semantic/src/classes.rs` | Resolve field slots, method and signal signatures, constructor metadata, generated accessors and implicit constructors. Check collisions, constructor statement restrictions, and initialize flow using field initializer metadata. |

## Symbolic IR and optimizer

| File | Requirements |
| --- | --- |
| `crates/ir/Cargo.toml` | `dream-ir` depends on common, semantic and bytecode. Bytecode owns the final format and has no dependency on IR. |
| `crates/ir/src/lib.rs` | Export symbolic program and instruction definitions, labels, symbolic locals, source spans, lowering, CFG, assembly and readable IR formatting. Use shared bytecode stack effect rules where both representations match. |
| `crates/ir/src/lower.rs` | Lower typed functions, expressions, statements and synthesized members to symbolic stack instructions. Emit one evaluation of receivers, indices, switch selectors and range arguments. Lower short-circuiting, coalescing, ranges, nullable branches, iteration and signal operations using the agreed stack effects. Track lexical lifetimes and clear exited slots and hidden reference temporaries at the correct points. |
| `crates/ir/src/cfg.rs` | Split at function entry, labels and instructions following terminators. Build predecessor/successor lists and reachability, and verify operand depth and equal reachable join heights with a worklist. Reject dangling labels and falling off a reachable function. Recompute after transformations. |
| `crates/ir/src/assemble.rs` | Assign deterministic slots for receiver, parameters, bindings and temporaries. Begin with distinct slots for separate bindings. Resolve labels and metadata references, build ordered tables, carry source locations and return an in-memory bytecode program. Reject missing or overflowing operands. |
| `crates/optimizer/Cargo.toml` | `dream-optimizer` depends on common and ir. |
| `crates/optimizer/src/lib.rs` | Orchestrate within-block propagation, folding and branch/reachability cleanup. Verify CFG consistency after transformations. Permit callers to bypass the optimizer. Preserve the order of effects, heap releases, runtime failures and diagnostics. |
| `crates/optimizer/src/propagate.rs` | Track known primitive local values within each basic block. Invalidate or replace facts on slot writes and clears. Replace reads only when known and keep spans and stack effects. Track neither object identity nor mutable heap contents as constants. |
| `crates/optimizer/src/fold.rs` | Fold eligible primitive stack operations when all operands are known and consumed only by the folded sequence. Use shared numeric semantics and preserve the original operations for a potential trap. Keep the operation's source span and original evaluation effects. |
| `crates/optimizer/src/reachability.rs` | Simplify known conditional branches while accounting for the popped condition, traverse from entry, remove unreachable blocks, and rebuild and recheck edges. Keep reachable side effects even when their result is unused. |

## Bytecode

| File | Requirements |
| --- | --- |
| `crates/bytecode/Cargo.toml` | `dream-bytecode` depends on common. |
| `crates/bytecode/src/lib.rs` | Export program model, explicit opcode definitions, writer, bounded reader, validator and disassembler. Provide a validated program wrapper for VM execution. |
| `crates/bytecode/src/model.rs` | Own constants, structural wire type descriptors, native imports, functions, classes, debug rows and entry point. Maintain checked ID lookup without depending on compiler ASTs or runtime values. |
| `crates/bytecode/src/opcode.rs` | Implement the stable opcode-to-mnemonic, operand and stack-effect contract. Define static operand roles and minimum pop/push counts including count-dependent instructions. Keep opcode numbers independent of enum discriminants. |
| `crates/bytecode/src/encode.rs` | Write the exact little-endian v1 schema from a validated program. Cap sizes and reject unrepresentable data. Preserve raw number bits and write sections in canonical order without host-sized fields. |
| `crates/bytecode/src/decode.rs` | Read files with a bounded cursor and checked size arithmetic. Validate bytes, UTF-8, section lengths and decode caps before allocations. Reject incomplete or extra bytes and report the location of invalid input. Return a structural program for validation. |
| `crates/bytecode/src/validate.rs` | Check IDs, metadata, operand legality, signature links, debug rows and branch/stack consistency per the Dreamcode contract. Use a bounded graph walk for type links and reachable instructions. Reject missing returns via reachable fallthrough detection. |
| `crates/bytecode/src/disassemble.rs` | Render validated constants, type/name references, function metadata, source locations where available, numbered instructions and numeric jump targets deterministically. |

## Virtual machine

| File | Requirements |
| --- | --- |
| `crates/vm/Cargo.toml` | `dream-vm` depends on common and bytecode. |
| `crates/vm/src/lib.rs` | Expose execution of a validated program with native registry, output/trace sinks and configurable limits. Return the result and dispatch statistics, or a staged runtime failure with trace and statistics up to the failure. |
| `crates/vm/src/value.rs` | Own tagged runtime values, Null versus uninitialized slots, primitive operations dispatching to shared rules, type compatibility, identity equality and value display. Check operand tags even on bytecode loaded successfully. |
| `crates/vm/src/frame.rs` | Own frame data, stack-base bounds, initial slot placement, call-site tracking, result unwinding and pending-constructor/signal continuations. Free callee temporaries and drop transient receiver ownership when finished. |
| `crates/vm/src/execute.rs` | Drive fetch and dispatch. Enforce budgets, depth and checked state access, validate call signatures and route heap/native operations. Maintain accurate instruction counts and trace stack/frame state without prolonging heap ownership. Construct stack traces before cleanup. |
| `crates/vm/src/heap.rs` | Define strong array/object references and weak object references with stable identity. Own shared allocation bookkeeping, weak upgrade, and teardown behavior. Ensure guest/native calls cross no outstanding heap borrow. |
| `crates/vm/src/arrays.rs` | Check element types and length limits, indexes before conversion, replacement and structural mutation rules. Perform overflow/size checks before mutating and expose exact versions to the instruction and iterator helper. |
| `crates/vm/src/objects.rs` | Allocate class instances, initialize declared fields, validate field slots/visibility and values, route method/constructor ownership checks, and publish constructed objects only after success. |
| `crates/vm/src/signals.rs` | Own registration and removal, ordered snapshots, weak receiver validation and continuation state. Implement duplicate and absent-connection behavior, nested emission, listener expiry and trap propagation. |
| `crates/vm/src/native.rs` | Own typed host registration, import linkage, checked handler calls, print and the three private iteration helpers. Return output failures and signature/value mismatches as diagnostics. |

## CLI

| File | Requirements |
| --- | --- |
| `crates/cli/Cargo.toml` | Package and binary named `dream`. Depend on all compiler stages, common, bytecode and VM. Declare the library/binary, eight integration tests and one harness-free benchmark using the paths in this plan. Ordinary CLI argument libraries are allowed. |
| `crates/cli/src/lib.rs` | Compose source stages, assemble optimized or unoptimized programs, validate them, and expose bytecode build, load and run operations to CLI tests and the benchmark. Send each failure back as its own phase. |
| `crates/cli/src/main.rs` | Parse command-line requests and invoke the library. Enforce command/extension/flag combinations. Read input with configured bounds and shorten output paths for debug metadata. Write diagnostics and trace to stderr, program output and inspection views to stdout. Return status according to the acceptance contract. |

## Tests, examples, and benchmark

Cargo discovers tests under a package by default. Keep the top-level paths from PDF §7 and register them explicitly in `crates/cli/Cargo.toml` with paths relative to that manifest. Use in-memory test inputs for individual cases. Integration tests exercise the public stages, and targeted unit tests can live in their owning Rust files for private invariants. Each test target below has concrete cases in the [acceptance plan](acceptance.md).

| File | Requirements |
| --- | --- |
| `tests/lexer_parser.rs` | Cover §4 syntax, precedence, spans and error recovery. |
| `tests/semantic.rs` | Cover scopes, initialization, types, constants, narrowing, returns, accessors and callbacks. |
| `tests/ir.rs` | Check single evaluation, branch and cleanup structure, call and signal lowering, and stack joins. |
| `tests/optimizer.rs` | Show each required pass makes an observable IR change where applicable and compare optimized/unoptimized behavior. |
| `tests/bytecode_vm.rs` | Cover golden bytes, round trips, malformed files, runtime errors, calling, arrays, natives and limits. |
| `tests/objects.rs` | Cover constructor publication, field checks, accessors, aliasing, identity and object lifetime. |
| `tests/signals.rs` | Cover typed dispatch, ordering, weak ownership, snapshot semantics, nested emission and errors. |
| `tests/end_to_end.rs` | Exercise actual CLI paths, source-to-binary execution without the source, debug modes, and failures. |
| `examples/procedural.dr` | Demonstrate recursion, range, arrays, nullability, switch and text with the output in the acceptance plan. |
| `examples/objects_and_signals.dr` | Demonstrate explicit and implicit construction, private accessors, aliasing, typed free and bound listeners, and disconnect with the documented output. |
| `benchmarks/compare.rs` | Compare optimized and unoptimized VM instruction counts and execution time on identical inputs. Provide the two fixed workloads and report medians and counts per the acceptance plan. |
