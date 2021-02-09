<h2>Public Functions</h2>

<details><summary>Domain</summary>
<p>

### **def(expr)**

* _Description:_ Domain of *expr* (improved version of `domain` function)

* _Type:_ `Function`

* _Output:_ Returns list with 2 forms of the domain


### **def_info(expr, print)**

* _Description:_ Domain analysis of *expr* and derivative of *expr*. Displays info if *print* is `true`

* _Type:_ `Program`

* _Output:_ Stores whether the domains are equal in global variable <ins>def_match</ins>



### **def2(expr, var)**

* _Description:_ Domain of *expr* with variable *var* (`def2` determines undefined points in the domain) 

* _Type:_ `Function`

* _Output:_ Returns list of values where *expr* is undefined


### **range(function)**

* _Description:_ Range of *function*

* _Type:_ `Function`

</p>
</details>

<details><summary>Function info</summary>
<p>

### **fn_info(function)**

* _Description:_ Analysis of *function*

* _Type:_ `Program`

* _Output:_ Displays the following:
  * Domain
  * Min and max (global)
  * Intercepts (x and y)
  * Parity
  * Asymptotes (horizontal and vertical)


### **fn_info2(function, interval)**

* _Description:_ Analysis of *function* on closed interval *interval* (closed interval method)

* _Type:_ `Program`

* _Output:_ Displays the following:
  * Min and max (local/absolute)
  * Critical points
  * Intervals of increase/decrease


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

* _Description:_ Critical points of function with name *function*

* _Type:_ `Function`

* _Output:_ Returns list of critical points


### **crit_points2(function)**

* _Description:_ Critical points of function (with more details)

* _Type:_ `Program`


### **intervals(function, var, domain)**

* _Description:_ Intervals of increase/decrease for *function* (with critical points)

* _Type:_ `Program`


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


### **deriv(expr)**

* _Description:_ Derivative of *expr* according to the limit definition of a derivative

* _Type:_ `Program`

</p>
</details>


<details><summary>Special numbers</summary>
<p>

### **bernoulli(m)**

* _Type:_ `Function`

* Returns Bernoulli number (`+`) *m* (for *m*>0)


### **bernoulli_n(m)**

* _Type:_ `Function`

* Returns Bernoulli number (`-`) *m* (for *m*>0)

</p>
</details>


<details><summary>Other</summary>
<p>

### **syndiv(poly, div)**

* Synthetic division of *poly* by *div*
* _Type:_ `Function`

* Returns a list of the coefficients with the last element the remainder

</p>
</details>

