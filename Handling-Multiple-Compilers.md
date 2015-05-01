An important aspect of software testing is making sure that _all_ relevant compiler versions still work when code is changed; otherwise existing users may be locked out from future updates or bug fixes when new features only work with newer compilers. Specifically for Fortran, we also have the the different behaviors of `ifort` vs. `gfortran`. For example, each handles random seeds differently; if you want to seed the random number generator to fix the output results of unit tests, then the seed input files for `ifort` and `gfortran` are different.

Starting with revision 1.5.4, fortpy supports multiple compilers as described below.

## `compilers.xml` File

This is an example of the new `compilers.xml` file. It specifies names, keys and paths to compilers available on the local system running fortpy.

```xml
<?xml version="1.0"?>
<compilers>
  <compiler path="/usr/local/bin/gfortran" key="g49" name="gfortran49"
	    default="true" />
</compilers>
```

- **_path_** specifies the full path to the compiler executable that fortpy should use.
- **_key_** if specified, this key will be spliced into _all_ input/output files that have `[c]` in the filename (i.e. `[c]` will be replaced by this key before copying input/output files to execution directories). Additionally, when the unit tests are run, the executing directory will be called `module.executable.key` for each compiler used.
- **_name_** for the `-compiler` argument of `runtests.py`. Change that argument to accept a string. If the string is `*`, then run the unit tests separately _for every compiler_ in the `compilers.xml` file. Otherwise, only run those compilers whose names match the string given.
- **_default_** if `-compiler` is run _without_ specifying a string, this is the compiler that would be used by default. If none of the compilers in the file have this attribute, the first one listed is used.

To have fortpy test the code against all the compilers listed in `compilers.xml`, `runtests.py` will be executed exactly as before; the only change is that `-compilers "*"` would be added as an option.

## Differing Input Files

As described in the introduction, if different compilers/compiler families need different versions of input/output files, these can be specified 