
## Docstring basic guidelines

For consistency, always use """triple double quotes""" around docstrings even though the string fits on one line. This makes it easy to later expand it.


## Functions and methods
In this section, “function” means a method, function, or generator.
Docstrings should have a summary line and optionally a description, an Args section and a Returns section.The entire docstring is indented the same as the quotes at its first line with exception of special elements(see 'Docstring special elements').

### Summary line

A one line string literal followed by a blank line using the following guidelines:

* If this is a one-liner docstring the closing quotes are on the same line as the opening quotes.

* In multi-line docstrings the summary line may be on the same line as the opening quotes (""") or on the next line. 

* When specifying default values in this section favor 'Default is x' over 'Default: x' due to colons being used in other situations inside sphinx formatting features.

### Description

Separated from the summary line with a blank line. This section includes: 

* A more elaborate description that may extend multiple lines. 

* May include special formatting elements such as lists, code blocks and literals (see 'Docstring special elements').


### Args
If your function includes attributes, they should be documented here in an `Args` section using the following guidelines:

* List each argument by name. 
* A description should follow the name, and be separated by a colon and a space. If the description is too long to fit on a single 80-character line, use a hanging indent of 4 spaces (be consistent with the rest of the file). 
* The description should include required type(s).
* Argument descriptions can include special formatting elements such as lists, code blocks and literals (see 'Docstring special elements').

### Returns

Describe the type and semantics of the return value. Its format depends on the content and number of the items listed. 

**Single return description without variable name:**
If description is a multi-liner all lines use same indenting as first line. https://www.ladybug.tools/ladybug-geometry/docs/_modules/ladybug_geometry/geometry3d/face.html#Face3D.sub_faces_by_ratio_rectangle
  
**Single return description with variable name**
Use _variable_name -- Description_ format. If description is a multi-liner all lines use same indenting as first line.
 
**Multiple returns  (tuple or list returns)**

Use the following format:
https://www.ladybug.tools/ladybug-geometry/docs/ladybug_geometry.geometry3d.face.html#ladybug_geometry.geometry3d.face.Face3D.extract_rectangle

Key formatting elements:
* Avoid the use of colons at the end of the first line.
* Add spaces between variable name and the dash symbol ('-') to align to a hanging indent of 4 spaces.
* Use double dash('--') after the variable name.
* Multi-line items have descriptions in a separate line and matching the variable name indent.

## Classes

Classes should have a docstring below the class definition describing the class. Docstring within classes include the following:

* A summary line and optionally a description section. The entire docstring is indented the same as the quotes at its first line.

* If your class has public attributes, they should be documented here in an `Args` section and follow the same formatting as a function's Args section.

* If your class has public properties, they should be documented here in an `Properties` section and follow the list format(see lists in 'Docstring special elements').


### Summary line

A one line string literal followed by a blank line using the following guidelines:

* If this is a one-liner docstring the closing quotes are on the same line as the opening quotes.

* In multi-line docstrings the summary line may be on the same line as the opening quotes (""") or on the next line. 

### Description

Separated from the summary line with a blank line. This section includes: 

* A more elaborate description that may extend multiple lines. 

* May include special formatting elements such as lists, code blocks and literals (see 'Docstring special elements').


### Args

The class `Args` section follows the same formatting as a function's Args section.

### Properties


## Docstring special elements

A number of elements can be included in classes and functions docstrings within any of their sections.

### Lists

### Code-block
Usage block

### In-line literal

Escaping special characters use \' for  quote

### Literal block

### links

### References









![image](https://user-images.githubusercontent.com/5567574/76170847-48885080-615c-11ea-8b51-0b1ed064b9b9.png)
