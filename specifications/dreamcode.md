# Dreamcode version 1

This is the proposed interoperability contract that completes §6 of the [source specification](source-specification.pdf). Review it before implementing separate writers and readers. Use the same typed program model for in-memory execution and binary files.

## Encoding

All integers are unsigned little-endian. A table is a u32 item count followed immediately by that many records. A string is a u32 byte count followed by that many UTF-8 bytes. Boolean flags are one byte and allow only 0 and 1. IDs and instruction indices are zero-based u32 values. Reserve u32 max as the absent value only for the explicitly optional fields below. There is no padding, alignment or trailing data.

Write the sections in this exact order.

| Section | Record or payload, in order |
| --- | --- |
| Header | Four literal ASCII bytes `DRMC`, then u16 version 1. |
| Type table | u8 tag. 1 = number, 2 = Boolean, 3 = text, 4 = Null, 5 = array followed by element type ID, 6 = nullable followed by inner type ID, 7 = class followed by class ID. |
| Constant table | u8 tag. 1 = number followed by the raw 8 binary64 bytes, 2 = Boolean followed by flag, 3 = text followed by string, 4 = Null with no payload. |
| Native import table | Name string, parameter type ID table, result type ID. In the one-parameter `print` signature only, the parameter ID must be u32 max to mean any supported runtime value. |
| Function table | Name string, u8 kind (0 free, 1 method, 2 constructor), owner class ID or absent, parameter type ID table excluding receiver, result type ID, u32 local count, instruction table. |
| Class table | Class name string, constructor function ID, field table, method table, signal table. |
| Field record | Name string, visibility flag (0 private, 1 public), type ID, initializer constant ID or absent. Field index in the class table is its slot. |
| Method record | Function ID, followed by a visibility flag (0 private, 1 public). The method table includes generated accessors and excludes the constructor. |
| Signal record | Name string, visibility flag (0 private, 1 public), parameter type ID table. Signal index in the class's signal table is its slot. |
| Entry | Function ID. |
| Debug section | Presence flag. For 0 the file ends. For 1 write a source path string table and a location record table. |
| Location record | Function ID, instruction index, source path table index, start line, start column, end line, end column. All seven fields are u32, with positive one-based line and column and exclusive end. |

Type records may forward-reference other records. Array and nullable links must be acyclic, and Null is permitted only as a type-table entry for return values. An array element cannot be Null, and nullable cannot wrap Null or another nullable node. Write one descriptor per structural type, comparing class types by class ID. Constant pool entries are primitives. If the encoder interns numeric constants, use raw bits so signed zeros remain distinct. Any binary64 payload, including non-finite arithmetic results, can appear in the pool.

Function IDs are absolute across all functions. Methods and constructors have owners and receiver slot zero. Free functions have an absent owner. A class references its single owning constructor and all its owning methods exactly once. Constructors return Null internally and are callable only through object construction. The entry points to the only free function named `main`, takes zero arguments and returns Null. Formal parameters begin at local slot zero for free functions and one for members. The local count includes the receiver, parameters and all compiler temporaries.

Build in declaration order within each category. Assign synthesized functions after explicit functions in class order, then field order with getter before setter, then synthesized constructor if needed. Assign types, constants and imports deterministically on first use using stable traversal order. Debug records are sorted by (function ID, instruction index), with at most one record per instruction. Unmapped instructions have no source location. Store the input's basename as the source path for CLI builds so separate checkout locations can yield identical binaries.

## Instruction records

Each record starts with one opcode byte. Each operand below is u32 except `bound`, which is a Boolean flag. There are 45 assigned opcodes, with 0 and 46–255 invalid. On the left of each stack effect the rightmost item is the top. Slots refer to locals except for field and signal instructions, which index the receiver or emitter's class metadata.

| ID | Mnemonic and operands | Stack effect and behavior |
| ---: | --- | --- |
| 1 | `LOAD_CONST constant` | Push the constant. |
| 2 | `LOAD_NULL` | Push Null. |
| 3 | `LOAD_LOCAL slot` | Push an initialized local. |
| 4 | `STORE_LOCAL slot` | Pop a value into the slot, releasing its previous value. |
| 5 | `CLEAR_LOCAL slot` | Release the slot and leave it uninitialized. Clearing is idempotent. |
| 6 | `POP` | Discard one value. |
| 7 | `DUP` | Duplicate the top value or reference. |
| 8 | `ADD` | Pop left and right operands and push number sum or text concatenation. |
| 9 | `SUB` | Pop two numbers and push left minus right. |
| 10 | `MUL` | Pop two numbers and push their product. |
| 11 | `DIV` | Pop two numbers and push left divided by right, trapping on either signed zero divisor. |
| 12 | `MOD` | Pop two numbers and push left remainder right, trapping on either signed zero divisor. |
| 13 | `NEG` | Replace one number with its negation. |
| 14 | `EQ` | Pop two values and push equality as a Boolean. |
| 15 | `NEQ` | Pop two values and push inequality as a Boolean. |
| 16 | `LT` | Pop two numbers and push left less than right. |
| 17 | `LTE` | Pop two numbers and push left less than or equal to right. |
| 18 | `GT` | Pop two numbers and push left greater than right. |
| 19 | `GTE` | Pop two numbers and push left greater than or equal to right. |
| 20 | `NOT` | Replace one Boolean with its negation. |
| 21 | `JUMP target` | Set the instruction pointer. No stack change. |
| 22 | `JUMP_IF_FALSE target` | Pop Boolean and jump if false. |
| 23 | `JUMP_IF_TRUE target` | Pop Boolean and jump if true. |
| 24 | `JUMP_IF_NULL target` | Pop any value and jump if Null. |
| 25 | `CALL function,count` | Pop count arguments and push one free-function result on completion. |
| 26 | `RETURN` | Pop one result for the caller and discard the current frame and its remaining operands. |
| 27 | `TO_NUMBER` | Replace one permitted primitive with a number. |
| 28 | `TO_BOOLEAN` | Replace one permitted primitive with a Boolean. |
| 29 | `TO_TEXT` | Replace one permitted primitive with text. |
| 30 | `NEW_ARRAY element_type,count` | Pop count elements in their original order and push an array reference. |
| 31 | `ARRAY_GET` | Pop array and index, then push its element. |
| 32 | `ARRAY_SET` | Pop array, index and value, then replace the element. |
| 33 | `ARRAY_APPEND` | Pop array and value, then append and push Null. |
| 34 | `ARRAY_REMOVE` | Pop array and index, then remove and push Null. |
| 35 | `ARRAY_LENGTH` | Pop array and push its length as a number. |
| 36 | `ARRAY_VERSION` | Pop array and push its exact structural version as a number. |
| 37 | `NEW_OBJECT class,count` | Pop count arguments, initialize fields, run constructor and push object after success. |
| 38 | `GET_FIELD field` | Pop object and push its initialized field value. |
| 39 | `SET_FIELD field` | Pop object and value, then write its field after checks. |
| 40 | `CALL_METHOD function,count` | Consume a group consisting of the receiver below count arguments in source order. Push one method result on completion. |
| 41 | `CONNECT signal,function,bound` | Pop emitter and a receiver if bound, register the callback and push Null. |
| 42 | `DISCONNECT signal,function,bound` | Pop emitter and a receiver if bound, remove the callback and push Null. |
| 43 | `EMIT signal,count` | Pop emitter and count arguments as one group, dispatch synchronously and push Null on success. |
| 44 | `CALL_NATIVE import,count` | Pop count arguments and push one checked native result. |
| 45 | `HALT` | End execution with Null. Only legal in the entry function. Compiler-generated main normally returns. |

## Validation and limits

- Decoding checks the envelope, checked sizes, bounds, flags, tags, UTF-8, section completeness and configured caps before allocation or indexing. Reject an unknown opcode or version, truncated input, duplicate metadata entries where uniqueness is required, and trailing data. Keep decoding separate from validation so hand-built programs pass through the same structural checks.
- Validate all function instructions, even in unreachable blocks, for legal static IDs, slot and target ranges, function kind and known arity, allowed flags and required ownership. Validate metadata, field initializer compatibility and debug rows. For field/signal slots with no receiver type operand, check that a class contains that slot at all, then check against the actual class at runtime. Check reachable stack heights from instruction zero, popping minimum operands before computing the successor height. Require equal height at every reachable join, valid return height and no reachable fallthrough past the function. Runtime guards remain mandatory for actual value tags, local initialization, checked arithmetic, recipient signatures, owner/visibility, and heap bounds.
- Draft read limits are 64 MiB per binary, 1 MiB per string, 100,000 records per metadata table, 1,000,000 instructions per function and 4,000,000 total, 65,535 locals per function, 4,096 parameters/operands denoting arguments per instruction, 1,024 nested type links, and 1,000,000 operand entries over the entire VM. Instruction and debug-row limits override the generic table count. Debug rows are capped by the total instruction count. Arrays can hold at most 1,000,000 elements. An array literal count is bounded by the array limit, independent of the call argument limit. The encoder observes the same format caps as the decoder. Reject violations cleanly.
- Default to 1,000,000 guest instructions and 256 active guest frames. Charge one instruction before each dispatch, including guest code reached through a constructor or signal. Check frame depth before entering every guest function. Opcode-internal work and native callbacks have no separate instruction charge. Successful return from main or legal HALT ends normally, even if it executes the last allowed instruction. A limit breach is a runtime diagnostic. These limits are debugging safeguards for the assignment, not a sandbox boundary.

## Execution and native imports

- Fetch the current instruction and advance the frame's IP before dispatch. Jumps use absolute instruction indexes in that function. At a call, consume precisely its arguments and receiver, remember the caller-owned operand prefix as the new frame's stack base, and populate initial slots in order. Disallow stack access below that base. On return, preserve the result while dropping callee slots and temporaries, then finish the pending operation or give the result to the caller. Report the trapping instruction and each caller's call-site instruction in a stack trace. Include the numeric function/instruction location when debug rows are absent.
- Arrays and objects use single-threaded strong references with stable identity for equality, plus weak bound signal targets. Use monotonically allocated identities within a run, reporting exhaustion. Store slot initialization separately from Null. Release locals for lexical exits including branch, loop, break, continue and return. Pending constructor and emission operations retain only the values they still need. Drop VM-owned frames, operands, and pending operations on failure. Clear or otherwise reclaim strong cycles on teardown if the chosen heap tracks them. No cycle collection while guest code runs is required. Heap borrows must end before a call or callback.
- On construction, allocate the object and fill field initializers before entering the constructor. An internal continuation holds the receiver and checks every field and the constructor result before publishing the object. Runtime visibility checks use the receiver's actual class and the current frame's owner. Check bound method visibility when connecting or disconnecting. A later emit can invoke an already-authorized callback even if the emitting caller could not name that private method. Signal dispatch validates receiver ownership, callback parameter types and callback result type and uses the language snapshot and weak-target rules.
- Each native registry entry has a stable name, structural parameter and result types, and a fallible handler. Match all imports by name and signature before execution. Check argument count/value tags and handler result compatibility at the call boundary. The v1 handler interface takes values in source order and an output sink, and returns a value or a diagnostic cause. Host callbacks do not reenter guest dispatch. `print` writes the formatted value plus LF. Text is emitted verbatim. Booleans are lowercase, Null prints as `null`, arrays as `array(length=N)`, and objects as `object(ClassName)`. Treat output errors as runtime failures.
- Register compiler-only native imports `$range_validate` (three numbers to Null), `$range_advance` (current, step as numbers to number), and `$array_version_check` (expected version, observed version as numbers to Null). Range validation checks finite operands and nonzero step. Advancement performs the addition and traps on no progress. The version check traps on unequal versions. Lowering calls advancement only from an active iteration. Start array versions at zero and cap them at 9,007,199,254,740,991. A structural mutation that would exceed the version cap traps before changing the array.
