**Polynom**
Realize by: ArrayList<Monom>

**Constructors:**

public Polynom() Empty Constructor.

public Polynom(String s)
Consructor, gets a string of a polynom. Acknowledge only string in the form of "ax^b+cx^d…"

public Polynom(String s)
init a Polynom from a String

**consists of the functions:**
add(Polynom_able p1)
adds two polynoms , if the power is the same as one of the Monoms in the other Polynom, combines them. 
  
add(Monom m1)
adding Monom to the Polynom, if the power is the same as one of the Monoms in the Polynom, combines them. 

substract two polynoms, 
Uses function MINUS1 to change each monoms in the polynom we get to negative. And uses add function to add both polynom to one. 

multiply with Monom, and multiply two Polynoms. 

copy - create a deep copy of this Polynom 

root(double x0, double x1, double eps)
return an approximated value (root) for this function

derivative - 
compute a new polynom which is the derivative of this polynom 
public double area(double x0,double x1, double eps)
Compute Riemann's Integral over this Polynom starting from x0, till x1 using eps size steps 

Iterator (of Monoms) over this Polynom.

f(x), equals, isZero, toString

sort - Uses the values of monom comparator to sort the monoms by the power