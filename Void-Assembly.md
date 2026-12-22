# Void Assembly

Void Assembly (VASM) is the typed low-level instruction language inside asm declarations and the compiler's lowered execution view. It is not x86 assembly and its instruction set is not open-ended. The current backends interpret it or generate C++.

## Syntax

```voidscript
asm Add(in int A, in int B, out int value) pure
{
    load r0, A;
    load r1, B;
    add r2, r0, r1;
    store r2, value;
    ret;
}
```

An instruction is a known mnemonic followed by comma-separated operands and `;`. Zero-operand instructions still end in `;`. Labels use name:. Whitespace, comments and source positions are preserved by the tokenizer/source model.

Registers are r0 through r99. A register is storage, not a user-defined label or callable. Register types follow resolved operands and instruction validation; a raw integer is not automatically a pointer. Load takes storage; use `move r0, 0;` for a literal.

There are no arbitrary local variable declarations inside an ASM instruction body. Data comes from parameters, graph/library storage, registers and explicit allocated memory. The structured lowered listing retains owner, parameter, type and runtime-layout metadata rather than flattening every graph into anonymous globals.

## Validation

The compiler parses instructions, resolves names and types, then validates operand count, operand kind, direction, writable storage, labels, references and memory spans. Unknown or ambiguous nodes and unsupported operand forms produce diagnostics; they do not create hidden helper functions.

- [Instruction reference](Void-Assembly-Instructions)
- [Execution transfers and preprocessing](Void-Assembly-Execution)
- [Typed memory, allocation and casts](Void-Assembly-Memory)

The contract lives in AssemblyInstruction / GetContract; AssemblyValidator binds and validates it. The textual reference documents that contract. An instruction being specified does not mean every backend implements it: nearest currently reports unsupported execution, and native select emission remains limited.

Compiler literal scalar spellings (`const double`, `const int`, and so on) remain distinct in generated type declarations. Literal-backed wrapper storage uses that scalar type, so `double` storage is emitted as `const double self`, not a recursively nested `double self`. A compiler literal scalar has no record members.

## Final storage is explicit

VASM has no implicit local-variable storage. High-level scalar locals must be
assigned to `r0..r99` before a program is accepted as final VASM. Parameters
and fields must have declarations; addressable temporaries require actual memory
lowering using the existing instruction set. Compiler slot names such as
`__vs_slot2` are not variable declarations.

For a local initialized and then reset by `half.Make`, the optimized result is:

```voidscript
asm HalfCalls_Local(out half result)
{
    move r0, 0.0h;
    store r0, result;
    ret;
}
```

Lowering rejects referenced local slots that remain unlowered, including slots
inside index expressions. The interpreter checks this invariant before binding
instructions, and structured assembly export refuses invalid storage. Merely
retaining a high-level slot descriptor does not make the operand valid VASM.
Address-taken locals and local aggregate/native-record temporaries currently
need explicit memory lowering; they produce a diagnostic rather than fabricated
fields or implicit allocations. Unused temporary metadata is not storage.

The interpreter executes the instruction program directly. Generated C++ is a
separate backend and is not compiled or loaded by instruction execution.
`Validation/RunFinalStorage.cmd` exercises direct interpreter execution and
rejection of phantom storage without invoking the generated-C++ backend.
