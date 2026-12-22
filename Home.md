# VoidScript wiki

VoidScript stores visual graphs as editable source. Its compiler resolves declarations and connections, lowers them to typed Void Assembly, and runs them through the interpreter or generated C++.

This wiki is the maintained documentation source. VoidScript syntax and Void Assembly instruction contracts have separate sections. A language rule does not imply that every target backend implements it; backend limitations are listed with the relevant feature.

## Implementation status

The interpreter and generated C++ are current execution backends. Direct x86,
WebAssembly and GPU emission remain target designs. The compiler/runtime source
map describes current ownership; the language pages define the intended source
contracts. Known limitations belong on their feature pages.

The previous UI implementation has been removed. See [UI status](UI); no
replacement widget or layout API is currently provided.

## VoidScript

- [Language and declarations](VoidScript): libraries, graphs, structs, enums and interfaces.
- [Types and values](VoidScript-Types): primitive types, literals, graph handles and Wildcard.
- [Nodes and execution](VoidScript-Nodes): parameters, calls, locals, callbacks and exec connections.
- [Templates, arrays and groups](VoidScript-Templates): restrictions, literal shapes, size captures and base.
- [Blueprints](VoidScript-Blueprints): generated fields/nodes, named instances and inheritance.
- [Namespaces and imports](VoidScript-Namespaces).
- [Attributes](VoidScript-Attributes).
- [Standard library](VoidScript-Standard-Library).

## Void Assembly

- [Assembly language](Void-Assembly): syntax, registers and validation.
- [Instruction reference](Void-Assembly-Instructions): fixed ISA and operand contracts.
- [Execution and preprocessing](Void-Assembly-Execution): jump, link, call, ret and compile-time expansion.
- [Memory operations](Void-Assembly-Memory): typed spans, allocation, casts and lifecycle calls.

## Toolchain and integration

- [Compiler pipeline](Compiler) and [C++ generation](Cpp-Generation).
- [Shared runtime layout](Runtime-Layout).
- [Project settings](Projects).
- [Native reflection tool](Native-Reflection) and [reflection runtime API](Native-Reflection-API).
- [Flax integration](Flax-Integration) and [source editor](Source-Editor).
- [Source reader and builder](Source-Tools); [LLMLink protocol](LLMLink).
- [Windows and UI](UI); [Tetris example](Examples-Tetris).
- [Language validation suite](Validation): runnable reviewed language fixtures.

Start with [VoidScript](VoidScript) to write source, [Void Assembly](Void-Assembly) to implement ASM nodes, or [Development](Development) and the [source map](Source-Map) to work on the compiler.
