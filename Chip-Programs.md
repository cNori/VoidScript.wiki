# Parameter-only chip programs

The host API is `Core/Runtime/AutomationProgram.h`. It accepts exactly one function:

```voidscript
asm program(in bool IO0, in float IO1, out float IO2)
{
    load r0, IO0;
    jump r0, enabled;
    move r1, 0.0f;
    store r1, IO2;
    ret;
enabled:
    load r1, IO1;
    mul r1, r1, 2.0f;
    store r1, IO2;
    ret;
}
```

The spelling of multiplication follows the instruction map (`mul`). Parameters use built-in scalar types: bool, byte/ubyte, short/ushort, int/uint, long/ulong, half/float/double. `in` values are captured at Begin; references read/write the supplied host cell during execution. Const parameters cannot be stored to. Out values must be assigned before ret and copy back on completion; output references write immediately. The host supplies exact type, address, byte size and writability for every parameter. These addresses are never encoded in the program.

Instructions are limited to move, parameter load/store, scalar arithmetic/comparisons/bit operations, local conditional/unconditional jump, ret and yield. The v1 opcode table in AutomationProgram.cpp is authoritative. Calls, imports, attributes, containers, pointers, heap operations, globals, reflection, engine access, trap and debugbreak are unavailable. Invalid operands, uninitialized reads, incompatible arithmetic, unassigned outputs and falling off the function produce interpreter errors.

Use Assemble for text, Encode for portable binary, Decode for received/stored binary, and Disassemble for canonical editable text. Disassembly preserves program semantics, names and control flow; it does not preserve comments or original formatting. Both Assemble and Decode are transactional: a failure leaves the prior program installed. Bind host arguments with Begin, then call Step with an explicit instruction budget. BudgetExhausted and Yielded can resume with another Step; Completed/Failed do not execute again until Begin. The host must keep bound memory alive throughout execution.

There is no implicit 256-character restriction. Default host limits are 4 MiB source/binary, 65,536 instructions and 256 parameters, with per-host overrides. These are storage/decoder limits; Step's execution budget independently bounds CPU work. IO wiring, world scheduling, network transport and persistence remain host responsibilities. Validate received bytes with Decode before execution on the authoritative server.

## Binary v1

Little-endian format, independent of compiler enum numbering and native struct layout:

| Field | Encoding |
| --- | --- |
| Magic | four bytes `VAB1` |
| Version / flags | uint16 1 / uint16 0 |
| Total payload bytes | uint32 |
| Parameter count / reserved | uint16 / uint16 0 |
| Instruction count | uint32 |
| Function name | uint16 byte count, then identifier bytes |
| Each parameter | name, uint8 scalar ID, uint8 flags: output 1, reference 2, const 4 |
| Each instruction | uint8 frozen opcode ID, uint8 operand count |
| Jump target | uint32 instruction index, before remaining operands |
| Register operand | tag 1, uint8 register index |
| Parameter operand | tag 2, uint16 parameter index |
| Literal operand | tag 3, uint8 scalar ID, uint64 raw value bits |

Register indices are r0..r99. Scalar IDs 1..12 are I8/U8/I16/U16/I32/U32/I64/U64/F16/F32/F64/bool. Opcode IDs come from the frozen WireOps list, not AssemblyInstruction enum values. Unknown versions/opcodes/tags, malformed counts, invalid branch targets, truncation and trailing bytes are rejected. No raw native addresses or reflection identifiers occur in the wire format.

An ATtiny-inspired gameplay profile can separately constrain program bytes, exposed pins, simulated state and work per tick. The VM's host-side register storage is not a cycle-accurate ATtiny85 implementation, and MHz is not directly interchangeable with VASM instructions per second.

## Flax chip test script

Attach `VoidScript.VEChipTestScript` to an actor. It derives directly from Flax Script and uses AutomationProgram; it never creates a VEInterpreter graph host or invokes the high-level compiler. Its default SourcePath is `Content/Examples/Chips/SensorRelay.VoidAssembly`. On enable it loads that file once.

The fixture's complete pin contract is `(in const bool& IO0, in const float& IO1, out float& IO2)`:

| Inspector value | Chip pin | Behavior |
| --- | --- | --- |
| ButtonInput | IO0 | Live readonly enable signal |
| SensorInput | IO1 | Live readonly sensor strength |
| Output | IO2 | Last published output; zero when disabled, sensor clamped to 0..1 when enabled |

The program publishes, yields, and loops on the next slice. Inputs can change between slices without restarting the VM. RunOnUpdate drives one slice per frame; turn it off and call TickOnce for manual stepping. InstructionsPerUpdate is clamped to 1..65536 by this test host, so setting it to 1 lets you inspect ProgramCounter while the chip is suspended. ExecutionState distinguishes Yielded, BudgetExhausted, Completed and Failed.

LoadProgram accepts new VASM text; LoadBytecode accepts the portable bytes returned by GetBytecode. Both check the exact pin contract and preserve the old program/output if a replacement is rejected. GetDisassembly returns editable canonical VASM. Reload explicitly reads SourcePath; there is no source watcher, native compiler or JIT job. MaxProgramBytes defaults to 8192 encoded bytes, including names/header. This is a test-host limit, not a cycle-accurate ATtiny emulation or a 512-byte RAM model. The fixed three-pin host is intentionally separate from a future game-device wiring API.

`Validation/RunAutomation.cmd` runs the real fixture as text, stored bytecode and reassembled disassembly. It checks changing live inputs, clamping, one-instruction suspension, continued execution and rejected replacement. It writes `Cache/Automation/SensorRelay.vab` and `Cache/Automation/SensorRelay.Disassembled.VoidAssembly` for inspection. No graph parser, standard library, reflection catalogue or C++ backend is linked into that test executable.

The fixture file is an editor-side input; this change does not add automatic raw-file packaging to cooking. Cooked hosts can supply source text through LoadProgram or received bytes through LoadBytecode.

## Trusted VoidScript manager boundary

`Core/Runtime/ChipRuntime.h` exposes an ordinary reflected C++ API to trusted scripts: Create from UTF-8 bytes/count, Destroy, SetBool, SetFloat, Step and GetFloat. Import the header with `#include`; the existing native-header binding path resolves its real signatures. Handles belong to the trusted side. The restricted program receives only its declared scalar cells; it has no access to the manager, native handles, reflection or Flax APIs. Use reference inputs for live IO; by-value inputs retain their Begin snapshot. Read outputs at yield/return boundaries; an exhausted instruction budget does not publish a completed sample.

FDOS's `Content/Gameplay/Automation/ChipProgram.VoidScript` contains the chip as a constant string. `ChipManager.VoidScript` owns the restricted instance and exposes Sample(float), Enable(), Disable() and Tick(float). The sensor implementation is user-owned and can publish its value through Sample. Raw VASM references to the namespaced constant string are fully qualified.

`Validation/RunChipHandoff.cmd` imports these actual FDOS sources, uses native VE_Reflect-generated bindings and executes the manager in ModuleInstance. It checks debug and optimized lowering, live values, output clamping, enable/disable, pin type/direction rejection and destruction. The restricted VM rejects an attempted Flax call. This is a VM integration test; it does not claim that a real sensor or a Flax scene has been implemented/tested.
