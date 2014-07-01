# FORTPY: Testing Groups

Return to the [Unit Testing Main Page](https://github.com/rosenbrockc/fortpy/wiki/Unit-Testing-Package)

## `<global>` Tag

The global tag gives definition and initialization information for those variables that will be declared as variables in the fortran program. Since the context of the program is a parent to all methods contexts called from the program, we call them "global" variables.

`<global name="dFull" type="real(dp)" modifiers="pointer" default="> null()" dimensions=":,:" />`

- **_default_** specifies the default value to assign to the variable as part of initialization. Can be the name of an existing variable or a valid fortran function. The contents of the attribute will be pasted directly into the program after the "=", e.g. `int i =[default]`. Any spaces etc. that need to appear after the equals should be in the attribute.
- **_dimensions_** specifies that an array of the type should be defined. The number of elements in each dimension is specified separated by commas.
- **_kind_** specifies the precision (kind) of int or real types, or the name of a derived type being defined.
- **_modifiers_** lists definition modifiers that should appear after the type declaration. Possible values are: allocatable, pointer, optional etc. The dimension keyword should not appear here, rather the dimensions should be declared using _dimensions_.
- **_name_** specifies the name to use when defining and referencing the variable within the program context. It should match the names of method parameters if auto-matching is used; otherwise the _paramlist_ attribute of pre-requisite calls, or `<mapping>` tags for the method being tested, should be used.
- **_type_** specifies a valid fortran type for the variable. If the variable is a derived type, the fortran type should be `type` or `class` and the name of the derived type should appear in _kind_.

## `<assignment>` Tag

The instance tag allows the values of variables to be changed between calls to pre-requisite/dependency methods and the actual executable being tested. The variable's value can be changed via direct assignment or a call to one of its methods if it is a fortran class. The following example would not be found in a real application, but shows all of the possible tags and attributes allowed inside of `<assignment>` tags.

```xml
  <assignment name="platTyp" value="identifier" allocate="true">
    <conditionals>
      <if condition="LatDim==3" value="bulkconstant" />
      <elseif condition="LatDim==2" value="surfconstant" />
    </conditionals>
    <value identifier="bulkconstant" constant="'b'" />
    <value identifier="surfconstant" constant="'s'" />
    <value identifier="filevalue" folder="./tests" file="variable.in" repeats="true" 
           rename="othervar.in" />
    <value identifier="functionvalue" function="SIN(pi)" />
    <value identifier="embeddedmethod" embedded="embedded(params)" paramlist="a,b,c" 
           prereqs="true" />
  </assignment>
```

As you can see in the example, the `<assignment>` tag only has three possible attributes:

- **_name_** |required| the name of the variable that needs to have its value changed.
- **_value_** if the variable will have its value set directly (i.e. not with a `<conditional>` block), set _value_ to be the identifier of one of the nested `<value>` tags.
- **_allocate_** is either "true" or "false". By default, a variable with modifier `allocatable` will be allocated by the framework as part of this `<assignment>`. If another subroutine or `<prereq>` will allocate the variable, set `allocate="false"` to prevent run-time reallocation errors.

The rest of the information needed to set the variable's value is in a `<conditionals>` block or a `<value>` tag. A `<value>` tag is _always_ required when an assignment is made.

### `<conditionals>` Block

This XML element is parent to `<if>`, `<elseif>` or `<else>` tags that specify logical tests to perform and the value to set if the test is true. `<if>` and `<elseif>` require a _condition_ attribute to be set. All of them require a _value_ attribute.

- **_condition_** should be valid fortran code that would be inserted as part of an `if` or `elseif` statement. The value of this attribute is pasted directly into the *.f90 file; it is *not* checked for consistency/accuracy.
- **_value_** should be set to the value of the _identifier_ attribute from one of the `<value>` tags that appear in the same `<assignment>` group.

The order that the `<if>`, `<elseif>` and `<else>` tags appear inside of the `<assignment>` tag is the _same order_ that they will be output in the *.f90 file.

### `<value>` Tag

The value tag specifies how Fortpy should assign the value to the variable instance. The value can be changed by:

1. direct assignment to a constant; in this case use the _constant_ attribute.
2. calling an embedded procedure in a derived type; for this case use _embedded_, _paramlist_ and _prereqs_ attributes.
3. reading the value in from an external file; use _folder_, _file_ and _rename_ attributes.
4. calling a function and assigning its return value to the variable; use the _function_ attribute.

All of the `<value>` tags have the following attributes in common:

- **_identifier_** gives the value a unique name within its `<assignment>` block. Used by logical test tags or the main `<assignment>` tag to know how to assign the variable's value.
- **_repeats_** can be either "true" or "false". When a test runs using constant-input mode, the call to the subroutine or function being unit-tested is repeated for each value in an input file. If _repeats_ is set to "true", it means that this variable assignment should take place each time the main unit-testing method is run. Otherwise, the value is only set once at the start of the program.

The other attributes mentioned in the usage scenarios above are described now:

- **_constant_** represents a constant value such as a string or number to set the variable to. This attribute's value must be valid fortran code as it gets pasted directly into the *.f90 program file.
- **_embedded_** for a derived type (i.e. fortran class) specifies the method within the type that should be executed. If the method requires parameters, they should be explicitly noted in the _paramlist_ attribute; otherwise, they are listed with the *same* names as coded call signature.
- **_paramlist_** specifies the exact call signature to use when executing the _embedded_ method. Useful for cases when a `<global>` variable has a different name but can be used as one of the parameters.
- **_prereqs_** can be either "true" or "false". When "true", the embedded method's XML documentation is examined for testing declarations. If any are found that the _embedded_ method depends on, they are run first in the correct order as if that method was being unit tested. *WARNING* when the pre-req chain is processed, if the names of the `<global>` variables or _regular_ parameters are different, they are treated as different variables. Make sure your naming is consistent so that the correct variables are passed to functions.
- **_folder_** is used when the variable's value should be set from the contents of a file. This attribute specifies the folder path _relative to the code root_ where the _file_ will be found.
- **_file_** the name of the source file in _folder_ to use for the variable's value. The file should contain only values. If the variable is a 2D array, the number of values in each row must be the same.
- **_rename_** is used to change the name of the _file_ when it is copied to the execution directory.
- **_function_** specifies the name *and* call list of a function to use for setting the value. The attribute's value must be valid Fortran code for the given context.

## `<mapping>` Tag

Depending on how the method's parameters are defined, global variable names that are auto-generated by a pre-requisite may be different than the calling signature of the method being tested. In this case, you can specify a mapping to tell the framework that a parameter with name "A" should actually be specified by a variable with name "B".

```xml
<mapping name="latTyp" target="platTyp" />
```

- **_name_** the name of the _parameter_ of the method being unit tested.
- **_target_** the name of the _variable_ in the calling program's context.

## `<test>` Tag

The `<test>` tag specifies which input to use when running the executable and which output files
from the execution need to be tested for conformity. In cases where multiple tests have identical
setup, cases can be specified to ease implementation. You can specify multiple `<test>` tags in a single testing group.

```xml
     <test identifier="original" description="Original enumerations tests of basic structures"
           cases="001, 002, 003, 004, 005, 006" timed="true" >
	<input folder="./tests" file="struct_enum.in.{}" rename="struct_enum.in" />
	<output folder="./tests" file="struct_enum.out.{}" template="struct_enum.out.xml"
		identifier="struct_enum.out" />
	<target name="./struct_enum.out" compareto="struct_enum.out" />
     </test>
```

The following attributes describe a `<test>`:

- **_identifier_** uniquely describes the test within the context of the `module.method` being tested. This identifier is used internally and as the name of the executable that gets generated.
- **_description_** is included in the `<summary>` tag of the *.f90 `PROGRAM` that gets generated.
- **_cases_** a list of identifiers to specify multiple executions of this test. The _file_
attributes of both `<input>` and `<output>` tags are formatted using each case value in turn for multiple executions. A separate execution folder gets created for each case in the main tests folder.
- **_timed_** can be either "true" or "false". If "true", the execution time of the main method being unit tested is accumulated for each time it is run and reported along with the accuracy at the end of the test.

### `<input>` Tag

### `<output>` Tag

### `<target>` Tag

- **_compare_** a "?"-separated list of model output files/values that the execution output should be
compared to. The order of the elements should match the order in _target_. "?" is used because it is one of
two characters in python that throw unconditional errors, so they won't interfere with code evaluation of values.
    - If the model output is a file, the name should start with "./", where . represents the path specified
    in _comparepath_. The file name is treated as part of a format string and python's `.format()`
    will be called on the text using the case identifier as the parameter. If no cases are specified, any
    format braces will be treated as part of the file name.
    - If the model output is a value, it should be entered as it would in a python console. Python's
    `eval()` is used to interpret the code.
- **_comparepath_** specifies the path, _relative to the code folder_ from which model output
files will be retrieved (i.e. the . represents the folder where the .f90 files are stored).
- **_generator_** specifies the name of a subroutine that should be called in order to generate the
output file for comparison. The subroutine is called as-is, any parameters it needs should be specified
here in the attribute. If those parameters don't exist as part of automatic matching, they should be declare
using `<global>` tags in the testing group.
- **_mode_** specifies the comparison mode to use from the compare template. If not specified, the mode
"default" will be used. To understand how comparison modes work, see that section of the documentation.
- **_rename_** a comma-separated list of new names for the input files. For example, if the input
files in the sources folder are "input1, input2, input3" for cases 1, 2 and 3 but the program expects a file
with the name of "input", you can specify that it should be renamed to input using this attribute. If one
file doesn't need to be renamed, but others do, specify the same name for that file. In other words, there
must be a matching entry _for each_ file in _sources_ if the attribute is specified.
- **_runtime_** specifies a tolerance on how long the unit test should take to run. Specify a range
like "3-10m" where m = minutes and h = hours. The runtime attribute doesn't support runtimes longer than 24
hours. A unit test shouldn't take that long!
- **_sourcepath_** specifies the path to the input files _relative to the code folder_.
- **_sources_** a comma-separated list of input files that the unit tests needs to run. These names
follow the same conventions as the _compare_ file names. They will be processed with `.format()`
and the case identifier (if specified). The source files should be in the _sourcepath_ directory.
- **_target_** a comma-separated list of names of output files or program variables whose values
need to be checked for consistency after the program has executed.
    - If the target is a file, it must start with "./" where . is represents the path to the folder
    that the program was executed in.
    - If the target is a variable name (includes derived type members) its value will be written to
    a file by the fortpy module that is automatically included in compilation by the framework. It may
    be compared to a hard-coded value or another file specified in _compare_. If the variable is
    a derived type, it should have a public member-procedure called `test\_output_(_filename_)`
    that saves its representation for testing purposes to the filename specified. Filenames have type
    `character(80)`.
- **_template_** a comma-separated list of XML template filenames to use for comparing the model
outputs to those generated by the executable.

## `<prereq>` Tag

Often, before a method can be tested, many other methods need to be called to read input files, pre-process
data etc. These methods can be specified in a `<prereq>` tag. **IMPORTANT!** the framework assumes
that you have put the `<prereq>` and `<instance>` tags in the order that they need to be executed.

When a pre-req is specified, the framework will examine its testing groups to determine if it also has any
pre-reqs specified. If it does, all of them are chained in the correct order so that they execute correctly.
This also means that any auto-parameters specified by a pre-reqs testing group will be initialized
automatically. If a parameter with the same name exists in multiple methods being executed, the framework
assumes that they are the **same** variable. If this is not correct, the chaining should be prevented
using the _terminate_ attribute on the pre-req. In that case, __all__ pre-reqs that are required
should be specified explicitly and _paramlist_ should be used to specify which variables go in
which places in the calling signature.

`<prereq method="io_utils.read_input" 
        paramlist="title,LatDim,parLV,nDFull,dFull,k,equivalencies,
		 nMin,nMax,eps,full,labelFull,digitFull,fname,
		 cRange,conc_check" />`

- **_method_** a module.subroutine that should be executed before the method being tested.
- **_paramlist_** a comma-separated list of variables in the calling program's context in
the order that they should be passed to the subroutine call.
- **_terminate_** if "true", the framework will not follow the dependency chain of the
subroutine to determine if it has any pre-req or variable specifications for it to run correctly.
