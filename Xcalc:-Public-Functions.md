<h2>Public Functions</h2>


### **def(expr)**

* _Description:_ Domain of *expr*

* _Type:_ `Program`

* _Output:_ Stores result in global variable <ins>def_val</ins>, and full result in global variable <ins>def_val_raw</ins>


### **def_info(expr, print)**

* _Description:_ Domain analysis of *expr* and derivative of *expr*. Displays info if *print* is `true`

* _Type:_ `Program`

* _Output:_ Stores whether the domains are equal in global variable <ins>def_match</ins>


### **def_print(expr)**

* _Description:_ Same as **def(expr)** but prints out <ins>def_val</ins> and <ins>def_val_raw</ins> 

* _Type:_ `Program`


### **def2(expr, var)**

* _Description:_ Domain of *expr* with variable *var*

* _Type:_ `Function`

* _Output:_ Returns list of values where *expr* is undefined


### **range(function)**

* _Description:_ Range of *function*

* _Type:_ `Function`


### **fn_info(function)**

* _Description:_ Analysis of *function*

* _Type:_ `Program`

* _Output:_ Displays the following:
  * Domain
  * Min and max
  * Intercepts (x and y)
  * Parity
  * Asymptotes (horizontal and vertical)



### **inverse(function)**

* _Description:_ Inverse function of *function*

* _Type:_ `Function`


### **rational_fn(num, den)**

* _Description:_ Rational function analysis (where P is *num* and Q is *den*)

* _Type:_ `Program`

* _Output:_ Displays the following:
  * Domain
  * Factors of *num* and *den*
  * Holes
  * Intercepts (x and y)
  * Asymptotes (horizontal, vertical, slant)


### **crit_points(function)**

* Critical points of *function*

* Displays f'(x) and roots of f'(x)

* Displays 2 domains of f(x) and f'(x)


### **inflect_points(function)**

* Inflection points of *function*

* Displays f''(x) and roots of f''(x)

* Displays domain of f''(x)


### **parity(function)**

* _Description:_ Parity of function with name *function*

* _Type:_ `Function`

* _Output:_ Returns even/odd/neither


### **antiderivative(function, variable)**

* _Description:_ Antiderivative of *function* with respect to *variable*

* _Type:_ `Function`


### **syndiv(poly, div)**

* Synthetic division of *poly* by *div*

* Returns a list of the coefficients with the last element the remainder


### **bernoulli(m)**

* Returns Bernoulli number (`+`) *m* (for *m*>0)


### **bernoulli_n(m)**

* Returns Bernoulli number (`-`) *m* (for *m*>0)





