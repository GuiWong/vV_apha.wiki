# Syntax

## Syntax used in this file:

### Tokens:

Necessary token :
`[ symbol ]`

optional token :
`( symbol )`

Minimum one token from:
`[ (symbol1) (symbol2) (symbol3) ]`

if one token from , need all Necessary token from : 
`( [symbol1] [symbol2] (symbol3) )`

### Types:

a type: 
`<T>`

array of type: 
`<T>[]`

ref of type: 
`(<T>)`


## import

Import Statements are in the form:

`[import type] filename ( [as]  local_name )`

with:
* `[import type]`
    * `include`  do not depend on init state of included file (may allow circular imports)
    * `require`  unimplemented , enforce the order of importing
    * `allow`    barely planned : don't import file , but gives access to it if imported by other  files
* `filename`     
    * name of the file to import
    * Unimplemented : path sovling from [ current working dir , main file pat , importer file path , lib path]
* Optional:
    * ` as `
        * set namespace access for `filename` to a user defined name
    * `local_name`
        * namespace (internal to file) for accessing `filename` var and functions

### Examples:

`include term.vV`

`include term.vV as t`

### Planned Features:

* Modules coded in assembly, imported by classic import statement
    * would allow `sys` or `os` modules ( for argv , envp access )
    * would allow cutting runtime size if some modules are not needed


***


## var declaration

`[ (scope) (access) (variant) ] <Type> (value) name`

## function declaration