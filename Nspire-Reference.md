# Expression Parsing

## Part

`part` is an undocumented function which is extremely useful for parsing and extracting expressions.

`part(expr)` returns the number of terms within `expr`.

`part(expr, n)` returns the `n`-th term from `expr`.

`part(expr, 0)` returns the top-level function/operator term from `expr`.


Threads about this function: 

* [Thread 1](https://www.reddit.com/r/nspire/comments/ihoug1/parseable_solve_function_for_tinspire_cx_cas_cx/)
* [Thread 2](https://www.reddit.com/r/nspire/comments/chtv5l/secret_part_function_and_more_hidden_functions/)
* [Thread 3](https://www.cemetech.net/forum/viewtopic.php?p=280321)
* [party](https://tiplanet.org/forum/viewtopic.php?f=18&t=14019)

## Other Parsing Methods

* `left` and `right` can also be used under specific circumstances.

  Examples:

  * `left(x=1)` returns `x`

  * `right(x=1)` returns `1`

* `exp▶List(Expr, Var)`

## See also

* [[Xcalc: Internal Functions|Xcalc:-Internal-Functions]]
* [[Xcalc: Internal Functions (Expressions)|Xcalc:-Internal-Functions#Expressions]]
* [eval_expr](https://github.com/TI-Planet/eval_expr) (Python utility)
* [Misc thread 1](https://tiplanet.org/forum/viewtopic.php?f=18&t=17772)
* [Structure of expression](https://tiplanet.org/forum/viewtopic.php?f=18&t=13190&start=30)

# Type System

`getType(var)` can determine variable type.

| Name  	| Type 		        |
| ------------- | --------------------- |
| "DATA"        | data variable  	|
| "EXPR"        | symbolic expression  	|
| "FUNC"  	| function 		|
| "LIST"  	| list			|
| "MAT"  	| matrix		|
| "NONE"  	| undefined variable 	|
| "NUM"  	| number		|
| "OTH"  	| unknown type 		|
| "PIC"  	| picture		|
| "PRGM"  	| program		|
| "STR"  	| string		|
| "TEXT"  	| text file		|


# Program Design

There are 2 possible program "types" on Nspire: programs and functions. There are considerable differences (which you can read about in official
documentation), but the biggest pitfall to using programs instead of functions is that you cannot return values. 

It's possible to work around this:

1. Store the desired return value in a global variable.

   `out:=value`

2. Another approach is adding a parameter which is a string of a variable name, then storing the return value in the variable.

   `#out:=value`


Program/Function reference:

* [Reference 1](https://education.ti.com/html/webhelp/nspire/4.2/NAVNC/TI-NspireNavigatorNCHelp_EN/Content/M_Calculator/CA_Creating_UserDef_FunctsPrgms.htm)

* [Reference 2](https://education.ti.com/html/webhelp/nspire/4.2/NAVHH/TI-NspireNavigatorHelp_EN/Content/M_Programming/PR_Getting_Started_ProgramEditor.htm)

* [Reference 3](https://education.ti.com/html/webhelp/nspire/4.2/NAVHH/TI-NspireNavigatorHelp_EN/Content/M_Programming/PR_Differences_Between_Funcs_and_Prgms.htm)

***

# General functions & operators

* `expr(str)`
* `#(str of var name)`


***

# Useful snippets

### Trig function restriction

`0≤x≤2π`

### Add element to array/list/matrix

`rg:=augment(rg, {element})`


### Convert expression to function

`expr("f(x):="&string(fn))`

`#fn(x)`