# KL Language Reference

KL is a low-level programming language, designed to be (relatively) easy to parse and compile.

This document is a WIP.

# Table of Contents

- [KL Language Reference](#kl-language-reference)
  - [Syntax](#syntax)
  - [Data Types](#data-types)
    - [Type Checking](#type-checking)
    - [Casting](#casting)
  - [Functions](#functions)
    - [Top-level Declarations](#top-level-declarations)
      - [`import`](#import)
      - [`import-defs`](#import-defs)
      - [`fn`](#fn)
      - [`struct`](#struct)
      - [`static`](#static)
    - [Declarations](#declarations)
      - [`while`](#while)
      - [`cond`](#cond)
      - [`switch`](#switch)
      - [`local`](#local)
      - [`return`](#return)
      - [`set-8`, `set-16`, `set-32`](#set-8-set-16-set-32)
      - [`set-var`](#set-var)
      - [`set`](#set)
    - [Built-in Functions](#built-in-functions)
      - [`+`, `-`, `*`, `/`, `%`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&`, `|`, `<<`, `>>`](#---------------)
      - [`get-8`, `get-16`, `get-32`](#get-8-get-16-get-32)
      - [`get`](#get)
      - [`size`](#size)
      - [`cast`](#cast)
      - [`addr`](#addr)
      - [`bool`](#bool)
      - [`true`, `false`](#true-false)
      - [`elem-8`, `elem-16`, `elem-32`](#elem-8-elem-16-elem-32)
      - [`elem-var`](#elem-var)
      - [`len-var`](#len-var)
      - [`asm`](#asm)
      - [`data`](#data)
    - [Directives](#directives)
      - [`@private`](#private)
      - [`@namespace`](#namespace)
      - [`@using`](#using)
    - [Macros](#macros)
      - [`zero`](#zero)
      - [`str`](#str)

## Syntax

KL has a Lisp-like syntax, with support for lists, integer, string and character literals.

## Data Types

The primitive data types present in KL are:

- `uint8`
- `uint16`
- `uint32`
- `int8`
- `int16`
- `int32`

⚠️ Note|
-|
Signed data types aren't fully working yet|

No pointer, string, or array types exist. Instead, `uint32` is used for storing addresses to data.

### Type Checking

The KL compiler has support for three modes of type checking: loose, strict, and off.

In strict mode, the compiler only allows operations between values of the exact same type.

In loose mode, the compiler allows operations between integers of different types if they have the same signedness, implicitly casting the result to the bigger type.

⚠️ Note|
-|
Loose mode is currently broken and doesn't type check at all|

When turned off, the compiler performs no type checks and doesn't compute or store any type information.

### Casting

Casting can be done with the built-in `cast` function. No checks are performed and the data isn't modified.

## Functions

Format: `(function-name <parameter-name: parameter-type>): return-type`

Type glossary:

Name|Definition|Example
-|-|-
`ident`|Identifier, valid variable name|`foo-bar546`
`top-level decl`|Top-level declaration|`(fn void foo (uint32 bar) (return bar))`
`decl`|Declaration|`(local uint16 x 5)`
`expr`|Expression|`(+ foo bar)`
`int`|Any integer value|`123456`
`struct`|Any struct type|`(struct foo (uint32 bar)) ... foo`
`string`|List of `uint8`|`(104 101 108 108 111)`
`type`|Any primitive type|`uint8`

For parameters:

Modifier|Definition
-|-
`+`|One or more values
`?`|Optional
`*`|Zero or more values

### Top-level Declarations

#### `import`

- `(import <path: string>)`

Imports the definitions from another file.

#### `import-defs`

- `(import-defs <defs: top-level decl>+)`

Imports the top-level declarations from `defs`.

#### `fn`

- `(fn <return-type: type> <name: ident> (<parameter: (<parameter-type: type> <parameter-name: ident>)>*) <body: decl>+)`

Defines a function.

#### `struct`

- `(struct <name: ident> <field: (<field-type: type> <field-name: ident>)>+)`

Defines a struct.

#### `static`

- `(static <type: type> <name: ident> <value: int>?)`

Defines a static variable with an initial value, or 0 if `value` is not set.

- `(static <type: type> <name: ident> <value: list of int>)`

Defines a static array, where each element has type `type`.

### Declarations

#### `while`

- `(while <cond: expr> <body: decl>*)`

While `cond` is true (sets the compare flag), run `body`.

#### `cond`

- `(cond <branch: <branch-cond: expr> (<branch-body: decl>*)>+)`

Starting from the top, check the `branch-cond` of every `branch`. If one of them is true, run the corresponding `branch-body` then jump to the end.

#### `switch`

- `(switch <value: expr> <branch: <branch-value: expr> (<branch-body: decl>+)>+)`

Starting from the top, check the `branch-value` of every `branch`. If one of them is equal to `value`, run the corresponding `branch-body` then jump to the end.

#### `local`

- `(local <type: type> <name: ident> <value: expr>?)`

Defines a local variable with an initial value, or 0 if `value` is not set.

#### `return`

- `(return <value: expr>)`

Returns `value` from a function.

#### `set-8`, `set-16`, `set-32`

- `(set-8 <address: expr> <value: uint8>)`
- `(set-16 <address: expr> <value: uint16>)`
- `(set-32 <address: expr> <value: uint32>)`

Writes the specified value to `address` in memory.

#### `set-var`

- `(set-var <variable: ident> <value: expr>)`

Sets `variable` to `value`.

#### `set`

- `(set <struct-name: ident>.<struct-field: ident> <struct-address: expr> <value: expr>)`

Sets the field `struct-field` from the struct at `struct-address`, which is of type `struct-name`, to `value`.

### Built-in Functions

#### `+`, `-`, `*`, `/`, `%`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&`, `|`, `<<`, `>>`

- `(+ <lhs: expr> <rhs: expr>)`
- `(- <lhs: expr> <rhs: expr>)`
- `(* <lhs: expr> <rhs: expr>)`
- `(/ <lhs: expr> <rhs: expr>)`
- `(% <lhs: expr> <rhs: expr>)`
- `(< <lhs: expr> <rhs: expr>)`
- `(> <lhs: expr> <rhs: expr>)`
- `(<= <lhs: expr> <rhs: expr>)`
- `(>= <lhs: expr> <rhs: expr>)`
- `(== <lhs: expr> <rhs: expr>)`
- `(!= <lhs: expr> <rhs: expr>)`
- `(& <lhs: expr> <rhs: expr>)`
- `(| <lhs: expr> <rhs: expr>)`
- `(<< <lhs: expr> <rhs: expr>)`
- `(>> <lhs: expr> <rhs: expr>)`

Binary operators.

⚠️ Note|
-|
Some binary operators don't work properly with signed numbers yet|

#### `get-8`, `get-16`, `get-32`

- `(get-8 <address: expr>): uint8`
- `(get-16 <address: expr>): uint16`
- `(get-32 <address: expr>): uint32`

Reads an integer from the specified address.

#### `get`

- `(get <struct-name: ident>.<struct-field: ident> <struct-address: expr>): type of struct-field`

Gets the field `struct-field` from the struct at `struct-address`, which is of type `struct-name`.

#### `size`

- `(size <struct: struct>): uint32`
- `(size <type: type>): uint32`

Gets size in bytes of the specified type.

#### `cast`

- `(cast <type: type> <value: expr>): type of type`

Casts `value` to `type`. No checks are performed and `value` isn't modified.

#### `addr`

- `(addr <variable: ident>): uint32`
- `&<variable: ident>: uint32`

Gets the address of `variable`.

⚠️ Note|
-|
Technically any value or expression is accepted, however using anything else than a variable name may cause undefined behavior|

The second form is special syntax that works with variable names only.

#### `bool`

- `(bool): uint8`

Returns 1 if the compare flag is set, 0 otherwise.

⚠️ Note|
-|
Only use after an expression that modifies the compare flag, otherwise it may cause undefined behavior|

#### `true`, `false`

- `(true)`
- `(false)`

Sets or clears the compare flag. Useful for "else" branches in `cond` statements or infinite `while` loops.

#### `elem-8`, `elem-16`, `elem-32`

- `(elem-8 <address: expr> <index: expr>): uint8`
- `(elem-16 <address: expr> <index: expr>): uint16`
- `(elem-32 <address: expr> <index: expr>): uint32`

Gets the `index`th element of array at `address`.

#### `elem-var`

- `(elem-var <variable: ident> <index: expr>): type of variable`

Gets the `index`th element of array `variable`.

#### `len-var`

- `(len-var <variable: ident>): uint32`

Gets the length of a static array.

#### `asm`

- `(asm <asm: string>+)`

Emits assembly.

#### `data`

- `(data <type: type> <value: int>): type of type`
- `(data <type: type> <value: list of int>): type of type`

Statically allocates unnamed data. Note that `addr` can safely be used with this function.

### Directives

#### `@private`

- `(@private)`

Defines the next top-level declaration as private, making it only accessible from the current file.

#### `@namespace`

- `(@namespace <namespace: ident>)`

Defines the namespace to include the following top-level declarations in.

#### `@using`

- `(@using <namespace: ident>)`

Imports items from a namespace to the global scope, to be accessible without the namespace prefix.

### Macros

⚠️ Note|
-|
Macros are currently only defined in the compiler and can't be created in KL code|

#### `zero`

- `(zero <zeroes: int>): list of int`

Creates a list of zeroes of length `zeroes`.

- `(zero <type: struct>): list of int`
- `(zero <type: type>): list of int`

Creates a list of zeroes of length `(size type)`.

#### `str`

- `(str <string: string>): int`

Shortcut for `(addr (data uint8 string))`, statically allocates `str` and returns the address to it.