# Definition

Function is an executable subroutine, taking a fixed list of input values, and producing an output value.

# Syntax

General function definition syntax is:

```
function funcname [genericparams] (parameter1: type1, parameter2: type2, ...) : return_type whereclause {
    function_body
}
```

Where `funcname` is a qualified name, `genericparams` is a parameter list if the function is generic, and `whereclause` is a set of constraints on these generic parameters, if any.

The list of `parameter1 : type1` entries define a list of arguments the function takes as input, `return_type` defines the return value type of the function.

When omitted, `return_type` is assumed to be `unit`.

Consecutive parameters of the same type can be grouped together by omitting a comma between their names:

```
function min(a b: i32): i32;
```

If the function body is omitted, `;` must be used in place of `{ function_body }`. This creates a function declaration, and implies that the function is defined somewhere else. Useful for interface declaration, and/or typeclass entries with no default implementation.

A function body can also be replaced with `= function_definition;` where `function_definition` is TBD, but most likely some sort of macro or intrinsic, binding the function to an FFI entity, or some other kind of executable code source.

# Overloading

It is not yet clear whether we support function overloading or not. Typeclasses can be used as a more desirable form of function overloading.

If we decide to support it, the following is likely to apply:

- Function can only be overloaded within the same translation unit, so that overload set is closed.

- Overload selection either follow explicit ranking, natural ranking, or refuses to compile with overlapping overloads.

By natural ranking we mean cases like

```
function min(a b: i32): i32;
function min[T](a b: T): T where Comparable[T];
```

where one function works on a strict subset of the other.

- Additionally, we might want to employ the same resolution strategy we use for overlapping typeclass instances, to make the language more consistent.
