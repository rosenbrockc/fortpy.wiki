# FORTPY: XML Input

Here we describe how to create an XML template file for using XML input files in your program. As described in the [interoperability package](), Fortpy can handle automatic file conversions between XML and plain text files so that your code can support XML input files without needing to change your code or try and get Fortran to talk XML. Here are the advantages of XML input:

1. Named keywords for parameter values.
2. Keywords can appear in any order in the file.
3. Human-readable structure makes it easy to understand what the input file is doing.
4. Your code still gets to use the regular plain-text input files it does now.

## Creating an XML Input Template
