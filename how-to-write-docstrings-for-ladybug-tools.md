
## 1 Overview

A docstring is a string literal that occurs as the first statement in a module, function, class, or method definition. Such a docstring becomes the __doc__ special attribute of that object and may be extracted by software tools such as Sphinx.  These software tools will be aware of these conventions, so following them will get you the best results. 

Basic guidelines:
* For consistency, always use """triple double quotes""" around docstrings even though the string fits on one line. This makes it easy to later expand it.
* The entire docstring is indented the same as the quotes at its first line with exception of sections.
* Each section begins with a heading line, which ends with a colon. All sections other than the heading should maintain a hanging indent of four spaces. 


Many of the sections guidelines are extracted from the reStructuredText (reST) markup language and more information can be found  [here](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html).



## 2 Modules

Files should start with a docstring describing the contents and usage of the module.

Example:



## 3 Functions and methods

In this section, “function” means a method, function, or generator.

A docstring should give enough information to write a call to the function without reading the function’s code. 

Certain aspects of a function should be documented in special sections, listed below. These sections can be omitted in cases where the function’s name and signature are informative enough that it can be aptly described using a one-line docstring. The sections used in a function docstring include a summary line, a description, an args section, and a returns section.
 

### 3.1 Summary line

A one line string literal followed by a blank line using the following guidelines:
* If this is a one-line docstring the closing quotes are on the same line as the opening quotes.
* In multi-line docstrings the summary line may be on the same line as the opening quotes (""") or on the next line. 
* When specifying default values in this section use 'Default is x' instead of 'Default: x'. Colons are used in other formatting elements inside sphinx autodoc builder and may affect the generated format of the line.

Example:



### 3.2 Description

Separated from the summary line with a blank line, this section includes: 
* A more elaborate description that may extend multiple lines. 
* May include special formatting elements such as lists, code blocks and literals (see 'Docstring special elements').

Example:




### 3.3 Args

If your function includes attributes, they should be documented here in an `Args` section using the following guidelines:

* List each argument by name. 
* A description should follow the name, and be separated by a colon and a space. If the description is too long to fit on a single 80-character line, use a hanging indent of four spaces (be consistent with the rest of the file). 
* The description should include required type(s).
* Argument descriptions may include special formatting elements such as lists, code blocks and literals (see 'Docstring special elements').

Example:



### 3.4 Returns

Describe the type and semantics of the return value. If the return value is a tuple, list or dictionary, describe each of its items. The format of this section depends on the return type. 

* **Single return with description and without variable name:**

   If description is a multi-liner, lines use same indenting as first line. https://www.ladybug.tools/ladybug-geometry/docs/_modules/ladybug_geometry/geometry3d/face.html#Face3D.sub_faces_by_ratio_rectangle
 
   Example:



* **Single return with description and with variable name:**

   Use _variable_name -- Description_ format. If description is a multi-liner, lines have same indenting as first line.

   Example:



* **Multiple returns  (tuples / lists / dictionaries):**

   Each of the return items should be listed with their names and follow the formatting guidelines below:
   * In the first line specify the type of data structure and number of elements that it contains. Omit the use a colon at the end of the line to avoid conflicts with Sphinx autodoc generator.
   * Each return item should have a name.
   * Each item starts with dash symbol ('-') followed by three spaces and item name. 
   * In single-line descriptions use _return_name -- Description_ format.
   * Multi-line descriptions should be placed in a separate line with a hanging indent of four spaces.

   Example:
   https://www.ladybug.tools/ladybug-geometry/docs/ladybug_geometry.geometry3d.face.html#ladybug_geometry.geometry3d.face.Face3D.extract_rectangle



## 4 Classes

Classes should have a docstring below the class definition describing the class. 

Certain aspects of a class should be documented in special sections as follows: 
* If your class has public attributes, they should be documented here in an `Args` section and excluded from the `__init__` method. 
* If your class has public properties, they should be documented here in an `Properties` section.


### 4.1 Summary line

A one line string literal followed by a blank line using the following guidelines:
* If this is a one-line docstring the closing quotes are on the same line as the opening quotes.
* In multi-line docstrings the summary line may be on the same line as the opening quotes (""") or on the next line. 

Example:



### 4.2 Description

Separated from the summary line with a blank line, this section includes: 
* A more elaborate description that may extend multiple lines. 
* May include special formatting elements such as lists, code blocks and literals (see 'Docstring special elements').

Example:



### 4.3 Args

The class `Args` section follows the same formatting as a function's Args section.


### 4.4 Properties

List the class public properties below the `Properties` section header as follows:
* Use a hanging indent of four spaces and place an asterisk at the start of each property item.
* Only the property name should be listed, no description or property type should be included. 
* If the class in inherited from another class, include also the parent's class public properties.

Example:




## 5 Other formatting markups

Additional formatting may be used within docstrings in modules, classes and/or functions. Some of these are described below:

### 5.1 List
To create a bulleted list:
* Place an asterisk at the start of a paragraph and indent properly. For an enumerated list start a line off with a number or letter followed by a right bracket ")".
* A nested list (such as inside the `Args` section) should be surrounded by blank lines. Items should be indented four spaces from the parent list item.

Example:


Nested list example:
file:///C:/Users/sgara/Documents/GitHub/honeybee-energy/docs/_build/docs/honeybee_energy.simulation.output.html

Please see [Lists in reStructuredText](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html#lists-and-quote-like-blocks) for detailed descriptions of lists in docstrings.

### 5.2 Code-block
For documents that have to show snippets of code, the `.. code-block:: python` directive is used followed by an indented snippet of code and separated from the surrounding paragraphs by blank lines. 

Two widely used python snippets are:

* **Usage block:**

  Used generally in class docstrings to illustrate the class implementation through code examples and interactive sessions.

  Usage block example:

      @classmethod
      def from_date_time_string(cls, datetime_string, leap_year=False):
          """Create Ladybug DateTime from a DateTime string.

          Args:
              datetime_string: A text string representing a DateTime
                  (ie. "21 Jun 12:00")
              leap_year: Boolean to note whether the Date Time is a part of a
                  leap year. Default: False.

          Usage:

          .. code-block:: python

              dt = DateTime.from_date_time_string("31 Dec 12:00")
          """

  Html page:

  ![image](https://user-images.githubusercontent.com/19495783/79593647-c881ce80-80a9-11ea-98c8-ca198cd6b638.png)
* **Dictionary description:**

  When specifying a dictionary as a function argument it is good practice to show an example of the dictionary data structure in a code-block with the format below.

  Note:
  Avoid ending the previous line with colon to avoid conflicts with Sphinx autodoc generator.

        @classmethod
        def from_dict(cls, data):
            """Create a ElectricEquipment object from a dictionary.

            Note that the dictionary must be a non-abridged version for this classmethod
            to work.

            Args:
                data: A ElectricEquipment dictionary following the format below. (<- a colon here will affect the html output)

            .. code-block:: python

                {
                "type": 'ElectricEquipment',
                "name": 'Open Office Equipment',
                "watts_per_area": 5, # equipment watts per square meter of floor area
                "schedule": {}, # ScheduleRuleset/ScheduleFixedInterval dictionary
                "radiant_fraction": 0.3, # fraction of heat that is long wave radiant
                "latent_fraction": 0, # fraction of heat that is latent
                "lost_fraction": 0 # fraction of heat that is lost
                }
            """

  Html page:

  ![image](https://user-images.githubusercontent.com/19495783/79592618-388f5500-80a8-11ea-85a2-3406ecb5f0db.png)

### 5.3 Literal block
There are multiple ways to show syntax-highlighted literal blocks in a docstring:

* **Using shell directive:**

  Using the `.. code-block:: shell` directive followed by an indented literal block and separated from the surrounding paragraphs by blank lines.

        ...
        This is suitable for nearly all practical purposes and the only cases
        that could yield an incorrect result are when a point is co-linear with
        two or more polygon edges along the X vector like so:

        .. code-block:: shell

             _____     _____     _____
            |  .  |___|     |___|     |
            |_________________________|

        While this method covers most fringe cases, it will not test for whether
        a point lies perfectly on the edge of the polygon so it assesses whether
        ...

Html page:

![image](https://user-images.githubusercontent.com/19495783/79589959-3deaa080-80a4-11ea-944b-41c90d266fef.png)

  More information on code-blocks [here](https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html#directive-code-block).

* **Using reST doctest blocks:**

  Literal code blocks are introduced by ending a paragraph with the special marker `::`. The literal block must be indented and separated from the surrounding paragraphs by blank lines.

"""Ladybug Data Collections.

    Collections have the following inheritance structure::
    
                                 Base
               ___________________|__________________
              |             |           |            |
            Hourly        Daily     Monthly     MonthlyPerHour
        Discontinuous
              |
            Hourly
          Continuous

    All Data Collections in this module have the ability to:
    ...

Html page:

![image](https://user-images.githubusercontent.com/19495783/79591670-d7b34d00-80a6-11ea-9c65-d53cc66ae01a.png)

  More information on reST doctest blocks [here](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html#rst-literal-blocks).


### 5.4 External links

Including external links does note require any special formatting with the exception of URLs that extend beyond the maximum line length limit. A backlash('\') can be used in those cases to split the address in two lines. Note there is no indentation in the second line.(*)

        @property
        def sky_temperature(self):
            """Return annual Sky Temperature as a Ladybug Data Collection.

            This value in degrees Celsius is derived from the Horizontal Infrared
            Radiation Intensity in Wh/m2. It represents the long wave radiant
            temperature of the sky
            Read more at: https://bigladdersoftware.com/epx/docs/8-9/engineering-reference\
    /climate-calculations.html#energyplus-sky-temperature-calculation
            """

Html page:

![image](https://user-images.githubusercontent.com/19495783/79588077-6a50ed80-80a1-11ea-9e24-76ea0723a94d.png)

(*) Against google recommendation: https://google.github.io/styleguide/pyguide.html#32-line-length

### 5.5 Notes
When adding notes such as references using the `Note` section header is recommended.

    def zhang_huang_solar(alt, cloud_cover, relative_humidity,
                          dry_bulb_present, dry_bulb_t3_hrs, wind_speed,
                          irr_0=1355):
        """Calculate global horizontal solar irradiance using the Zhang-Huang model.

        Note:
            [1] Zhang, Q.Y. and Huang, Y.J. 2002. "Development of typical year weather files
            for Chinese locations", LBNL-51436, ASHRAE Transactions, Vol. 108, Part 2.

        Args:

Html page:

![image](https://user-images.githubusercontent.com/19495783/79374037-1620fe80-7f25-11ea-9394-216319358de0.png)


### 5.6 Inline markups

**Special characters:**
Since standard reST inline markups may be used inside docstrings:

* one asterisk: \*text\* for emphasis (italics),
* two asterisks: \*\*text\*\* for strong emphasis (boldface)
* back quotes: \`\`text\`\` for code samples.


Note that if asterisks or backquotes appear in running text they could create a conflict with Sphinx autodoc generator and should be escaped with a backslash. Example:  `Antimatter is a material that can \'subtract\' volumes from other volumes.`


