# Execution and preprocessing

## Transfers

`jump label;` transfers execution without a return continuation. Conditional jump falls through only when its condition is false. Backward jumps are loop edges. `link label;` inserts the target body with a continuation at the instruction after the link. Expansion gives internal labels private names and rewrites its `ret` exits to that continuation. Recursive link expansion is invalid. `call` retains separate node/event invocation semantics and register ownership.

Pure node placements use link expansion. Implicit non-pure placements jump to their body and resolve the implicit then connection to the next statement. Explicit exec signatures retain their declared connections; no implicit fork or return edge is invented.

## Labels and node instances

Labels use letters, digits and underscore; the first character cannot be a digit. They identify execution entries and are not ordinary values. `jump r2;` does not mean jump to the address in a register. Call resolves a declared node/ASM/event target; it does not call an arbitrary register. Lowering writes the declaration's qualified name directly. A callee cache or native binding entry cannot make an undeclared name valid when a source symbol catalogue is supplied.

Registers belong to a node instance. A declared call has its own instance register ownership; an inlined/linked body shares its parent's registers. Recursive source calls and recursive link expansion are invalid.

Never rely on accidental fall-through across unrelated labels. Conditional false edges and explicit transfers must preserve the authored exec graph. Ret ends the current node or linked body as defined by its continuation.

## Compile-time expansion

```voidscript
asm Sequence(in exec execute, out exec[Count] then)
{
execute:
    #for then.Count,i
    #coppy link then[i];
    #end
    ret;
}
```

#for, #coppy and #end are preprocessing constructs, not runtime ISA instructions. The captured exec-array count produces concrete outputs and instructions before validation/optimization. #coppy retains its existing source spelling.

Blueprints expand before macro/callback binding, then preprocessing emits concrete bodies. [The compiler pipeline](Compiler) keeps editable source separate from generated views.

## Yield, trap and debugbreak

Yield is a synchronous no-op; an async host may provide a suspension hook. It does not promise one CPU cycle or a timed wait. Debugbreak requests a host debugger hook and otherwise continues. Trap is a nonreturning failure of current execution; the interpreter reports a Trap diagnostic and generated native code follows its trap implementation. Neither is an ordinary successful callback return.
