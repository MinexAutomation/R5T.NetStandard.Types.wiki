### TypedString
Allows strongly-typing a string value. Data is often "stringly"-typed. For example, file-name and file-path are both strings, and if a function requiring a file-name was given a file-path it might error. If both functions take in a string, it adds to the programmer's cognitive load to remember the string's "type". Even when input arguments are helpfully named "fileName" and "filePath", it still requires to the programmer's attention.

Using a `TypedString` allows leveraging the type-system to perform static checking, and allows better communication of what inputs a function expects.

Note that no validation of the string value provided to a specific type is required, although nothing stops a specific derived-type from performing validation.

### Conversion from String Extension Methods
Instead of using the "new Constructor()"-syntax, it's recommended to provide "AsXXX()" string extension methods that call the constructor. This leads to less, and clearer code. The methods are called "As" instead of "To" to indicate that a no validation of the string value is being performed. This borrows from the concept of "casting" the string value; in a cast, the type of the value is changed and no validation is performed.

Since String is such a fundamental type, these extension methods should live an a "XXX.Extensions" namespace so that can be included in the string instance intellisense view only when desired.