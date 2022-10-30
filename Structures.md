# Definition

Structure is a user defined aggregate type. Each object (value) of a structure type consists of a specified collection of members (fields), placed at specific offsets.

# Syntax

General structure definition syntax is:

```
struct structname [genericparams] whereclause {
    var field1 : type1;
    var field2 : type2;
    ...
}
```

Where `structname` is a qualified name, `genericparams` is a parameter list if the structure is generic, and `whereclause` is a set of constraints on these generic parameters, if any.

The following `fieldX` entries define a set of fields each value of the structure type will have.

# Structure Objects

Structure definition introduces the following things:

 - Structure symbol
 - Structure type
 - Structure namespace
 - Structure layout

## Symbol

Structure symbol is known `StructureSymbol`. It can be used for its type, namespace, or layout.

## Type

A user defined name with the structure name is defined in the appropriate scope. The objects of this type are structure values.

## Namespace

A structure namespace is also introduced with the same nae as the type. Initially it contains all the structure fields under their names, as `StructureFieldSymbol` objects. 

## Layout

By default, structure object layout is set according to C rules:

- Structure alignment is the maximum among fields' alignments, or 1.
- Each field is laid out in the order of definition, at the nearest aligned byte, adding padding bytes after the previous field as necessary.
- The structure is then padded up to the nearest structure alignment boundary.

This process can be overwritten by attributes. We do not yet specify how.


