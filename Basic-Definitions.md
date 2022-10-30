# Undefined Behavior

When a program invokes undefined behavior, no requirements are imposed on what the program is allowed to do.

# Unspecified Behavior

Unspecified behavior is a situation where a certain number of options is provided for the implementation to choose from.

The choice does not have to be documented by the implementation, and it does not have to be consistent.

Each case of unspecified behavior, even with the same inputs, is allowed to choose different option from the list.

# Implementation Defined Behavior

Implementation defined behavior is a behavior for which the implementation is allowed to choose what to do. Generally such behavior is impossible to define in this documentation, due to being very platform specific or target specific.

The implementation must document its choice, and should, in general, stick to this choice.

# Implementation Defined Signal

Implementation defined signal means any program interrupt, like thrown exception, OS signal, program termination, special function call etc.

The program must not continue past the point of signal, except when the signal is handled in an implementation-defined way by the program or external means (for example, by using Continue in a debugger).

