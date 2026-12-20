# Instruction reference

The ISA is fixed. Parser, resolver and generators must use these contracts; lowering cannot invent instructions. Syntax acceptance is distinct from backend support. nearest retains its three-operand contract but currently reports unsupported execution; native select emission is limited.

## Operand forms
reg* = r0..99 <br>
valuetype* = literal scalar or enum value, MemoryAddress, or register<br>
typed range* = `Type[count] | Type[first..last]`

| Op | Arg1 | Arg2 | Arg3 | Arg4 | Description |
|---|---|---|---|---|---|
| **add** | out reg | in valuetype | in valuetype | - | Arithmetic addition |
| **sub** | out reg | in valuetype | in valuetype | - | Arithmetic subtraction |
| **div** | out reg | in valuetype | in valuetype | - | Arithmetic division |
| **mul** | out reg | in valuetype | in valuetype | - | Arithmetic multiplication |
| **rem** | out reg | in valuetype | in valuetype | - | Remainder / modulo |
| **jump** | out label | — | — | - | Unconditional jump |
| **jump** | in valuetype | out label | — | - | Conditional jump |
| **select** | in valuetype | out valuetype | const valuetype[] \| valuetype... | - | Selects from constant array or variadic arguments. Type is inherited from the first element; all args must match. |
| **load** | out reg | in var | - | - | Scalar storage loads its value. Aggregate storage loads its address; `.Data` explicitly takes any storage address. |
| **store** | in reg | out var | - | - | Store a register value into scalar storage. Aggregate pointer replacement is invalid; use copy/fill. |
| **move** | out reg | in valuetype | — | - | Move value; discarded if source and destination are the same register |
| **copy** | in address reg | in typed range | in address reg | in typed range | memcpy from the source span into the destination span; the source byte size must fit destination capacity. |
| **fill** | in address reg | in typed range | in integer value | - | memset the selected span using the low byte of the value. |
| **new** | out address reg | in Type[count] | - | - | Allocate count elements in the tracked program heap. A subrange is invalid here. |
| **free** | in address reg | - | - | - | Release an exact allocation base. Size comes from heap metadata, not an operand. |
| **cast** | in TypeA[address reg] | in TypeB[address reg] | - | - | Read one A, convert its value to B, and write one B. No register value conversion is implied. |
| **rcast** | in TypeA[address reg] | in TypeB[address reg] | - | - | Bit-copy one A into B; source and destination byte sizes must match. |
| **min** | out reg | in valuetype | in valuetype | - | Minimum |
| **max** | out reg | in valuetype | in valuetype | - | Maximum |
| **nearest** | out reg | in valuetype | in valuetype | - | Nearest value |
| **ceil** | out reg | in valuetype | — | - | Ceiling |
| **floor** | out reg | in valuetype | — | - | Floor |
| **trunc** | out reg | in valuetype | — | - | Truncate |
| **abs** | out reg | in valuetype | — | - | Absolute value |
| **neg** | out reg | in valuetype | — | - | Negation |
| **sqrt** | out reg | in valuetype | — | - | Square root |
| **copysign** | out reg | in valuetype | in valuetype | - | Copy sign from second operand |
| **equal** | out reg | in valuetype | in valuetype | - | Equality comparison |
| **nequal** | out reg | in valuetype | in valuetype | - | Inequality comparison |
| **gthan** | out reg | in valuetype | in valuetype | - | Greater-than |
| **lthan** | out reg | in valuetype | in valuetype | - | Less-than |
| **gtequal** | out reg | in valuetype | in valuetype | - | Greater-than-or-equal |
| **ltequal** | out reg | in valuetype | in valuetype | - | Less-than-or-equal |
| **and** | out reg | in valuetype | in valuetype | - | Bitwise AND |
| **or** | out reg | in valuetype | in valuetype | - | Bitwise OR |
| **xor** | out reg | in valuetype | in valuetype | - | Bitwise XOR |
| **lshift** | out reg | in valuetype | in valuetype | - | Logical left shift |
| **rshift** | out reg | in valuetype | in valuetype | - | Logical right shift |
| **yield** | — | — | — | - | Yields execution according to the current execution context. </br>**Synchronous:** emits a no-operation; execution continues immediately. </br>**Asynchronous:** uses the host-provided yield implementation, if available; otherwise behaves as a synchronous no-operation.</br> Takes no operands and produces no value.</br> Does not guarantee a particular delay or number of CPU cycles. |
| **ret** | — | — | — | - | Return from node/function |
| **call** | in node \| event | args... | — | - | Call node or event; all args must be specified; use `_` to discard outputs |
| **trap** | — | — | — | - | Panic: terminate the current execution with a trap diagnostic. Does not return to exec or node callers. |
| **debugbreak** | — | — | — | - | Request a host debugger break. A debugger hook may inspect or suspend execution; resume continues at the following instruction. Without a debugger hook, continue as a no-op. |
| **link** | label | — | — | - | Inline the target exec body. Returns inside the inserted body continue after this link; registers are shared with the parent. |
