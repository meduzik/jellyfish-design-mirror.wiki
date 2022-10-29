# Name Lookup

The goal of name lookup mechanism is to always know where to look for a certain name definition. In a sense, a name is like an address, always pointing to no more than a single unit.

Resolving identifiers is performed with the usual scoping rules, where more recent name binding shadows outer bindings.

Every scope or namespace either explicitly lists its contents, or re-export other namespace without changes. No import statement is allowed to inject names using wildcards.

# Import

Import serves the purpose of bringing names from other source units into the scope.

The syntax is

```
import "module/unit" [as localname] [namemap];
```

Where `module` is the local module name for the imported module, and `unit` is imported source unit path.

When none of `as` or `namemap` blocks are present, the unit is imported as local name matching the last component of the import path.

When `as localname` is present, the unit is imported as `localname`.

The `namemap` component is designed to selectively and precisely import only the required names.

It is a recursive list with the following scheme:

```
{
    qualified_name1 [as localname1] [namemap1],
    qualified_name2 [as localname2] [namemap2],
    ...
}
```
where `qualified_nameX` is a name from the imported unit.

When non of `localnameX` or `namemapX` blocks are present, it is imported as a local unqualified name under its unqualified name from the imported unit.

When `localnameX` is present, the name is imported under the `localnameX`.

When `namemapX` is present, the same procedure recursively applies to the contents of `qualified_nameX` language entity.

# Using

Using serves the purpose of bringing names from some namespace into scope.

The syntax is

```
using entity_reference [as localname] [namemap];
```

It works very similar to `import`, except it brings into scope the names from `entity_reference` instead of some source units, and when none of `[as localname]` or `[namemap]` blocks are present, the namespace is aliased as an unqualified local name matching the unqualified name of the namespace_reference.

This makes `using unqual_name;` a useless statement, as it just attempts to expose `unqual_name` namespace under `unqual_name` name.

However, `using foo::bar;` is useful, as it exposes `bar` from `foo` namespace as a local unqualified symbol `bar`.

# Exporting Names

Most statements introducing names into scope support `public` keyword.

Statements marked with `public` keyword mark their introduced names as publicly available. Only publicly available symbols can be imported from other source units.

If you need to re-declare some name as public outside of its declaration, use `public using name;`

WIP. It is yet unclear how `public` affects the contents of a public namespace. Do we need to mark every namespace name as public or not.