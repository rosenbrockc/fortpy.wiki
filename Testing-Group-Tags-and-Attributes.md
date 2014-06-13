# FORTPY: Testing Groups

## `<global>` Tag

The global tag gives definition and initialization information for those variables that will be declared as variables in the fortran program. Since the context of the program is a parent to all methods contexts called from the program, we call them "global" variables.

`<global name="dFull" type="real(dp)" modifiers="pointer" default="> null()" dimensions=":,:" />`

- **_default_** specifies the default value to assign to the variable as part of initialization. Can be the name of an existing variable or a valid fortran function. The contents of the attribute will be pasted directly into the program after the "=", e.g. `int i =[default]`. Any spaces etc. that need to appear after the equals should be in the attribute.
- **_dimensions_** specifies that an array of the type should be defined. The number of elements in each dimension is specified separated by commas.
- **_kind_** specifies the precision (kind) of int or real types, or the name of a derived type being defined.
- **_modifiers_** lists definition modifiers that should appear after the type declaration. Possible values are: allocatable, pointer, etc. The dimension keyword should not appear here, rather the dimensions should be declared using _dimensions_.
- **_name_** specifies the name to use when defining and referencing the variable within the program context. It should match the names of method parameters if auto-matching is used; otherwise the _paramlist_ attribute of pre-requisite calls, or `<mapping>` tags for the method being tested, should be used.
- **_type_** specifies a valid fortran type for the variable. If the variable is a derived type, the fortran type should be "type" and the name of the derived type should appear in _kind_.