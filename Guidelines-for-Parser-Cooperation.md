# FORTPY: Parser Functionality

Although the parsers in Fortpy have been built to deal with lots of different coding styles, there a couple of things you might do that limit the effectiveness of the parsers. When the parsers deal with unexpected code forms, you may find that their analysis of your code is incomplete and certain methods or user-defined types are missing.

Adhering to the following guidelines will improve the quality of Fortpy's tools.

## Suggested Coding Best Practices

- **Add Names to End Tokens**: when you declare a type, function or subroutine, add the name to end token for the code element. For example, instead of writing `end subroutine`, write `end subroutine some_method`. This requirement greatly simplifies the parsing of embedded types and executables (i.e. when you declare a subroutine inside of a subroutine, or a type inside of a subroutine).
- **Don't use `!!` in Comments**: the [XML Documentation Standard](https://github.com/rosenbrockc/fortpy/wiki/XML-Documentation-Standard) in Fortpy uses `!!` to specify the start of a documentation string. Since the docstrings are interpreted as XML, if you use `!!` at the start of a regular comment, Fortpy will attempt to parse that line as XML, which generates warnings and slows down the parsers.