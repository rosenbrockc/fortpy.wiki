# FORTPY: XML Input

Here we describe how to create an XML template file for using XML input files in your program. As described in the [interoperability package](), Fortpy can handle automatic file conversions between XML and plain text files so that your code can support XML input files without needing to change your code or try and get Fortran to talk XML. Here are the advantages of XML input:

1. Named keywords for parameter values.
2. Keywords can appear in any order in the file.
3. Human-readable structure makes it easy to understand what the input file is doing.
4. Your code still gets to use the regular plain-text input files it does now.

## Creating an XML Input Template

For an example of a real-life XML input template, see [struct_enum.in.xml]().

The root node in all XML input templates is `<fortpy mode="template" direction="input" versions="1,2">`. The _mode_ and _direction_ attributes are mandatory and should have the values of "template" and "input" respectively. The versions attribute is also necessary, and lists the number of file versions that this template file handles. Although you can tell the conversion scripts etc. to use specific template files, if you name the template file the same way as the input file (i.e. the plain-text file) and append a `.xml` on the end, Fortpy will automatically match it up to the input file for conversion.

There are only three possible tags that have meaning in the XML template:
- `<comments>`: specifies a character(s) to use for comments. Any comments that are added as _comment_ attributes in the XML input file will be inserted in the plain text file after this symbol.
- `<line>`: represents a single line in the plain-text input file.
- `<group>`: represents a line in the plain text file that gets repeated a specific number of times.

We will look at the last two tags individually since they are a bit more complicated.

## `<line>` Tag

The line tag translates an XML tag into a single line in the plain-text input file. The order that the `<line>` tags appear in the XML template is the _same_ order they will be written to the plain-text file. All that Fortpy does is:

1. Step through the template one line at a time.
2. If the line applies to the _target version_ of the plain-text file we are creating, include it.
3. Look for the tag in the XML input file whose tag name matches the _id_ attribute of the line and insert its value plus any comments that were included.

### Attributes

- *id*: the name of the tag in the XML input file whose value should be used for this line.
- *type*: a comma-separated list of data types for the input string being copied over. Supplying this information allows input validation to take place before the Fortran executable runs. As an example, if we have an Aluminum atom at vector (0,0,1), the input line might look like "Al 0. 0. 1.". Then the _type_ attribute would be `type="string,float"`. See also the _values_ attribute documentation.
- *values*: specifies how many values of each type in the _type_ attribute are present in the value string. Using the example from the previous line, we have _one_ string value followed by _three_ float values. So, for the _values_ attribute we would use `values="1,3"`.
- *versions*: which versions of the plain-text input file this line applies to. Specify multiple versions using a comma-separated list.
- *comment*: an optional comment to place in the input file on the line immediately preceding this line's value. The comment will be placed after the comment character(s) specified in the `<comment>` tag.
- *from*: when the value of a line depends on how many lines appear in a group, you can use _from_ to instruct Fortpy where to get the value from. _from_ should be the name of a group to get the value from.
- *operator*: in connection with using _from_, _operator_ specifies how the value will be retrieved. The default value is "count" which says that the value for the line should be the number of items that appear in the group specified by _from_.

## `<group>` Tag

