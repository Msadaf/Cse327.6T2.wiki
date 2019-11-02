 There are two types of documentation tool mentioned. A brief description is given with the tool names.

# 1. JavaDoc

JavaDoc is a documentation generator created by Sun Microsystems for the Java language (now owned by Oracle Corporation) for generating API documentation in HTML format from Java source code. The HTML format is used for adding the convenience of being able to hyperlink related documents together.
The "doc comments" format[3] used by Javadoc is the de facto industry standard for documenting Java classes.Javadoc also provides an API for creating doclets and taglets, which allows users to analyze the structure of a Java application.

### Structure of a Javadoc comment

A Javadoc comment is set off from code by standard multi-line comment tags /* and */. The opening tag (called begin-comment delimiter), has an extra asterisk, as in /**.
1. The first paragraph is a description of the method documented.
2. Following the description are a varying number of descriptive tags, signifying:
  * The parameters of the method (@param)
  * What the method returns (@return)
  * Any exceptions the method may throw (@throws)
  * Other less-common tags such as @see (a "see also" tag)
### Some Javadoc tags
Some of the available Javadoc tags are listed in the table below:

* **@author**-Describes an author. Used in Class, Interface, Enum
*** {@docRoot}**-Represents the relative path to the generated document's root directory from any generated page.Used in Class, Interface, Enum, Field, Method
*  **@version version**-Provides software version entry. Max one per Class or Interface.Used inClass, Interface, Enum
* **@since since-text**-Describes when this functionality has first existed.Used in Class, Interface, Enum, Field, Method
* **@see reference**-Provides a link to other element of documentation.Used in Class, Interface, Enum, Field, Method
*** @param name description**-Describes a method parameter.Used in Method
*** @return description**-Describes the return value.Used in Method
* **@exception classname description**-Describes an exception that may be thrown from this method.Used in Method
*** @throws classname description**-Describes an exception that may be thrown from this method.Used in Method


# 2. Doxygen

Doxygen is the de facto standard tool for generating documentation from annotated C++ sources, but it also supports other popular programming languages such as C, Objective-C, C#, PHP, Java, Python, IDL (Corba, Microsoft, and UNO/OpenOffice flavors), Fortran, VHDL, Tcl, and to some extent D.
Doxygen can help us in three ways:

1. It can generate an on-line documentation browser (in HTML) and/or an off-line reference manual from a set of documented source files. The documentation is extracted directly from the sources, which makes it much easier to keep the documentation consistent with the source code.
2. We can configure doxygen to extract the code structure from undocumented source files. This is very useful to quickly find your way in large source distributions. 
3. We can also use doxygen for creating normal documentation.

### Structure of comments

* We can use the Javadoc style, which consist of a C-style comment block starting with two *'s, like this:

`/**`
  `* ... text ...`
   `*/`

* We can use the Qt style and add an exclamation mark (!) after the opening of a C-style comment block, as shown in this example:

` /*!`
  `* ... text ...`
   `*/`

* In both cases the intermediate *'s are optional, so

` /*!`
  `... text ...`
  `*/`
* A third alternative is to use a block of at least two C++ comment lines, where each line starts with an additional slash or an exclamation mark. Here are examples of the two cases:

` ///`
 `/// ... text ...`
 `///`

 or

 `//!`
 `//!... text ...`
 `//! `
* Some people like to make their comment blocks more visible in the documentation. For this purpose you can use the following:

 ` /********************************************//**`
  `*  ... text`
  `***********************************************/`

 (note: the 2 slashes to end the normal comment block and start a special comment block).
 or

` /////////////////////////////////////////////////`
 `/// ... text ...`
 `/////////////////////////////////////////////////`
* If we want to document the members of a file, struct, union, class, or enum, it is sometimes desired to place the documentation block after the member instead of before. For this purpose you have to put an additional < marker in the comment block. Note that this also works for the parameters of a function.
 Here are some examples:

` int var; /*!< Detailed description after the member */`

* This block can be used to put a Qt style detailed documentation block after a member. Other ways to do the same are:

`int var; /**< Detailed description after the member */`

 or

`int var; //!< Detailed description after the member`
          `//!<`
or

`int var; ///< Detailed description after the member`
         `///< `


I also looked up other tools like Read The Docs, Apiary, Document! X etc. But I preferred these two best. 

**References**:

https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html

http://www.doxygen.nl/index.html

https://en.wikipedia.org/wiki/Javadoc

