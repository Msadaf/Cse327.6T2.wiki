
## Naming Conventions 

**Casings :**

* Camel Case : First word written in lowercase, rest all in capitals.  
 Ex : maximumNUMBER
* Pascal Case : Same as camel case but first letter should be in capital.
 Ex : MaximumNumber

* Invalid identifiers : 2count, high-temp, Not/ok

**Conventions for java :**

* PACKAGES : Names should be in lowercase. Ex : anyname
* CLASS : Usually class name should be noun starting with uppercase letter. If i contains multiple word than every inner word should start with uppercase. Ex : String, StringBuffer, Dog 
* INTERFACE : Usually interface name should be adjective starting with uppercase letter. If it contains multiple word than every inner word should start with uppercase. Ex: Runnable, Serializable, Comparable 
* METHOD : Usually method name should either be verb or verb noun combination starting with lower letter. If it contains multiple word than every inner word should start with uppercase.
 Ex: print(), sleep(), setSalary().
* VARIABLE : Usually variable name should be noun starting with lowercase letter. If it contains multiple word than every inner word should start with uppercase. Ex: name, age. MobileNumber
* CONSTANTS : Usually constant name should be noun. It should contain only uppercase If it contains multiple word than words are separated with ( _ ) underscore symbol. Usually we declare constants with public static and final modifiers. 
Ex : MAX_WIDTH

## Member Order :
 1. public static properties
1.  public properties
1.  protected properties
1.  private properties

1.  public constructors
1.  protected constructors
1.  private constructors

1.  methods
1.  non-static methods

## Layout Conventions 
* Avoid line lengths longer than 80 character.
* Indent a fixed number of spaces. We recommend 4.
* Use parenthesis  to contain list of parameters in method. •	Use parenthesis () after keywords if, else, do, while, for and foreach.
* Use braces {}  to define a block of code, for classes, methods and local scopes.
* Use brackets [] to declare array types and use when dereferencing array values.
* Use semicolon ; to terminate statemente.
* Use comma , separate consecutive identifiers in a variable declarations .
* Use comma , to chain statements together inside a for statement.
* Use colons :: to create a method or constructor references.
* Use period . to separate package names from subpackages and classes and also use to separate  a variable or method from a reference variable.

* **Blank lines :**
1. Between sections of a source file.
1. Between class and interfaces definition.
1. Between methods.
1. Between the local variables in a method and its first statement.
1. Before a block and single-line comment. 
1. Between logical sections inside a method to improve readability.
1. Don't put more than one statement on a line.


* **Blank Spaces :**
1. Appear after commas in argument lists.****
1. All binary operators  except . should be separated by operands by space. but spaces never use in unary operators such as unary minus, increment(“++”), decrement(“--”).****
1. The expressions in a for statement should be separated by blank spaces.****
1. Casts should be followed by a blank.****
1. A keyword followed by a parenthesis should be separated by a space.****
1. Do not put spaces before a semicolon. ****
1. Do not put spaces between an object name, the . separator, and a method name.****
1. Do not put spaces between a method name and its left parenthesis.****


`#`#Comments
* 1.Multi-line comments : This type of comments must begin with /* and end with*/ .
 Example :

/* This is a java program.
Call this file “example.Java” */

* 2.Single-line comments : It begins with // and ends at the end of the line.
Example :  int num ;  // this declares a variable called num.



****References**** 
	https://android.jlelse.eu/java-coding-standards-ee1687a82ec2
	https://www.oracle.com/technetwork/java/codeconventions-150003.pdf
	https://stackoverflow.com/questions/15085549/how-to-check-for-java-class-member-order
	https://en.wikipedia.org/wiki/Naming_convention_(programming)fbclid=IwAR1yJCZzBRvQ5cJrCT_RppcLLSBD4zyhZB6IP0L3fiv7Ge5EWkODtYhA8FA#Java	
http://iiti.ac.in/people/~tanimad/JavaTheCompleteReference.pdf
	https://introcs.cs.princeton.edu/java/11style/



