#UtilitiesV.h

**By:** *Fernando Pérez*

**E-Mail:** *fernaperg@gmail.com*

**Current version:** *v0.1.6 - RC (Release Candidate)*
***
If you have any problems with `#import <vector>` you could use the library [**Utilities.h**](https://github.com/TheCorPlay/utilities/releases) instead of this, but if you're working in a bigger proyect this library could be a better option.
***
To know what gives you exactly this library, I will present all existing methods created to date along with a brief explanation.

If you think you should add some functionality to this library, do not hesitate to mention it through my email.

Also if you want to see the code, [**Click here**](https://github.com/TheCorPlay/utilities/blob/master/UtilitiesV.h)

## Methods

###1. Operators

**string == char[ ]**
- Complexity: *O = n*

`bool operator== (const std::string &text, const char list[]);`

**string != char[ ]**
- Complexity: *O = n*

`bool operator!= (const std::string &text, const char list[]);`

**string << string**
Concatenate a string with other string.
- Complexity: *O = n*

`std::string operator<< (std::string &text, const std::string &add);`

**string << string**
Concatenate a string with a single char.
- Complexity: *O = n*

`std::string operator<< (std::string &text, char add);`

***
###2. STOC = String to char
Given a string and an array of chars, it modifies the array with all the string. 
It may fail with error if the array is smaller than the text.
- Complexity: *O = n*

`std::vector<char> u_stoc (const std::string &text)`

***
###3. DIGITS
Given a number return the how many digits have this number
- Complexity: *O = n*

`int u_digits (int number);`

***
###4. SQRT = Square Root
Given a number return its square root.
- Complexity: *O = n*

`double u_sqrt (int number);`

***
###5. PRIME
Returns if a given integer number its prime or not.
- Complexity: *O = n*

`bool u_prime (int p);`

***
###6. EXPONENTS
Given two integers (the base and the exponent) returns a to the power of b.
- Complexity: *O = n*

`long int u_exponents(int a, int b);`

***
###7. ISDIGIT
Given a string, return if is a digit or not.
- Complexity: *O = n*

`bool u_isDigit (std::string text);`

***
###8. CSTOI = Controlled String to Int
Given a string returns an integer ignoring any other character.
- Complexity: *O = n*

`int u_cstoi (const std::string &text);`

***
###9. STOI = String to int
Given a string returns an integer.

*Warning: Do not control whether or not a number. If it is not a number transforms it into its ASCII code*
- Complexity: *O = n*

`int u_stoi (const std::string &text);`

***
###10. STUI = Controlled string to unsigned int
Given a string returns an unsigned integer ignoring any other character.
- Complexity: *O = n*

`unsigned int u_stui (const std::string &text);`

***
###11. STOD = Controlled string to double
Given a string and a char (that char means with what symbol start the decimal part).
Returns the equivalents double.
- Complexity: *O = n*

`double u_stod (const std::string &text, const char decimal);`

***
###12. ITOSTR = Integer to string
Given an integer, return the equivalent string.
- Complexity: *O = n*

`std::string u_itostr (int number);`

***
###13. ERASEAll

**(string,char)**

Given a string and a separator, erase from the string all the aparitions of the separator.
- Complexity: *O = n*

`std::string u_eraseAll (const std::string &text, const char separator);`

**(string,string)**

Given a text and a separator, erase from the string all the aparitions of each character of the separator.
- Complexity: *O = n^2*

*Because it is searching for all the characters in the separator (if you only pass a char it is O = n)*

`std::string u_eraseAll (const std::string &text, const std::string &separator);`
 
***
###14. SUBSTOC = Substring to character
Given a string and a character, return a substring from the first position (*included*) to the character (*excluded*).
- Complexity: *O = n*

`std::string u_substoc (const std::string &text, const char character);`

***
###15. INSERT SEPARATOR
Given a text with which we work, a separator and a text to be inserted.
When it detects a character in the text where we work, found in the separator adds after that character, the separator text.
- Complexity: *O = n^3; n^3 = text.length() * separator.length() * insert.length()*

*Most of the time , insert.length ( ) == 1 and separator.length() is a sort string. So its near to O(n).*

`std::string u_insertSeparator (const std::string &text, const std::string &insert, const std::string separator);`

***
###16. COUNT
**COUNTC = Count Characters**
Given a text and a character, returns the number of times that the character appears. 
- Complexity: *O = n*

`unsigned int u_countChar (const std::string &text, const char separator);`

**WORDS = Number of Words**
Given a text and a separator, returns the number of words separeted by the separator.
If comes an string with only the separator it will return 2 (becouse exist two empty sides)
- Complexity: *O = n*

`unsigned int u_words (const std::string &text, const char separator);`

***
###17. SPLIT

Given an empty array of strings, a text, the maximum number of words, and the separator, it will give out an array with one word in each position.
Also it will return the number of words that he use.

*Warning: If you use this method a lot or need to be really efficient and comfortable, dont use this 3 first methdos*

- Complexity: *O = n log(n)*

`unsigned int u_split (std::string array[], std::string text, const unsigned int words, const char separator);`

`unsigned int u_split (std::string array[], std::string text, const char separator);`

`unsigned int u_split (std::string array[], std::string text);`

*This is the most comfortable and efficient method to split (it use vector)*

- Complexity: *O = n^2*

*Because it is searching for all the characters in the separator (if you only pass a char it is O = n)*

`std::vector<std::string> u_split(std::string input, std::string separators);`

***
###18. DSPLIT

Given an array of strings, the number of words of the array and a separator.
It will return a string with all the array concatenated and separated by the separator.

*Warning: If you use this method a lot or need to be really efficient and comfortable, perhaps you should use the library UtilitiesV.h*

- Complexity: *O = n^2*

*Because it is searching for all the characters in the separator (if you only pass a char it is O = n)*

`std::string u_dsplit (const std::vector<std::string> &r, const std::string &separator);`

- Complexity: *O = n*

`std::string u_dsplit (std::string array[], unsigned int count, const char separator);`

***
###19. SEARCH
Given an array of any type, something that you are searching on the array (Binary Search), the space who we search and an empty postion.
The variable pos returns the position where it is or should be if not found.
The method returns if you found it or not.

- Complexity: *O = log(n)*

`template <class TYPE>`

`bool u_search(TYPE list[], TYPE search, int count, int &pos);`