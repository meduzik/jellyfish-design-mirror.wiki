# Concepts

Generics allow creating families of language entities with a single definition, parametrized by arbitrary number of type and non-type parameters.

# Kinds of Generics

Across other languages we have multiple different implementations of generics (in a broad sense). We can identify these major categories:

## Substitution based callee-fail templates

This kind requires monomorphisation and works by substituting the argument in the template body, with minimal or no restrictions of what operations are allowed on the generic parameter.

Such template can be restricted as to what parameters are allowed (via concepts), but these restrictions are superficial and non-enforced on the callee side. For example, the template can use `T + T` for generic parameter `T` without explicitly requiring this operation support from the caller.

## Monomorphic caller-fail generics

This kind also performs monomorphisation, but requires every allowed operation on its generic parameters to be present in the signature.

Given generic arguments satisfying all the requirements, instantiation should never fail except for implementation limits like recursion depth.

## Non-monomorphic runtime generics

This kind of generics is the most restricted one. It requires efficient runtime implementation which can be given arbitrary types satisfying requirements, regardless of whether the types appeared in the program, or are from an external entity like dynamic library.

"Instantiation" should never fail, given that provided arguments match the constraints, as it does not instantiate anything.

Constraints may require runtime materialization: for example, typeclass constraints require runtime witness object of the typeclass to be passed.

# Generic Parameter Availability

Generic parameters become available at different time.

The most "friendly" for the compiler is `comptime` values, which can be computed exactly at compile time. These values can be substituted directly, inspected via compiler facilities, and generally used in any context.

The next kind is `linktime` values. An example would be partial array size. Such parameters cannot be inspected, as their exact value isn't known until all compilation is done. They still can be used in some contexts, for example to initialize global constant.

Moving closer to runtime, there are `loadtime` values. These only become available when the program is loaded on the target machine to be executed. An example would be the address of a function.

Finally, there are `runtime` values. The most broad class of values where anything computed at runtime belongs. Runtime values can only be used by non-monomorphic runtime generics.

