# FORTPY: Global Configuration

Global configuration for all of Fortpy is stored in the `config.xml` file. Look at the [example file](https://github.com/rosenbrockc/fortpy/blob/master/fortpy/config.xml) showing most of the settings currently implemented.

## `<codes>` Tag

When developing real-life codes, new libraries are often compiled with several other code bases that exist in different folders. By default, Fortpy will add all the files in the _same_ folder as the one being edited to the parser. When files are added to the parser, their contents become available to the intellisense feature. However, any modules referenced outside of the current folder will not be parsed unless they are specified in a `<codes>` tag.

The only element with meaning in the `<codes>` tag is a `<trunk>` tag, which specifies the path to a code folder whose `*.f90` files should be added to the parser. It has two attributes:

- **_name_** an identifier for the library whose source files are in _value_. Currently this has no meaning internally in Fortpy, but serves as an identifier for the developer.
- **_value_** is the full path (or path relative to the user directory) to the folder that holds the code files for the library.

## `<mappings>` Tag

Sometimes developers choose to name the `*.f90` file differently than the actual module it contains. For example when a single `*.f90` file contains multiple modules. By default, Fortpy searches for modules by taking the name referenced in a use statement (e.g. `use module`) and appending `.f90` to it. In the example, it would search the current folder and any other folders referenced in `<codes>` for a file called `module.f90` to parse. If it doesn't find it, Fortpy may throw an exception depending on whether it is running in unit testing mode (where every module is required) or auto-complete mode (where the suggestions are just incomplete if the module is missing).

To specify the location of a module with a non-standard file name, add a `<map>` tag to the `<mappings>` section.

- **_module_** is the name of the module referenced in `use` statements.
- **_file_** is the name of the file (no folder paths necessary) that houses the module definition.

