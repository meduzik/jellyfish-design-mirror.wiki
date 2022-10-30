# Goals

Compile time constant folding should be performed with arbitrary precision, performing checked truncation at the end.

For runtime integer arithmetic, we should eliminate undefined behavior. Having such a widespread source of undefined behavior seriously impairs user's ability to debug and trace error sources.

# Arithmetic Result

Basic arithmetic operations are `+`, `-`, `*`, `<<`.

When basic arithmetic operator is applied to at least one runtime argument, the result is of type `ArithmeticResult`.

When `ArithmeticResult` is converted back to a fixed size integer type, the result must equal to the mathematical value of the expression, unless this value is outside of the target type range. In that case, the program may:

- Produce any valid value of the target type.
  
- Raise an implementation defined signal.

It is possible to efficiently implement this by using wrapping arithmetic.

# Comparison

When comparing `ArithmeticResult` to another `ArithmeticResult`, or another integer type, the result must be equal to mathematical truth.

TBD if this is possible to do efficiently.

# About Division 

Division operators are `/`, `%`, and `>>`.

It is impossible to guarantee correct integer division results without sacrificing efficiency.

WIP.

