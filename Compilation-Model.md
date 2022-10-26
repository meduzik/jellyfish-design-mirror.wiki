# Concept and Goals

We design our compilation model with the following guiding principles:

- It should be library-aware, i.e. it should help with separating code into parts with explicit dependency graph on each other.

- It should be clear which file contains which entity. Unlike C/C++/C#, not every file should be able to inject symbols into every namespace, making searching for who introduces that `foo::bar` a difficult task.

- It should be possible to perform separate compilation, where different units are compiled by different processes, possibly on different machines.

- Incremental compilation is important. When some change happens, we should require as little recompilation as possible.

- We should not require certain compilation order, nor should one be preferred over another.

- Common work should be shared as much as possible (extracting interfaces, running compile time code execution, instantiating templates with the same arguments).

- Building software in low level languages is a complex task. We shouldn't try to avoid or hide its complexity behind some faulty and incomplete yet simple facade. Instead, we should embrace it and provide the user with all the necessary tools to control the complexity.

# Full Project Information

When requesting a compilation task the user must provide the compiler with all the info about the project, not just immediate compilation command.

Think of it like this, with C compilation model we run

```
gcc -Iinclude -I../library/include -DLIBRARY_STATIC=1 -DASSERTS -DNDEBUG foo.cpp -o foo.o -C
gcc -Iinclude -I../library/include -DLIBRARY_STATIC=1 -DNDEBUG bar.cpp -o bar.o -C
gcc -fPIE foo.o bar.o -o foo
```

Where each individual command is not aware of all others.

In Jellyfish, we must first write down our full compilation manifest (`manifest.txt`):

```
foo.o: -Iinclude -I../library/include -DLIBRARY_STATIC=1 -DASSERTS -DNDEBUG foo.cpp -C
bar.o: -Iinclude -I../library/include -DLIBRARY_STATIC=1 -DNDEBUG bar.cpp -C
foo: -fPIE foo.o bar.o
```

And then invoke the compiler, passing the manifest and our actual request:

```
jfc manifest.txt foo.o
```

This way, our compiler has full information on where to look for, and what to do with dependencies of our currently requested item.

We can then have non transitive compilation options, which is not possible in C. For example, `bar.c` might compile with `-DASSERTS`, but include `foo.h` which does not inherit `-DASSERTS` and is parsed with no asserts enabled.

Thus we make every compiled file have a unique, static instantiation, greatly simplifying caching, incremental compilation, IDE work, etc.

# Modules

Module is a structural unit of any Jellyfish project. Module is closer to what C/C++ languages call a library.

Modules in a project form an acyclic dependency graph. *While it looks technically possible to drop the acyclic requirement, it requires a lot of work for seemingly no practical benefit. Actual projects do not have static circular dependencies between libraries, or these dependencies can be refactored, or moved to runtime.*''

Module has a canonical name, by which it is known to the compiler, and which appears in the debug info (for example, stack traces). However, other modules do not necessarily call it by its canonical name.

Instead, each module has a dictionary of its dependencies, mapping names (local module alias) to other modules.

This has certain benefits.

- Allows multiple versions of the same module within a single application with no conflicts, when given different canonical names.

- Allows using modules for dependency resolution which weren't originally intended by the author. For example, if `TextLayout` module expects `FontRender` module, but the user decides to use `BetterFontRender` with a matching interface (or even a `BetterFontRenderAdapter` which re-exports `BetterFontRender` with interface matching `FontRender`), then the user might provide `BetterFontRender` to `TextLayout` under `FontRender` alias. 

- Allows using the same umbrella module to satisfy multiple dependencies. For example, if user's module wants `BigInt`, `BigDecimal` and `BigComplex` modules, they can use `BigNumber` library fopr all three, assuming it exports all the required public interfaces.

*We do not yet know if we are going to implement some interface defnition language to match against module interface for compatibility checking. It looks promising, but it is not a high priority.*

A project cotains flat list of modules, under their canonical names. Each module entry defines how to assemble the module, including its dependency map and configuration options.

Example:

```
std:
    source: ~/jellyfish/std
    options:
        debug: true

zlib:
    source: ~/thirdparty/zlib
    options:
        debug: false
    dependencies:
        std: std

libpng:
    source: ~/thirdparty/libpng
    options:
        debug: false
    dependencies:
        std: std
        zlib: zlib

zlib_debug:
    source: ~/thirdparty/zlib
    options:
        debug: true
    dependencies:
        std: std

app:
    source: ~/projects/app
    options:
        debug: true
    dependencies:
        std: std
        libpng: libpng
        zlib: zlib_debug
```

In this example, `app` module uses `std` and `libpng` modules under their canonical names. But the user wants to debug some issue with compressed data, so they use a different, debug build of `zlib` under the canonical name `zlib_debug`. The `app` module, however, uses it under `zlib` alias to avoid changing any code.

They don't want to unnecessarily slow down `libpng`, which also relies on `zlib`, so they use a release version of `zlib` for `libpng`.

A module can only see the modules explicitly specified as its dependencies, and only under their canonical names.

So, `app` module cannot access non-debug `zlib` module, and it cannot use `zlib_debug` name internlly to access `zlib_debug` module. It must use the alias name `zlib` to access `zlib_debug` module.

