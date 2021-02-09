<h2>Internal Functions</h2>

<details><summary>Expressions</summary>
<p>

### **struct(ex)**

* Disassembles component expressions of *ex* (addition/subtraction)

* _Type:_ `Function`

* Returns list of expressions

### **struct2(ex)**

* Disassembles component expressions of *ex* (multiplication/division)

* _Type:_ `Function`

* Returns list of expressions

### **struct_alt(ex)**

* Disassembles component expressions of *ex* (alternative)

* _Type:_ `Function`

* Returns list of expressions

### **unpack(list)**

* Reassembles a list of expressions returned by one of the aforementioned **struct** functions

* _Type:_ `Function`

* Returns reassembled original expression

</p>
</details>



<details><summary>Other</summary>
<p>

### **ls_filter_imag(list)**

* Removes all imaginary/complex values of *list*

* _Type:_ `Function`

* Returns filtered list


### **safe_bool(value)**

* Returns `false` if *value* is not a boolean

* _Type:_ `Function`

* Otherwise it returns *value*

</p>
</details>