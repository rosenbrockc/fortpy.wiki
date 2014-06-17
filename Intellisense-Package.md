# FORTPY: Intellisense

Although the python packages for parsing Fortran modules can be run standalone on specific code files, they can be integrated with emacs for real-time code support during development. Other editors are not supported at the moment. Here are the builtin behaviors once Fortpy and Fortpy-el have been configured correctly.

## Completion on Idle

If the cursor sits still for a set amount of time (default: 1 sec), it requests context-specific information for the current cursor location. When the context is analyzed, only the text to the _left_ of the cursor position is used. If there is also text to the right, it will be ignored. The following are common usage scenarios:

- **call signatures**: when you forget the exact call signature of a method, let the cursor sit for a second to see specific documentation for the current parameter that the cursor is on.
- **variable assignments**: if a few variables have a common prefix and you don't remember the full name of the one you want. Any matching variables (including CamelCase matches) with their documentation strings are displayed for selection.
- **function calls**: when assigning values to variables via function calls, typing a few characters will bring up all matching functions with descriptions of what they do from the documentation tags.

## Completion on `%`

In Fortran, members and procedures that belong to user-defined types are accessed using a "%". When "%" is pressed, Fortpy looks at the name of the variable immediately preceding "%" and finds its type information to offer suggestions for possible members or methods to call. As long as each of those members or methods has documentation tags, their descriptions will also be provided.

For procedures inside a user-defined type, Fortpy looks at the actual method in the body of the `module` to find the documentation tags. This is also true for procedures that use an alternate name via the syntax `procedure, public :: public_name => module_method`.

