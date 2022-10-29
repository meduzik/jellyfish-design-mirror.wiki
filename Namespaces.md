# Definition

Namespace is a language entity, representing organized collection of names.

Namespace always belongs to a single source unit and cannot span across multiple units.

# Associated Namespaces

Certain language entities, like structures or enumerations, automatically get associated namespace.

This namespace already contains certain names from the entity definition: enumeration constructors, structure fields.

# Namespace Resolution Operator

`::` operator is a namespace resolution operator. It expects a namespace object on the LHS, and a name on the RHS, and looks up the named entity in the namespace.

# Qualified Identifiers in Declarations

It is possible to use qualified identifiers when declaring/defining language entities, for example:

```
function foo::bar();
var limit::min: i32 = 10;
```

In this case, the name is injected into the namespace. The namespace must be local to the source unit. If the namespace does not exist, it is automatically created.

# Automatic Namespace Creation

When a new language entity is declared and it is put into a namespace which wasn't declared yet, such namespace is automatically created.

For example,

```
struct details::Foo {
    var x: i32;
}
```

automatically creates namespace `details` if one does not exist yet.