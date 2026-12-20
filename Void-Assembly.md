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

Registers are r0 through r99. A register is storage, not a user-defined label or callable. Register types follow resolved operands and instruction validation; a raw integer is not automatically a MemoryAddress. Load takes storage; use `move r0, 0;` for a literal.

There are no arbitrary local variable declarations inside an ASM instruction body. Data comes from parameters, graph/library storage, registers and explicit allocated memory. The structured lowered listing retains owner, parameter, type and runtime-layout metadata rather than flattening every graph into anonymous globals.

## Validation

The compiler parses instructions, resolves names and types, then validates operand count, operand kind, direction, writable storage, labels, references and memory spans. Unknown or ambiguous nodes and unsupported operand forms produce diagnostics; they do not create hidden helper functions.

- [Instruction reference](Void-Assembly-Instructions)
- [Execution transfers and preprocessing](Void-Assembly-Execution)
- [Typed memory, allocation and casts](Void-Assembly-Memory)

The contract lives in AssemblyInstruction / GetContract; AssemblyValidator binds and validates it. The textual reference documents that contract. An instruction being specified does not mean every backend implements it: nearest currently reports unsupported execution, and native select emission remains limited.
