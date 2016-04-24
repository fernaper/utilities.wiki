#Utilities.h

A completely independent version of other libraries.
If you have any problems with `#import <vector>`, the library **UtilitiesV.h** always be a better option, but if you're working on a small project and do not want to mess it with `#imports` that almost never going to use, this library is your solution.
***
To know what gives you exactly this library, I will present all existing methods created to date along with a brief explanation.

If you think you should add some functionality to this library, do not hesitate to mention it through my email thecorplay@gmail.com
***
## Methods
***
###Operators

**string == char[ ]**
- Complexity:
*O = n*

`bool operator== (const std::string &text, const char list[]);`

**string != char[ ]**
- Complexity:
*O = n*

`bool operator!= (const std::string &text, const char list[]);`

**string << string**
Concatenate a string with other string.
- Complexity:
*O = n*

`std::string operator<< (std::string &text, const std::string &add);`

**string << string**
Concatenate a string with a single char.
- Complexity:
*O = n*

`std::string operator<< (std::string &text, char add);`

***
### STOC = String to char
Given a string and an array of chars, it modifies the array with all the string. 
It may fail with error if the array is smaller than the text.
- Complexity:
*O = n*

`void u_stoc (const std::string &text, char list []);`

***
### DIGITS
Given a number return the how many digits have this number
- Complexity:
*O = n*

`int u_digits (int number);`

***
### SQRT = Square Root
Given a number return its square root.
- Complexity:
*O = n*

`double u_sqrt (int number);`

***
### PRIME
Returns if a given integer number its prime or not.
- Complexity:
*O = n*

`bool u_prime (int p);`

***
### EXPONENTS
Given two integers (the base and the exponent) returns a to the power of b.
- Complexity:
*O = n*

`long int u_exponents(int a, int b);`

***
### ISDIGIT
Given a string, return if is a digit or not.
- Complexity:
*O = n*

`bool u_isDigit (std::string text);`
