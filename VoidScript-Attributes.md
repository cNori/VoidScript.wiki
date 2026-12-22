# Attributes

Every attribute use requires a visible `#tag` declaration. Unknown attributes are compile errors. The tag defines where metadata is allowed and the required argument types; its consumer defines behavior. Declaring a tag alone does not create executable code.

```voidscript
#tag [struct,graph] Asset(const bool IsBinary,const wildcard metadata_header)
#tag [field] Savable()
#tag [node] Position(const int X,const int Y)

[Asset(false,u8"Example.Settings")]
struct Settings
{
    [Savable] int Count = 4;
}
```

Tag parameters share the node parameter parser. Tags disallow direction modifiers, references, defaults, exec parameters, bodies and callable modifiers. A trailing semicolon is optional. Parameter names and target names must be distinct. Schemas can overload by argument count; duplicate declarations with the same name and arity are errors.

## Lookup and validation

Tags follow `namespace` and `using` scope. Qualified tag names are supported. An ambiguous imported name is an error. Arguments are checked after parsing and type resolution, before expansion/lowering, using the same parameter compatibility rules as calls. Unsized metadata arrays accept matching literal extents without changing the native-call ABI. Literal encodings, array element types, named constants, `typeof` and resolved value expressions are checked.

A diagnostic identifies the attribute's actual use site. Missing/excess arguments, unresolved arguments, wrong types and wrong placement are errors. An explicit attribute target cannot bypass the actual placement.

| Target | Placement |
| --- | --- |
| `graph`, `struct`, `enum`, `interface`, `blueprint`, `library` | Corresponding container declaration |
| `type` | Graph/struct/enum/interface declaration |
| `node`, `asm`, `macro`, `event` | Callable declaration; node is the general callable target |
| `field` | Container field |
| `parameter`, `input`, `output` | Callable pin declaration |
| `local`, `node_field` | Local storage declaration |
| `property`, `enum_member` | Property or enum member |
| `node_usage`, `argument` | Call placement or argument |
| `expression`, `initializer`, `type_usage`, `group_field` | Value/default/type-format placement |
| `base_type`, `extension`, `type_parameter`, `tag_parameter` | Base, template or tag schema placement |

Aliases such as `param`, `pin`, `node_declaration`, `node_instance` and `call` are accepted. Node declaration metadata does not automatically apply to node usages, and field targets do not include parameters or locals.

## Schema ownership

A tag declaration supplies metadata validation, not behavior. The library,
compiler pass or host that reads the attribute owns its contract. Defining a tag
does not make it a built-in language feature.

| Tags | Consumer / ownership |
| --- | --- |
| Asset, Savable | Optional reflection-based serialization in Content/Serialization/ScriptableAsset.VoidScript; absent from the core standard library |
| Export, ProgramEnttry | Compiler entry/export selection |
| External(Backend, Signature) | External-call binding contract; both arguments are required |
| NativeCppType, NativeCppHeader, NativeCppConstructor, NativeCppCopyConstructor, NativeCppDestructor, BaseImplementation, NativeCallback | Native reflection, construction and callback bridges |
| RuntimeLayout, RuntimeField | Generated lowered-layout descriptions |

The compiler/backend contract schemas are currently supplied by Standard.VoidScript
for compatibility with the default toolchain and generated native declarations.
They are not general-purpose application metadata. Custom libraries declare their
own tags alongside the implementation that consumes them.

Asset and Savable are declared by the serialization library itself. Include that
library in the compilation when using those tags or ScriptableAsset. Standard
alone does not provide them; undeclared attributes remain errors. No compiler
special case or automatic serializer import is added.

Source tools expose tags through C++ `VE_SourceReflect.GetTag`, `GetField`, `GetAllowedTargets`, and C# `VESourceDocument.GetTagTargets`. SourceBuilder supports Tag declarations. Runtime type, field, event and parameter reflection retains attribute names, targets and argument source in both the interpreter and generated C++.

See [scriptable assets](Scriptable-Assets) for ordinary VoidScript code consuming Asset and Savable metadata.