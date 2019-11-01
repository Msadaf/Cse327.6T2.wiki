**Coding Standards of JAVA:**
Identifier Naming and Capitalization:
* Descriptive names for all variables, function names, constants, and other identifiers.
* Class names start with an upper case letter.
* Method names start with a lower case letter.
* Multi-word identifiers are internally capitalized.
* not useable hyphens or underscores to separate multi-word identifiers (except for constants, which have all upper case letters).

**NAMING CONVENTIONS:**
Java uses CamelCase as a practice for writing names of methods, variables, classes, packages and constants.

**1. Classes and Interfaces:**
* Class names should be nouns, in mixed case with the first letter of each internal word capitalized. Interfaces name
* should also be capitalized just like class names.
* Use whole words and must avoid acronyms and abbreviations.

Examples:
interface Bicycle
class MountainBike implements Bicyle

interface Sport
class Football implements Sport

**2.Methods:**
* Methods begin with a lower case letter. 
* Methods should be verbs, in mixed case with the first letter lowercase and with the first letter of each internal word capitalized.
* Multi-word identifiers are internally capitalized in methods (CamelCase).


Examples:
void changeGear(int newValue);
void applyBrakes(int decrement);

**3.Variables:**
Variable names should be short yet meaningful.
Should not start with underscore(‘_’) or dollar sign ‘$’ characters.
Should be mnemonic i.e, designed to indicate to the casual observer the intent of its use.
One-character variable names should be avoided except for temporary variables.
Common names for temporary variables are i, j, k, m, and n for integers; c, d, and e for characters.

**4.Class Constant variables:**
Should be all uppercase with words separated by underscores (“_”).
There are various constants used in predefined classes like Float, Long, String etc.

**Blank Spaces :**
Before or after parenthesis,A keyword followed by parenthesis should be separated by a space.
 while_true_{
}   

**Cases In Java:**
Pascal case usally used for Class names or Constructors. For example , a class for finding students when you know their name can be named in pascal casing as **FindStudentByName**. 
Purpose of using camelcasing and PascalCasing are same but the difference lies in the way multiple words are written. In camel casing the first word always start with a small letter and subsequent words start with capital letter. For example, suppose we are making an object of the above mentioned class we can make an object **findStudentByName**.

Some other casing like snake case are also used in java. Snake case is the practice of writing compound words or phrases in which the elements are separated with one underscore character (_) and no spaces, with each element's initial letter usually lowercase within the compound and the first letter either upper- or lowercase. For example, "foo_bar" and "Hello_world".
In Java, snake case uses for static final constants and enum values.


**References:**
https://www.geeksforgeeks.org/java-naming-conventions/
https://en.wikipedia.org/wiki/Snake_case
https://www2.hawaii.edu/~walbritt/ics211/materials/standard.htm


 
