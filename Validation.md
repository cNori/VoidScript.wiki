# Language validation suite

The maintained, reviewable fixture is `Validation/Language.VoidScript`. It contains substantial valid source for structs, blueprints, libraries, interfaces and graphs. Each behavior case has a comment describing its expected result. The corresponding explicit result table is `Validation/Cases.h`; expected values are never learned from generated output.

## Current suite limitation

The broad runner currently stops on the legacy `ValidationMeter.SetTriple` macro
in Language.VoidScript: it has no explicit exec pins, which the current parser
correctly rejects for a non-pure macro. This is a fixture/API mismatch, not a
passing validation result. The C++ readability pass did not change that source or
relax the rule. Use the focused runners below for their specific contracts while
that fixture is reviewed.

| Focused contract | Runner |
| --- | --- |
| Pin access, producer availability and exec links | Validation/RunExecFlow.cmd |
| Literal shapes and scalar/array initializer compatibility | Validation/RunInitializerFormat.cmd, Validation/RunInitializerTypes.cmd |
| Built-in pointer and memory/native parity | Validation/RunPointerType.cmd |
| Native enum projection | Validation/RunNativeEnums.cmd |
| Active graph destruction/recreation, alias lifetime and interpreter/C++ parity | Validation/RunCppStorage.cmd |

## Run

From the plugin checkout on Windows:

```bat
Validation\Run.cmd
```

The runner discovers the Visual Studio x64 C++ tools or uses the active developer prompt. It builds the standalone language core; Flax Editor and the native reflection generator are not needed. It reads the actual `Content/Standard/Standard.VoidScript` dependency.

All binaries, objects and generated assembly/C++ are written beneath `Cache/Validation`, which is already ignored. The Validation source directory is kept outside the ignored local Tests tree so it can ship with the project.

## What runs

1. Parse the source and verify exact generation round-trip.
2. Lower without optimization, bind the interpreter, and run every scalar-result case twice.
3. Check interface metadata and explicit event bindings against actual lowered targets.
4. Repeat with optimized lowering. Saved fixture text must remain unchanged.
5. Require each Invalid fixture to fail in its declared parser/semantic phase with the expected diagnostic fragment. Semantic rejection is checked in both lowering modes.
6. Compile and execute generated C++ in both all-functions and fully optimized modes. Both native drivers use the same explicit expectations as the VM.

The suite reports `LANGUAGE_VALIDATION_PASS` only after all steps pass. A zero exit from source generation alone is not success. Failures name the case, backend, repeat number and expected/actual value, or the unexpected diagnostic.

## Coverage to review

| Declaration | Behaviors |
| --- | --- |
| struct | Defaults, nested/template aliases, inherited fields, generated independent Copy, flat rectangular/jagged/3D indexing, named record fields |
| blueprint | Two independent named expansions, nested expansions, generated nodes, macro calls, preprocessor expansion, inherited literal base initialization/read |
| library | Globals, bare global lookup, overload selection, default inputs, mutable references, repeatable locals, Branch/Sequence order, return from nested callbacks, inclusive/breakable loops, standard Array mutation |
| interface | Diamond inheritance without duplicate events, overload slots, ordinary nodes excluded from vtables, per-instance bindings, graph and library targets, signature/argument rejection, unbinding, nominal restrictions |
| graph | Separate instances, destination.Copy(source), mutable borrowed references, by-value user Copy, temporary destruction, one-time destruction |

Interface declarations are callable contracts. The runner explicitly binds them through VE_EventTable; it does not invent source syntax for automatic binding. Runtime target signatures are built from real lowered parameters, while the native driver uses emitted callable metadata.

## Files

| File | Role |
| --- | --- |
| Language.VoidScript | Human-readable valid code and behavior comments |
| Cases.h | Expected scalar results shared by both backends |
| Invalid/*.VoidScript | One invalid rule per small source file |
| InvalidCases.h | Expected rejection phase and diagnostic fragment |
| Runner.cpp | Parser, source preservation, VM execution and native-source generation |
| MetadataChecks.h | Backend-independent interface schema assertions |
| NativeChecks.inl | Compiled C++ execution and native interface binding checks |
| Run.cmd | Build/run sequence, propagating every failure as a nonzero exit |

These paths are relative to Validation. Extend the source and expectation table together when specifying a new behavior. Do not remove a failing case merely to make the suite green: first decide whether the implementation or the language expectation is wrong.

Generated LanguageRaw/LanguageOptimized.VoidAssembly and LanguageAll/LanguageFull.cpp in Cache/Validation are available for inspection when a case fails.

## Union storage and property cases

The runner loads Validation/Union.VoidScript and Validation/Swizzle.VoidScript.
They cover anonymous union overlap/copy/defaults, mixed/multiple group layouts
and distinct typed property accessors. The vector/property fixture is self-contained
and has no UI framework or Flax math dependency. Invalid fixtures reject global
unions, union properties, struct properties and writes to getter-only properties.

## Attributes and assets

Attribute fixtures cover required tag declarations, target distinctions, namespace lookup, count/type errors and exact use-site locations. Standard attribute schemas come from Standard.VoidScript. ScriptableAssets exercises reflected snapshot/file persistence, text/binary modes, writable marked fields and atomic rejection. RuntimeReflection bindings are generated locally by Tools/GenerateRuntimeReflection.cmd and ignored by Git; regenerate them after changing ReflectionServices.h. The validation runner links these general services for both interpreter and generated C++.
