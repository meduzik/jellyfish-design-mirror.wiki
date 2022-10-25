The goal of name lookup mechanism is to always know where to look for a certain name definition. In a sense, a name is like an address, always pointing to no more than a single unit.

Resolving identifiers is performed with the usual scoping rules, where more recent name binding shadows outer bindings.

Every scope or namespace either explicitly lists its contents, or re-export other namespace without changes. No import statement is allowed to inject names using wildcards.