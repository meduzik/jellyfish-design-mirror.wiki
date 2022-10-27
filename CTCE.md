# Motivation

Compile time code can appear in many contexts. Its purpose is to generate code or data based on some compile time environment.

As a basic example, consider generating hashes at runtime:

```
let PasswordHash = sha1!("mypassword");
```

After evaluating, the binary will contain some code similar to

```
let PasswordHash = "91dfd9ddb4198affc5c194cd8ce6d338fde470e2";
```

Some reasons to use compile time code evaluation:

- Process source data represented in some human readable format into a more appropriate representation for runtime consumption.

- Generate boilerplate, e.g. serialization code, scripting language or FFI bindings, RTTI.

- Construct efficient implementation based on known compile time environment: loop unrolling, using SIMD instructions based on target platform.

- Perform compile time checks.

- Implement higher level abstractions for control flow structures, for example programmable semicolons (monads).

# @ Syntax

To force code execution at compile time, one uses `@(expression)` syntax. It evaluates `expression` when the scope in which it exists compiles, with all the names bound so far available to it with appropriate kind change (for example, runtime variables are only available as compiler entities and not for their real value).

Suppose this `expression` evaluates to a value `value` of type `T`. An instance of the typeclass `CTValue[T]` is then looked up:

```
class CTValue[T] {
    type U;
    function reify(t: T): Expr[U];
}
```

The `CTValue[T]::reify` function is invoked on the `value`, producing a new value of type `Expr[U]`.

This expression value is pasted back into the call site, as if it was written directly in the source code, except such paste cannot cause accidental name captures.

Most basic types have `CTValue` instances, for example, integer types reify to an int literal, and `Expr[T]` reifies to itself.

# Quote syntax

To quote an expression (that is, use language syntax to construct `Expr` values), one uses `${expression}`. For example, `${1 + 2}` produces `BinaryExpression(IntegerLiteral(1), IntegerLiteral(2), BinaryOperator::Plus)`.

This is useful when you need to act on an expression directly, rather than on its result.

To then again escape the quoting context and inject a pre computed value, use the embedded `@(expression)` syntax:

```
comptime x = 10;

var expr = ${1 + @(3 + x)};

// turns into

var expr = BinaryExpression(
    IntegerLiteral(1),
    IntegerLiteral(13),
    BinaryOperator::Plus
);
```

# Call! Syntax

Often it is desirable to pass arguments as pure expressions, unevaluated, without cluttering the code with extra quoting syntax. In that case, `func!(arg1, arg2, ...)` syntax comes it help.

It is equivalent to doing this:

```
@(func(${arg1}, ${arg2}, ...))
```

Except when any argument attempts to bind to a non-`Expr` `func` parameter, it is automatically evaluated.

# Symbol Injection

If any CTC runs in the scope with capabilities to introduce new names into it, the entire scope turns into a Compile Time Evaluated Scope (CTES). When any lookup happens into a CTES, the entirety of CTES compile time code must be executed before lookup resolves.

WIP

# Ordered and Unordered Scopes

Function scopes (code scopes) are ordered scopes, unlike most others. For example, the order of definitions in the top level scope does not matter, so it is an unordered scope.

WIP
