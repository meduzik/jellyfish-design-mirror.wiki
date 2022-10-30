# Concept and Goals
The goal for the syntax design is to stay relatively close to C-like languages with familiar (to most programmers) brace/semicolon syntax.

However, we put bigger emphasis on tooling and IDE support. Therefore, we should avoid certain syntactic constructs which are relatively easy for humans to parse but are difficult or confusing for tools. For example, we should keep our grammar context free and as deterministic as possible.

We should keep in mind that the context of the code is not always available for the tool, for various reasons: difficulty of configuration for online code editors like github, non-IDE tools with syntax highlighting, even IDE's have trouble parsing code where dependencies are missing, not yet scanned, misconfigured, or have syntactic errors. Parsing should be recoverable even when missing big chunks of context, contains syntatic errors, or missing parts of the code in the middle of some function that the user is yet to write.

Ideally we want the code to look somewhat like a text, and less like a string of random symbols. While expressive and concise symbol-based syntax is tempting, it really hurts the readability when it becomes de facto coding standard in a language.

# Import Statement
EBNF:

```
import-stmt = "import", module-designator, ["as", target-designator], [subset-import], ";" ;
subset-import = "{", subset-import-item, {subset-import-item} ,"}" ;'
subset-import-item = source-designator, ["as", target-designator], [subset-import] ;
module-designator = literal-string;
target-designator = identifier, {"::", identifier};
source-designator = identifier, {"::", identifier};
```

Examples:

```
import "std/math"; // Import `math` unit from module `std`, as a local `math` namespace

import "zlib/decode" as zlibdec; // Import `decode` unit from module `zlib` as a local `zlibdec` namespace

import "std/math" {sin, cos, tan}; // Import names `sin`, `cos` and `tan` from `math` unit in `std` module

import "engine/log" as log {details::ExtraLevels as loglevels}; 
// Import unit `log` from module `engine` as a local namespace `log`, 
// and `details::ExtraLevels` symbol from the same unit as `loglevels` local symbol
```

# Using Statement

```
using-stmt = "using", qual-id, ["as", target-designator], [subset-import], ";";
```

# Namespace Statement

```
namespace-stmt = "namespace", qual-id, "{", namespace-contents, "}";
qual-id = identifier, {"::", identifier};
```

Examples:

```
namespace foo {}
// declares empty namespace `foo`

namespace foo::bar {}
// declares empty namespace `bar` inside namespace `foo`

namespace foo {
    namespace bar {
    }
}
// same as before
```

# Struct Definition

```
struct-definition = "struct", qual-id, [generic-params], [where-clause], "{", struct-body, "}";
```