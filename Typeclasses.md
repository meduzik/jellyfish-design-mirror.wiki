# Definition

Typeclass defines a static interface, list of requirements, or concept in C++ terms.

Typeclass lists a number of language entities and their shape that instances must implement to implement te typeclass.

Typeclasses are always parametrized by at least one parameter.

# Examples

It will be easier to describe typeclasses on concrete examples before going into syntax of semantics.

## Basic Example

```
class Openable[T] {
    function open(t: T);
}
```

This typeclass says that for some type `T` to be `Openable`, it must implement `function open(t: T);`. Typeclasses are nominative, to implement `Openable` for `UserType`, the user must provide an explicit instance - just a free `function open(t: UserType)` is not enough.

```
instance Openable[UserType] {
    function open(t: UserType) {
        writeln("Open Sesame");
    }
}
```

This implements `Openable` typeclass for type `UserType`.

## Multiple Parameters

It is possible to use more than one parameter for typeclass.

```
class Openable[Container, Key, Contents] {
    function open(container: Container, key: Key): Contents;
}

instance Openable[EncryptedString, EncryptionKey, String] {
    function open(container: EncryptedString, key: EncryptionKey): String {
        return container.decrypt(key);
    }
}
```

## Non-function entries

There may be other entries in typeclass beside functions, like constants

```
class HasRange[T] {
    comptime min_value: T;
    comptime max_value: T;
    comptime num_values: IntegerConstant;
}

instance HasRange[u8] {
    comptime min_value = 0;
    comptime max_value = 255;
    comptime num_values = 256;
}
```

Or types

```
class CommonType[A, B] {
    type T;
}

instance CommonType[i32, u32] {
    type T = i64;
}
```

# Generic instances

It is possible to define a whole family of typeclass instances, using generic parameters. These parameters do not have to be a subset of the original typeclass parameters.

## Example

For example, suppose a practical `Print[T]` typeclass, which lets the user print the value of type `T`:

```
class Print[T] {
    function print(stream: Stream, t: T);
}
```

Some concrete instances would be

```
instance Print[i32] {
    function print(stream: Stream, val: i32) {
        stream.write(format::to_string(i32));
    }
}

instance Print[String] {
    function print(stream: Stream, val: String) {
        stream.write(val);
    }
}
```

But then if we also want to be able to print generic type `List[E]`, we can define a whole family of instances, parametrized by type `E`:

```
instance[E] Print[List[E]] {
    function print(stream: Stream, val: List[E]) {
        stream.write("[list]");
    }
}
```

## Constraints

In the former example, we couldn't actually print the elements of the list because the user could've passed a list of something we don't know how to print.

To avoid this, and enforce that the list and its elements are always printable, one has to put a constraint on the generic typeclass instance.

```
instance[E] Print[List[E]] where Print[E] {
    function print(stream: Stream, val: List[E]) {
        stream.write("[");
        for (var elt: val) {
            print(stream, elt);
            stream.write(",");
        }
        stream.write("]");
    }
}
```

In this example `print(stream, elt)` succeeds because it is able to find `Print[E]` instance requirement.

Requirements do not necessarily need to be recursive, or act directly on type parameters.

# Instance Ownership and Orphan Instances

Typeclass instances cannot be declared in just any arbitrary file. If this is the case, then different source files might accidentally select different instances for the same set of arguments.

We limit typeclass instances only to the source units owning at least one of the following:

- The typeclass definition
- Any type named in the instance argument list

If none of these is owned by the source unit, then such typeclass instance is called an orphan instance.

Orphan instances must be treated with caution, requiring explicit imports (or even explicitly naming them).

# Potential Problems

## Overlapping instances

With generic instances it is possible to create overlapping instances, where two or more instances match a particular use site.

We do not yet have a strategy to deal with it gracefully, and would likely refer to Haskell experience.

Some suggested ways to deal with it:

- Introduce some sort of automatic instance ranking like C++ overload resolution mechanism
- Use explicit ranking
- Allow marking instances with some `AllowOverlap` attribute, as in "we don't care which one you select, they are identical semantically"
- Introduce instance naming and require selecting overlapping instance directly

## Undecidable Instances

With generic instances and arbitrary constraints it is relatively easy to create undecidable typeclass instances, where no algorithm can conclusively answer whether an instance exists on not.

Possible solutions:

- Limit instantiation depth like C++ compilers do with templates.
- Identify possible undecided instances and require special attributes (look up Haskell for examples)
