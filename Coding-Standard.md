
# Snake Casing In JAVA

Snake case is the practice of writing compound words or phrases in which the elements are separated with one underscore character (_) and no spaces, with each element's initial letter usually lowercase within the compound and the first letter either upper- or lowercase. For example, "foo_bar" and "Hello_world".

___In Java, snake case uses for static final constants and enum values.___

Given a sentence, task is to remove spaces from the sentence and rewrite in Snake case. It is a style of writing where we replace spaces with underscore and all words begin with small letters.

Example:
    
        Input : Lower case with underscores 
        
        Output : lower_case_with_underscores
## Conventions for java
* **_PACKAGES_:** Names should be in lowercase. 
**Ex :** anyname
* **_CLASS_ :** Usually class name should be noun starting with uppercase letter. If it contains multiple word than every inner word should start with lowercase and underscore between them. **Ex :** String, String_buffer, Dog.
* **_INTERFACE_ :** Usually interface name should be adjective starting with uppercase letter. **Ex:** Runnable, Serializable, Comparable 
* **_METHOD_ :** Usually method name should either be verb or verb noun combination starting with lower letter. If it contains multiple word than every inner word should start with lowercase and underscores.**Ex:** print(), sleep(), set_salary().
* **_VARIABLE_ :** Usually variable name should be noun starting with lowercase letter. If it contains multiple word than every inner word should start with lowercase and underscores. Should not start with underscore (‘_’) or dollar sign ‘$’ characters. **Ex:** name, age, mobile_number.
* **_CONSTANTS_ :** Usually constant name should be noun. It should contain only uppercase If it contains multiple word than words are separated with ( _ ) underscore symbol. Usually we declare constants with public static and final modifiers. **Ex :** MAX_WIDTH.
* **_BLANK LINES :_**
1. Between sections of a source file.
1. Between class and interfaces definition.
1. Between methods.
1. Between the local variables in a method and its first statement.
1. Before a block and single-line comment.
1. Between logical sections inside a method to improve readability.
1. Don't put more than one statement on a line.

* **_BLANK SPACES :_**
1. Appear after commas in argument lists.
1. All binary operators  except . should be separated by operands byspace. but spaces never use in unary operators such as unary minus, increment (“++”), decrement (“--”).
1. The expressions in a for statement should be separated by blank spaces.
1. Casts should be followed by a blank.
1. A keyword followed by a parenthesis should be separated by a space.
1. Do not put spaces before a semicolon.
1. Do not put spaces between an object name, the . separator, and amethod name.
1. Do not put spaces between a method name and its left parenthesis.

* **_COMMENTS :_**
1. **Multi-line comments :** This type of comments must begin with /* and end with*/ . 
**Ex:** /* This is a java program.Call this file “example.Java” */
1. **Single-line comments :** It begins with // and ends at the end of the line.
 **Ex:**  int num ;  // this declares a variable called num.


**References:**
1. https://en.wikipedia.org/wiki/Snake_case
2. https://www.geeksforgeeks.org/snake-case-given-sentence/
3. https://stackoverflow.com/questions/7259687/java-naming-convention-for-static-final-variables




 
