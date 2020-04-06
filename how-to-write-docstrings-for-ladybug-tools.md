Here's a list of guidelines to follow:

### Docstring basic guideline

For consistency, always use """triple double quotes""" around docstrings even though the string fits on one line. This makes it easy to later expand it.



### Functions and methods docstring guidelines

Docstrings should have a summary line and optionally a description, a paramters section and a returns section.The entire docstring is indented the same as the quotes at its first line.
When specifying default values use 'Default is x' instead of 'Default: x' since colons are used in other situations within sphinx formatting features.

* Summary line

A one line string literal followed by a blank line. 
If this is a one-liner docstring the closing quotes are on the same line as the opening quotes.
In multi-line docstrings the summary line may be on the same line as the opening quotes (""") or on the next line. 


* Description

A more elaborate description that may extend multiple lines. 
Descriptions can include special formatting elements such as lists, code blocks and literals.


* Parameters section (Args)

List each parameter by name. A description should follow the name, and be separated by a colon and a space. If the description is too long to fit on a single 80-character line, use a hanging indent of 2 or 4 spaces (be consistent with the rest of the file). The description should include required type(s)

* Returns

Describe the type and semantics of the return value.
To avoid the formatting of the return section depends on 


### Class docstrings guidelines

Docstrings should have a summary line and a properties section, optionally can include a description section.The entire docstring is indented the same as the quotes at its first line.

* Summary line:

A one line string literal followed by a blank line. 
If this is a one-liner docstring the closing quotes are on the same line as the opening quotes.
In multi-line docstrings the summary line may be on the same line as the opening quotes (""") or on the next line. 

* Description section

A more elaborate description that may extend multiple lines. 

* Properties section


### Docstring special format elements

A number of elements can be included in classes and functions docstrings within any of their sections.

* Lists

* Usage block / Code-block

* In-line literal

Escaping special characters use \' for  quote

* Literal block

* links

* References









![image](https://user-images.githubusercontent.com/5567574/76170847-48885080-615c-11ea-8b51-0b1ed064b9b9.png)
