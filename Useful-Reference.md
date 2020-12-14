# Part function

`part` is an undocumented function which is extremely useful for parsing and extracting expressions.

`part(expr)` returns the number of terms within `expr`.

`part(expr, n)` returns the `n`-th term from `expr`.


Some threads about this function: [Thread 1](https://www.reddit.com/r/nspire/comments/ihoug1/parseable_solve_function_for_tinspire_cx_cas_cx/), 
[Thread 2](https://www.reddit.com/r/nspire/comments/chtv5l/secret_part_function_and_more_hidden_functions/)


***

# Useful snippets

### Add element to array/list/matrix

`rg:=augment(rg, {element})`


### Convert expression to function

`expr("f(x):="&string(fn))`