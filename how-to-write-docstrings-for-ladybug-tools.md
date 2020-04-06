
## Docstring basic guidelines

For consistency, always use """triple double quotes""" around docstrings even though the string fits on one line. This makes it easy to later expand it.


## Functions and methods
In this section, “function” means a method, function, or generator.
Docstrings should have a summary line and optionally a description, an Args section and a Returns section.The entire docstring is indented the same as the quotes at its first line with exception of special elemnts(see 'Docstring special elements').

### Summary line

A one line string literal followed by a blank line. 
If this is a one-liner docstring the closing quotes are on the same line as the opening quotes.
In multi-line docstrings the summary line may be on the same line as the opening quotes (""") or on the next line. 
When specifying default values in this section favor 'Default is x' over 'Default: x' due to colons being used in other situations inside sphinx formatting features.

### Description

Separated from the summary line with a blank line. This section includes a more elaborate description that may extend multiple lines. 

Descriptions can include special formatting elements such as lists, code blocks and literals (see 'Docstring special elements').


### Args

List each parameter by name. A description should follow the name, and be separated by a colon and a space. If the description is too long to fit on a single 80-character line, use a hanging indent of 2 or 4 spaces (be consistent with the rest of the file). The description should include required type(s).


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
* Notice the omission of colons at the end of the first line.
* Indenting of the variable name after the dash symbol ('-').
* Use double dash('--') after the variable name.
* Multi-line items have descriptions in a separate line and matching the variable name indent.

## Classes

Classes should have a docstring below the class definition describing the class. If your class has public attributes, they should be documented here in an `Attributes` section and follow the same formatting as a function’s Args section.
Docstrings within classes should have a summary line and a properties section, optionally can include a description section. The entire docstring is indented the same as the quotes at its first line.

### Summary line

A one line string literal followed by a blank line. 
If this is a one-liner docstring the closing quotes are on the same line as the opening quotes.
In multi-line docstrings the summary line may be on the same line as the opening quotes (""") or on the next line. 

### Description

A more elaborate description that may extend multiple lines. 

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
