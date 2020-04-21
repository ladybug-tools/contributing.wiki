
## 1 Overview

A docstring is a string literal that occurs as the first statement in a module, function, class, or method definition. Such a docstring becomes the __doc__ special attribute of that object and may be extracted by software tools such as Sphinx.  These software tools will be aware of these conventions, so following them will get you the best results. 

Basic guidelines:
* For consistency, always use """triple double quotes""" around docstrings even though the string fits on one line. This makes it easy to later expand it.
* The entire docstring is indented the same as the quotes at its first line with exception of sections.
* Each section begins with a heading line, which ends with a colon. All sections other than the heading should maintain a hanging indent of four spaces. 


Many of the sections guidelines are extracted from the reStructuredText (reST) markup language. More information can be found  [here](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html).



## 2 Modules

Files should start with a docstring describing the contents and usage of the module. Even though no specific sections are required in module docstrings, it may include special formatting markups such as lists, code blocks and literals (see section 5: 'Other formatting markups'). 

Example:



## 3 Functions and methods

In this section, “function” means a method, function, or generator.

A docstring should give enough information to write a call to the function without reading the function’s code. 

Certain aspects of a function should be documented in special sections, listed below. These sections can be omitted in cases where the function’s name and signature are informative enough that it can be aptly described using a one-line docstring. The sections used in a function docstring include a summary line, a description, an args section, and a returns section. These sections may include special formatting markups such as lists, code blocks and literals (see section 5: 'Other formatting markups').
 

### 3.1 Summary line

A one line string literal followed by a blank line using the following guidelines:
* If this is a one-line docstring the closing quotes are on the same line as the opening quotes.
* In multi-line docstrings the summary line may be on the same line as the opening quotes (""") or on the next line. 
* When specifying default values in this section use 'Default is x' instead of 'Default: x'. Colons are used in other formatting elements inside sphinx autodoc builder and may affect the generated format of the line.


### 3.2 Description

Separated from the summary line with a blank line, this section includes a more elaborate description that may extend multiple lines. 



### 3.3 Args

If your function includes attributes, they should be documented here in the `Args` section using the following guidelines:

* List each argument by name. 
* A description should follow the name, and be separated by a colon and a space. If the description is too long to fit on a single 80-character line, use a hanging indent of four spaces (be consistent with the rest of the file). 
* The description should include required type(s).


### 3.4 Returns

Describe the type and semantics of the return value. If the return value is a tuple, list or dictionary, describe each of its items. The format of this section depends on the return type. 

* **Single return with description and without variable name:**

   If description is a multi-liner, lines use same indenting as first line.
 


* **Single return with description and with variable name:**

   Use _variable_name -- Description_ format. If description is a multi-liner, lines have same indenting as first line.



* **Multiple returns  (tuples / lists / dictionaries):**

   Each of the return items should be listed with their names and follow the formatting guidelines below:
   * In the first line specify the type of data structure and number of elements that it contains. Is impotant to omit the  colon (':') at the end of the line to avoid conflicts with Sphinx autodoc generator.
   * Each return item should have a name.
   * Each item starts with dash symbol ('-') followed by three spaces and item name. 
   * In single-line descriptions use _return_name -- Description_ format.
   * Multi-line descriptions should be placed in a separate line with a hanging indent of four spaces.






### 3.5 Examples of function docstrings

***Example 1: Single line summary with default value***

    @property
    def radius(self):
        """Sphere radius as a number. Default is 10."""
        return self._radius

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79896655-a2746b00-83d6-11ea-9b5d-ab5abba8e520.png)

***

***Example 2: Single return with description and without variable name***

    def sub_faces_by_ratio_rectangle(self, ratio, tolerance):
        """Get a list of faces with a combined area equal to the ratio times this face area.

        This function is virtually equivalent to the sub_faces_by_ratio method
        but a check will be performed to see if any rectangles can be pulled out
        of this face's geometry. This tends to make the result a bit cleaner,
        especially for concave faces that have rectangles (like L-shaped faces).

        Args:
            ratio: A number between 0 and 1 for the ratio between the area of
                the sub faces and the area of this face.
            tolerance: The maximum difference between point values for them to be
                considered a part of a rectangle.

        Returns:
            A list of Face3D objects for sub faces. If there is a rectangle in this
            shape, the scaled rectangle will be the first item in this list.
        """

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79894402-62f84f80-83d3-11ea-977d-e162e1eb8bfb.png)

***

***Example 3: Single return with description and with variable name***

    def calc_sky_temperature(horiz_ir, source_emissivity=1):
        """Calculate sky temperature in Celcius.

        See EnergyPlus Enrineering Reference for more information:
        https://bigladdersoftware.com/epx/docs/8-9/engineering-reference/
        climate-calculations.html#energyplus-sky-temperature-calculation

        Args:
            horiz_ir: A float value that represents horizontal infrared radiation
                intensity in W/m2.
            source_emissivity: A float value between 0 and 1 indicating the emissivity
                 of the heat source that is radiating to the sky. Default is 1 for
                 most outdoor surfaces.

        Returns:
            sky_temp -- A sky temperature value in C.
    """

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79897421-b66c9c80-83d7-11ea-89c0-a1d2b47ceaf6.png)

***

***Example 4: Multiple returns***

    def extract_rectangle(self, tolerance):
        """Extract top and bottom line segments of a rectangle within this Face.

        This method will only return geometry if:

        1)  There are no holes in the face.

        2)  The face is not parallel to the World XY plane.

        3)  There are two parallel edges to this face, which are either
            oriented horizontally or vertically.

        4)  There must be enough overlap between these edges for a rectangle
            to be drawn between them.

        If this Face does not satisfy this criteria, None will be returned.

        Args:
            tolerance: The maximum difference between point values for them to be
                considered a part of a rectangle.

        Returns:
            A tuple with three elements

            -   bottom_edge: A LineSegment3D representing the bottom of the rectangle.

            -   top_edge: A LineSegment3D representing the top of the rectangle.

            -   other_faces:
                A list of Face3D objects for the parts of this face not
                included in the rectangle. The length of this list will be between
                0 (if this face is already rectangular) and 2 (if there are non-
                rectangular geometries on either side of the rectangle.)
        """

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79894779-f6318500-83d3-11ea-95a3-88d1a2835777.png)




## 4 Classes

Classes should have a docstring below the class definition describing the class. 

Certain aspects of a class should be documented in special sections (listed below) following these guidelines: 
* If your class has public attributes, they should be documented here in an `Args` section and excluded from the `__init__` method. 
* If your class has public properties, they should be documented here in an `Properties` section.
* May include special formatting markups such as lists, code blocks and literals (see section 5: 'Other formatting markups').


### 4.1 Summary line

A one line string literal followed by a blank line using the following guidelines:
* If this is a one-line docstring the closing quotes are on the same line as the opening quotes.
* In multi-line docstrings the summary line may be on the same line as the opening quotes (""") or on the next line. 


### 4.2 Description

Separated from the summary line with a blank line, this section includes a more elaborate description that may extend multiple lines.


### 4.3 Args

The class `Args` section follows the same formatting as a function's Args section.


### 4.4 Properties

List the class public properties below the `Properties` section header as follows:
* Use a hanging indent of four spaces and place an asterisk at the start of each property item.
* Only the property name should be listed, no description or property type should be included. 
* If the class in inherited from another class, include also the parent's class public properties.


### 4.5 Examples of class docstrings

_**Example 1**_

    class AlignmentTypes(object):
        """Enumeration of text alignment types."""

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79777141-d1baa780-8304-11ea-8035-8e125b7c4384.png)

***

_**Example 2**_

    class Date(date):
        """Ladybug Date.
 
        Args:
            month: A value for month between 1-12. Defualt: 1.
            day: A value for day between 1-31. Defualt: 1.
            leap_year: A boolean to indicate if date is for a leap year. Default: False.

        Properties:
            * day
            * doy
            * leap_year
            * month
            * year
        """

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79774038-417a6380-8300-11ea-8f73-6de62cbfe38c.png)

***

_**Example 3**_

    class Brighttext(Pattern):
        """Radiance Brighttext Pattern.

        Brighttext is like colortext, but the writing is monochromatic.

        .. code-block:: shell

            mod brighttext id
            2 fontfile textfile
            0
            11+
                    Ox Oy Oz
                    Rx Ry Rz
                    Dx Dy Dz
                    foreground background
                    [spacing]

        or:

        .. code-block:: shell

            mod brighttext id
            2+N fontfile . This is a line with N words ...
            0
            11+
                    Ox Oy Oz
                    Rx Ry Rz
                    Dx Dy Dz
                    foreground background
                    [spacing]

        By default, a uniform spacing algorithm is used that guarantees every character will
        appear in a precisely determined position. Unfortunately, such a scheme results in
        rather unattractive and difficult to read text with most fonts. The optional spacing
        value defines the distance between characters for proportional spacing. A positive
        value selects a spacing algorithm that preserves right margins and indentation, but
        does not provide the ultimate in proportionally spaced text. A negative value insures
        that characters are properly spaced, but the placement of words then varies
        unpredictably. The choice depends on the relative importance of spacing versus
        formatting. When presenting a section of formatted text, a positive spacing value is
        usually preferred. A single line of text will often be accompanied by a negative
        spacing value. A section of text meant to depict a picture, perhaps using a special
        purpose font such as hexbit4x1.fnt, calls for uniform spacing. Reasonable magnitudes
        for proportional spacing are between 0.1 (for tightly spaced characters) and 0.3 (for
        wide spacing).
        """

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79775802-c6667c80-8302-11ea-98b8-670c216a4a2d.png)

***

_**Example 4**_

    class SimulationOutput(object):
        """Object to hold EnergyPlus simulation outputs.


        Args:
            outputs: A list of EnergyPlus output names as strings, which are requested
                from the simulation. If None, no outputs will be requested.
                Note that this object does not check whether the outputs exist
                within the EnergyPlus IDD or are request-able from a given Model.
                (eg. ['Zone Ideal Loads Supply Air Total Cooling Energy']).
                Default: None.
            reporting_frequency: Text for the frequency at which the outputs
                are reported. Default: 'Hourly'.
                Choose from the following:

                * Annual
                * Monthly
                * Daily
                * Hourly
                * Timestep

            include_sqlite: Boolean to note whether a SQLite report should be
                generated from the simulation, which contains all of the outputs and
                summary_reports. Default: True.
            include_html: Boolean to note whether an HTML report should be generated
                from the simulation, which contains all of the summary_reports.
                Default: False.
            summary_reports: An array of EnergyPlus summary report names as strings.
                An empty list or None will result in no summary reports.
                Default: ('AllSummary',). See the Input Output Reference SummaryReports
                section for a full list of all reports that can be requested.
                (https://bigladdersoftware.com/epx/docs/9-1/input-output-reference/\
    output-table-summaryreports.html#outputtablesummaryreports).

        Properties:
            * outputs
            * reporting_frequency
            * include_sqlite
            * include_html
            * summary_reports
        """

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79775187-e3e71680-8301-11ea-812e-af2d6a7d2a3d.png)





## 5 Other formatting markups

Additional formatting markup can be included at module, class or function-level docstrings. The most widely used markups are explained below.

### 5.1 List
To create a bulleted list:
* Place an asterisk at the start of a paragraph and indent properly. For an enumerated list start a line off with a number or letter followed by a right bracket ")". 
* Multi-line items separated by an empty line is recommended.
* A nested list (such as inside the `Args` section) should be surrounded by blank lines. Items should be indented four spaces from the parent list item.

_**Example 1: Inside a function description**_

    @classmethod
    def from_missing_values(cls, is_leap_year=False):
        """Initalize an EPW object with all data missing or empty.

        Note that this classmethod is intended for workflows where one plans
        to set all of the data within the EPW object.  The EPW file written
        out from the use of this method is not simulate-abe or useful since
        all hourly data slots just possess the missing value for that data
        type. To obtain a EPW that is simulate-able in EnergyPlus, one must
        at least set the following properties:

        * location
        * dry_bulb_temperature
        * dew_point_temperature
        * relative_humidity
        * atmospheric_station_pressure
        * direct_normal_radiation
        * diffuse_horizontal_radiation
        * wind_direction
        * wind_speed
        * total_sky_cover
        * opaque_sky_cover or horizontal_infrared_radiation_intensity

        Args:
            is_leap_year: A boolean to set whether the EPW object is for a leap year.

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79598044-49909400-80b1-11ea-9ee6-2cca0afca451.png)

***

_**Example 2: With multi-line items**_

    def validate_analysis_period(self):
        """Get a collection where the header analysis_period aligns with datetimes.

        This means that checks for five criteria will be performed:

        1)  All datetimes in the data collection are in chronological order starting
            from the analysis_period start hour to the end hour.

        2)  No duplicate datetimes exist in the data collection.

        3)  There are no datetimes that lie outside of the analysis_period time range.

        4)  There are no datetimes that do not align with the analysis_period
            timestep.

        5)  Datetimes for February 29th are excluded if is_leap_year is False on
            the analysis_period.

        Note that there is no need to run this check any time that a discontinous
        data collection has been derived from a continuous one or when the
        validated_a_period attribute of the collection is True.  Furthermore, most
        methods on this data collection will still run without a validated
        analysis_period.
        """

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79599379-5f06bd80-80b3-11ea-9081-a452eb3559bf.png)

***

_**Example 3: As a nested list**_

    ...
    Args:
        altitude: numeric
            Altitude angle of the sun in degrees. Note that some models use
            the apparent (refraction corrected) altitude angle, and some
            models use the true (not refraction-corrected) altitude angle. See
            model descriptions to determine which type of altitude angle is
            required. Apparent altitude angles must be calculated at sea level.
        model: string, default 'kastenyoung1989'

            Available models include the following:

            *   'simple' - secant(apparent altitude angle) - this gives -inf at altitude=0
            *   'kasten1966' - See reference [1] - requires apparent sun altitude
            *   'youngirvine1967' - See reference [2] - requires true sun altitude
            *   'kastenyoung1989' - See reference [3] - requires apparent sun altitude
            *   'gueymard1993' - See reference [4] - requires apparent sun altitude
            *   'young1994' - See reference [5] - requries true sun altitude
            *   'pickering2002' - See reference [6] - requires apparent sun altitude

    Returns:
    ...

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79600570-5c0ccc80-80b5-11ea-859a-35d82e26490a.png)


Please see [Lists in reStructuredText](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html#lists-and-quote-like-blocks) for detailed descriptions of lists in docstrings.


### 5.2 Code-block
For documents that have to show snippets of code, the `.. code-block:: python` directive is used followed by an indented snippet of code and separated from the surrounding paragraphs by blank lines. Two widely used python snippets are _Usage block_ and _Dictionary description_.



_**Example 1: Usage Block**_

Used generally in class and function docstrings to illustrate their use through code examples and interactive sessions.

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

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79593647-c881ce80-80a9-11ea-98c8-ca198cd6b638.png)

***

_**Example 2: Usage Block**_

        @staticmethod
        def compute_function_aligned(funct, data_collections, data_type, unit):
            """Compute a function with a list of aligned data collections or individual values.

            Args:
                funct: A function with a single numerical value as output and one or
                    more numerical values as input.
                data_collections: A list with a length equal to the number of arguments
                    for the function. Items of the list can be either Data Collections
                    or individual values to be used at each datetime of other collections.
                data_type: An instance of a Ladybug data type that describes the results
                    of the funct.
                unit: The units of the funct results.

            Return:
                A Data Collection with the results function. If all items in this list of
                data_collections are individual values, only a single value will be returned.

            Usage:

            .. code-block:: python

                from ladybug.datacollection import HourlyContinuousCollection
                from ladybug.epw import EPW
                from ladybug.psychrometrics import humid_ratio_from_db_rh
                from ladybug.datatype.percentage import HumidityRatio

                epw_file_path = './epws/denver.epw'
                denver_epw = EPW(epw_file_path)
                pressure_at_denver = 85000
                hr_inputs = [denver_epw.dry_bulb_temperature,
                             denver_epw.relative_humidity,
                             pressure_at_denver]
                humid_ratio = HourlyContinuousCollection.compute_function_aligned(
                    humid_ratio_from_db_rh, hr_inputs, HumidityRatio(), 'fraction')
                # humid_ratio will be a Data Colleciton of humidity ratios at Denver
            """

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79808665-7d331e80-833c-11ea-9c2c-b4e131ac6498.png)

***

_**Example 3: Dictionary description**_

When specifying a dictionary as a function argument it is good practice to show an example of the dictionary data structure in a code-block with the format below. Please note an issue may be triggered with Sphinx autodoc generator when a colon is placed at the end of the Args item description.

        @classmethod
        def from_dict(cls, data):
            """Create a ElectricEquipment object from a dictionary.

            Note that the dictionary must be a non-abridged version for this classmethod
            to work.

            Args:
                data: A ElectricEquipment dictionary following the format below. (<- a colon
                      here will affect the html output by sphinx)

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

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79592618-388f5500-80a8-11ea-85a2-3406ecb5f0db.png)


### 5.3 Literal block
There are multiple ways to show syntax-highlighted literal blocks in a docstring:

* **Using shell directive:**

  Using the `.. code-block:: shell` directive followed by an indented literal block and separated from the surrounding paragraphs by blank lines.

  _**Example**_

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

  _Html_

    ![image](https://user-images.githubusercontent.com/19495783/79589959-3deaa080-80a4-11ea-944b-41c90d266fef.png)

  More information on code-blocks [here](https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html#directive-code-block).

* **Using reST doctest blocks:**

  Literal code blocks are introduced by ending a paragraph with the special marker `::`. The literal block must be indented and separated from the surrounding paragraphs by blank lines.

  _**Example**_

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

  _Html_

    ![image](https://user-images.githubusercontent.com/19495783/79591670-d7b34d00-80a6-11ea-9c65-d53cc66ae01a.png)

  More information on reST doctest blocks [here](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html#rst-literal-blocks).


### 5.4 External links

Including external links does note require any special formatting with the exception of URLs that extend beyond the maximum line length limit. A backlash('\\') can be used in those cases to split the address in two lines. Note there is no indentation in the second line.(*)

_**Example**_

        @property
        def sky_temperature(self):
            """Return annual Sky Temperature as a Ladybug Data Collection.

            This value in degrees Celsius is derived from the Horizontal Infrared
            Radiation Intensity in Wh/m2. It represents the long wave radiant
            temperature of the sky
            Read more at: https://bigladdersoftware.com/epx/docs/8-9/engineering-reference\
    /climate-calculations.html#energyplus-sky-temperature-calculation
            """

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79588077-6a50ed80-80a1-11ea-9e24-76ea0723a94d.png)

(*) Against google recommendation: https://google.github.io/styleguide/pyguide.html#32-line-length


### 5.5 Notes
When adding notes such as references using the `Note` section header is recommended.

_**Example**_

    def zhang_huang_solar(alt, cloud_cover, relative_humidity,
                          dry_bulb_present, dry_bulb_t3_hrs, wind_speed,
                          irr_0=1355):
        """Calculate global horizontal solar irradiance using the Zhang-Huang model.

        Note:
            [1] Zhang, Q.Y. and Huang, Y.J. 2002. "Development of typical year weather files
            for Chinese locations", LBNL-51436, ASHRAE Transactions, Vol. 108, Part 2.

        Args:

_Html_

  ![image](https://user-images.githubusercontent.com/19495783/79374037-1620fe80-7f25-11ea-9394-216319358de0.png)


### 5.6 Inline markups

Standard reST inline markups listed below may be used inside docstrings:

* one asterisk: \*text\* for emphasis (**italics**),
* two asterisks: \*\*text\*\* for strong emphasis (**boldface**)
* back quotes: \`\`text\`\` for ``code samples``.


Note that if asterisks, quotes or backquotes appear in running text they could create a conflict with Sphinx autodoc generator and should be escaped with a backslash as shown below: 


_Antimatter is a material that can \\'subtract\\' volumes from other volumes._ 

Will render in html as: 

`Antimatter is a material that can 'subtract' volumes from other volumes.`


