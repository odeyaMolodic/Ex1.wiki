**Monom**

**Parameters:**
_coefficient
_power

**constructor:**
Monom(double a, int b)
constructor for Monom, gets coefficient and power. 

Monom(Monom ot)
copy constructor.

Monom(String s)
init a monom from a String

**consists of the functions: **
Functions gets and sets.

derivative - returns the derivative monom of this.

f(x) - gets a double for the value that we want to use in the function. Than it compute it while referring to the power and coefficient.

add - adding 2 Monoms, only if the power is the same in both of them, By adding Coefficient. 

multipy - returns a this Monom, consist of the multiplication of two Monoms.

check isZero.
toString
equals
copy


**Monom_Comperator: **
Compares the size of the power of two monoms, if equal  returns 0 . A necessary way to know how to sort the Polynom.
