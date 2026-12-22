# Project settings

A .VoidProject is ordinary VoidScript source containing one library VoidProjectInfo. The shared parser and source reader inspect const fields without executing project code. It is not JSON. Reflection/report JSON is tooling interchange, not the saved project format.

## Descriptor

```voidscript
library VoidProjectInfo
{
    // Void Engine descriptor identity
    const char[] Type = u8"FE_VES_HOST";
    const ulong Version = 0;
    const ulong Info = 0; // 0 library, 1 standalone executable

    const char16[,] SourceFolders = [u"Content", u"Plugins/VoidScript/Content/Standard"];
    const char16[,] VEReflectSourceFolders = [u""];
    const char[] VEReflectGlobalNamespaceOverwrite = u8"FlaxEngine";

    const bool Enabled = true;
    const bool JustInTimeCompile = true;
    const bool PreferedCppCompile = true;

    const char16[] CppOutputFolder = u"Cache/VoidScript/Cpp";
    const char16[] ReflectOutputFolder = u"Source/VoidScript/Host/Generated";
    const char16[] VASMOutputFolder = u"Cache/VoidScript/VASM";
    const char16[] OutputCasheFolder = u"Cache/VoidScript";

    const char[,] Defines = ["PLATFORM_WINDOWS", "WINVER 0x0A00"];
    const char[,] CompilerArguments = [""];
}
```

Public setting spellings, including PreferedCppCompile and OutputCasheFolder, match the implementation. The example uses the settings reader's established character-table syntax. Definitions are strings: a bare macro name or NAME replacement. Do not write JSON name/value pairs in new source.

## Loading and paths

Flax uses `Globals.ProjectFolder/<projectname>Project.VoidProject`. If absent, the shared source builder creates the descriptor without replacing an existing file. Invalid source is reported without rewriting it. C# exposes Document, Library and FilePath through VoidScript.Editor.VoidScriptProject; Apply validates and publishes reflected edits.

Relative paths resolve from the descriptor directory; $(ProjectPath) names that directory. The captured engine root supplies $(EnginePath). Existing source folders are scanned recursively and deduplicated; missing optional folders are ignored. A plugin hosted as its own project can use Content; an application project can also include the plugin standard folder.

The native reflection tool discovers the nearest descriptor or accepts --project PATH. Ambiguous descriptors need an explicit selection. --print-settings prints diagnostic JSON; it does not change the source save format.

## Runtime and output settings

| Field | Effect |
| --- | --- |
| SourceFolders | Source dependency discovery; explicit file imports can narrow the source set |
| Enabled | Allow runtime execution; false means configured C++ output only |
| JustInTimeCompile | Schedule saved-edit compile jobs while execution is enabled |
| PreferedCppCompile | Prefer current compiled function units; use the interpreter while an edited function is rebuilding |
| CppOutputFolder | Emitted C++ and response files |
| VASMOutputFolder | Typed lowered assembly snapshots |
| ReflectOutputFolder | Native reflection/binding outputs |
| OutputCasheFolder | Compiler manifests and native module cache |
| Defines / CompilerArguments | Captured native compiler definitions and semantic options |
| VEReflectSourceFolders | Recursive native C++ discovery, excluding generated/build products |
| VEReflectGlobalNamespaceOverwrite | Namespace assigned only to global C++ declarations |

Empty output paths disable that artifact category. Native compilation needs CppOutputFolder and OutputCasheFolder. Flax requires library Info=0; it owns executable startup.

Settings snapshots are immutable per compilation revision. A result from superseded settings is not installed. Failure to validate new settings retains the previous snapshot.

## Compiler options from Flax

The module .Build.cs captures the selected Flax compiler task after dependency definitions and includes are resolved. It updates Defines and CompilerArguments through the source API, preserving surrounding comments/layout and leaving unchanged files untouched.

Target, platform, architecture, standard, include roots, runtime options and supported semantic flags come from the actual build, rather than a handwritten Windows profile. Reflection intermediates live under Cache/VE_Reflect. VEReflectBuildContext is not needed as a descriptor setting.

Old engine/module/source-file/include/per-type reflection settings remain readable for compatibility but no longer control normal folder reflection. New configurations use VEReflectSourceFolders and the captured compiler options. See [native reflection](Native-Reflection#compiler-context-supplied-by-flax).

## Optional native overrides

| Field | Type | Purpose |
| --- | --- | --- |
| CppCompiler | char16[] | clang++ executable override |
| CppIncludeFolders | char16[,] | Additional include roots |
| CppLibraries | char16[,] | Import/static libraries |
| CppLinkArguments | char[,] | Driver/link options |

VOID_SCRIPT_CPP_COMPILER can select an installed clang++ too. Options must match the host ABI. The Windows host uses the MSVC ABI and host SDK/import libraries.

`OutputCasheFolder/Native/<hash>` holds generated source, response files, compiler diagnostics and the cached DLL. Cache validity includes source, settings, compiler/dependency information and included-header contents. Each interpreter instance loads an isolated copy for library-global state.

Compatible scalar/plain state can transfer across a successful replacement. Managed graph/Wildcard state, pointers and incompatible layouts may require explicit Reload. A native call that has already started is never retried in the interpreter. Generation, compiler, linker and loader failures retain interpreter fallback.

## Schema and editing

Only supported const primitive/array settings are accepted. Type, Version and Info require explicit constant initializers. Unknown/duplicate settings, functions, mutable fields, extra containers, unsupported versions and invalid kinds are rejected. Optional uninitialized fields retain defaults.

Use [source tools](Source-Tools) to read/write the descriptor. Array formatting can preserve layout, adapt to elements per line, or force one element per line. Build capture uses the last mode for Defines and CompilerArguments.

## Generate the project file explicitly

Use **Tools > VoidScript: Generate Project File**. It creates `<projectname>Project.VoidProject` beside the active project's `.flaxproj` and opens it in the source editor. For FDOS the path is `Globals.ProjectFolder/FDOSProject.VoidProject`.

The command uses the same VESourceDocument/source-reflection settings builder as startup loading, then parses and validates the generated VoidScript before activation. It never writes JSON settings or overwrites an existing descriptor. If a valid file already exists it loads and opens that file; if an existing file is invalid, generation reports the load error and leaves its contents intact.

Cooked builds use the final-compilation path described in [Cooking](Cooking); runtime chip programs use the separate restricted VM described in [Chip programs](Chip-Programs).

Default construction fills each SourceBuilder field's initializer before building/parsing the library. Empty character tables use a string row (`[""]`, or `[u""]` for UTF-16), whose NUL terminator provides a known extent. `[,] = []` and `[,] = [[]]` remain invalid inferred-size initializers. The settings reader treats an empty string row as no option/path/macro, rather than producing a blank compiler definition.
