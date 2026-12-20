# Literal shapes, templates, and extensions

This page defines the current template, array and synthetic-record syntax and the shared interpreter/C++ storage contract.

## Types and parameters

A template is declared as `graph|blueprint|struct|interface Name<restriction alias, ...>`.
`Wildcard` accepts any type. A known type restricts an argument to that type or a
nominally derived/implementing type. An unqualified unresolved type identifier in
restriction position introduces a synthetic type parameter (C++/C# style):

```voidscript
graph Array<T type> : const type[count] { }
graph Set<T type> : const {type Value}[count] { }
graph Dictionary<K key,V value> : const {key Key,value Value}[count] { }
graph Array2D<T type> : const type[cX,cY] { }
graph Array3D<T type> : const type[cX,cY,cZ] { }
graph ArrayOfArrays2D<T type> : const type[cA][cB] { }
graph Component<UI.ISlot SlotType> { SlotType Slot; }
```

For `Array<int>`, both `T` and `type` bind to int. A known restriction is resolved
before considering a synthetic parameter; a qualified unknown restriction is an
error. Repeated synthetic names must bind to the same structural type. Parameters
are substituted before callable lookup, lowering, and optimization. They are not
runtime Wildcard boxes. Explicit Wildcard arguments retain runtime Wildcard storage.

## Literal shapes

- `{type Name,...}` is a synthetic record with required, unique member names.
- `type[count]` is an array.
- `type[cX,cY,cZ]` is one flat rectangular array with product(cX,cY,cZ) elements.
- `type[cA][cB]` is an array of arrays. Each inner array has its own length/storage.
- These forms compose recursively. Legacy `Wildcard{...}` remains readable.
- `const` before an aggregate makes the aggregate readonly.
- `const_int`, `const_bool`, `const_char8`, `const_float`, etc. name the built-in
  literal representations. This is separate from the readonly storage qualifier:
  `const const_int[count]` is a readonly array of built-in integer literals.

- `const_char8` and `const_char16` use UTF-8/UTF-16 code units respectively.
```voidscript
const {const_char8[length] value}[count] Set = {"A","B","C","D"};
const {const_int key,const_char8[length] value}[count] Pairs = [{0,"F"},{1,"4"}];
const const_int[count] Numbers = [0,1,2,3,4];
const const_int[rows][columns] Jagged = [[0,1],[0,1,2]];
const const_int[x,y] Rect = [[0,1],[2,3]];
const const_int[x,y,z] Cube = [[[0,1],[2,3]],[[4,5],[6,7]]];
```

Extent identifiers on literal declarations are inferred from the initializer at
their shape level. Rectangular rows must agree when dimensions are inferred. For
jagged arrays the inner capture is local to each child; it is not one shared size.
Text initializes character arrays with their encoded code units and a terminator.
An array of single-field records accepts scalar elements without record braces;
its outer initializer may use `{...}` or `[...]`. This shorthand is type directed
and does not turn a multi-field record or an ordinary array into a set.

Fixed explicit extents retain existing partial/default initialization behavior.
Empty or ambiguous inferred rectangular dimensions require explicit extents.
Initializer shape is checked even when no dimension name needs inference.
A scalar is not broadcast into an array: `const bool[,] Values = false;` is
invalid. Array/group nesting, explicit dimension bounds and directly known
literal element types are checked while reading declarations. Omitted rectangular
extents such as `[,]` are inferred from nested initializer rows. Character rows
may use text literals; their inferred rectangular width includes the terminator
and accommodates the longest text row. These syntax/literal checks do not replace
symbol/type resolution for non-literal expressions.

After type resolution, declaration initializers are checked against the destination type, including nested array/record elements and parameter defaults. A string cannot initialize a boolean through parentheses, an alias or a named value. Numeric literals must fit their destination; floating-point literals do not implicitly become integers. `null` is accepted for nullable graph/event/address storage, but a numeric literal is not a `MemoryAddress`. These checks validate supported initializer expressions; they do not add assignment operators or execute default expressions.

## Template construction and base

A template extension is the typed literal accepted by the implementation. Extent
names in that extension are inferred/captured at construction, not extra template
arguments. Thus `Array<int>` accepts int arrays of different lengths without
changing the element parameter to an array-shaped parameter.

`base` accesses the actual extension value with its type and const restrictions.
For a literal array extension, `base[index]` and nested/member paths access that
literal; they do not alias arbitrary Data/Size fields owned by the graph. The
implementation may read the literal to initialize its own runtime storage.
Readonly extension writes must be rejected. Ordinary graph/interface inheritance
retains its existing base receiver behavior.

Braces and array shapes describe data only. Uniqueness, lookup, allocation, and
runtime mutation belong to the selected Set/Dictionary/Array implementation.
Interpreter and native generation must agree on layout, initializer values,
member access, bounds, and lifecycle. No undeclared helper call is inferred from
an implementation name.
Blueprints remain generators. Their fields and nodes are expanded into the owning
graph/library, with separate names for each named instance; there is no runtime
blueprint object. A literal extension contributes a readonly base buffer to those
inlined fields. Make initializes that instance's buffer, and its other methods may
read it afterwards. Blueprint inheritance uses the same expansion; `base.Method`
selects the inherited node implementation with the current graph receiver. This applies to node bodies as well as fields: inherited blueprint nodes expand into the owner and retain their base bindings.
Local aggregate defaults are initialized per invocation, remain alive while an
invocation is suspended, and release owned aggregate storage at completion/failure.

The standard scalar wrappers use `struct int : const_int` (and equivalent forms
for other built-ins). Literal type reflection is distinct from the wrapper API
and from the const qualifier on a field or parameter; both backends retain that
same distinction.

## Recursive compatibility syntax

The transitional Wildcard{...} group marker remains readable. Members still need names, except for the optional direct array-element wrapper described below.

```voidscript
Wildcard{Wildcard[{Wildcard A,Wildcard[{int B,Wildcard C}] Inner}] Outer} value;
```

A named direct array element, such as `Wildcard[{int X,int Y} Element] items`, adds the wrapper to access: `items[i].Element.X`. Without Element, access is `items[i].X`. A nested group member outside that optional array-element position requires its own name. Numeric member paths such as .0 are not the access syntax.

Rectangular arrays currently expose flat indexing. The declared dimension product determines storage; coordinate-list indexing such as data[x,y] is separate work.
