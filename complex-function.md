**ComplexFunction**

**variable:**
left function
right function
Operation

**Constructors:**
ComplexFunction() empty constructor
	
ComplexFunction (function func) right is null.
	
ComplexFunction (Operation op, function func1, function func2)
	
ComplexFunction (String strOp, function func1, function func2)

**Operation:**
plus - Add to this complex_function the f1 complex_function

mul - Multiply this complex_function with the f1 complex_function

div - Divides this complex_function with the f1 complex_function

max, min - Computes the maximum\ minimum over this complex_function and the f1 complex_function

comp - This method wrap the f1 complex_function with this function: this.f(f1(x))

**gets:	**
left - returns the left side of the complex function - this side should always exists (should NOT be null).
right - returns the right side of the complex function - this side might not exists (aka equals null).
getOp - returns the complex_function oparation

**consists of the functions:**
f(x), toString, initFromString, copy, equals.
most functions are in a recursive manner.