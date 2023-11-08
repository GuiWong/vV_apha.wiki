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
### `[import type]`
* `include`  do not depend on init state of included file (may allow circular imports)
* `require`  unimplemented , enforce the order of importing * `allow`    barely planned : don't import file , but gives access to it if imported by other  files
###`filename`     
* name of the file to import
* Unimplemented : path sovling from [ current working dir , main file pat , importer file path , lib path]
### Optional:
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

`[ (scope) (access) (variant) ] [ (Type) (value) ] name`

with:
 * minimum one from `[ (scope) (access) (variant) ]` to start a var declaration
    * Order Matters! `[access] [scope] ...` is not valid
  
 * a [Type] , a [Value] or both
 * a name

### `[Scope]`

 * `global`
   * stored in .bss or .data
    * permanent lifetime 
 * `local`
    * stored on stack
    * current function lifetime
 * default to:
    * local if in a func
    * global if outside a func

### `[access]`

 * `public`
    * Accessible from any file
 * `protected`
    * Can read value from any file
    * Only "Owner" File can modify value
 * `private`
    * Only accessible from "Owner" file
 * Default to:
    * `public`

### `[variant]`

 * `var`
    * variable. value can change
 * `const`
    * constant. can't change value
 * Default to:
    * `var`

### `[type]`

 * The type of the variable.   
see [*Types*](https://github.com/GuiWong/vV_apha/wiki/Missing-Page)


### `[Value]`

 * The value of the variable.   
see [*Value_Parsing*](https://github.com/GuiWong/vV_apha/wiki/Missing-Page)


### `name`

 * The name of the variable.  
    * Can't name 2 vars with the same name  

### Examples:

    global public var <T> [value] name 
    var <T> [value] name
    global <T> [value] name
    public <T> [value] name    
are equivalent

    public global <T> [value] name    
is invalid (bad order)

    var <T> name    
var is uninitialised

    var [value] name    
var type is defined from [*value*](https://github.com/GuiWong/vV_apha/wiki/Missing-Page)

### Planned Feature:

 * member var ( array.size )
    * need a member_solving Operand (`:`)
    * will need some changes in var parsing/solving (in progress)
 * Dope Vector [*Types*](https://github.com/GuiWong/vV_apha/wiki/Missing-Page)
    * Dope Array
    * String Type
        * Basic (ascii)
        * advanced (utf-8)


***





## function declaration