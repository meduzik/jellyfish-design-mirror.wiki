# Concept and Goals

We design our compilation model with the following guiding principles:

- It should be library-aware, i.e. it should help with separating code into parts with explicit dependency graph on each other.

- It should be clear which file contains which entity. Unlike C/C++/C#, not every file should be able to inject symbols into every namespace, making searching for who introduces that `foo::bar` a difficult task.

- It should be possible to perform separate compilation, where different units are compiled by different processes, possibly on different machines.

- Incremental compilation is important. When some change happens, we should require as little recompilation as possible.

- We should not require certain compilation order, nor should one be preferred over another.

- Common work should be shared as much as possible (extracting interfaces, running compile time code execution, instantiating templates with the same arguments)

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


