# FORTPY: Unit Testing

## Quickstart

Instead of reading the entire document from start to finish, here is a quick checklist of how to enable unit tests for a subroutine.

1. Create an output template that describes how to compare the output files that will be created by the tests.
2. Alter the fortran code to add a Fortpy XML element (as a comment) on the first line of the output files that need to be compared.
3. Determine what the method needs to run successfully: list any methods that need to be run first, variables that need values initialized etc.
4. Create an XML file with the same name as the fortran code file that contains the method to be tested. Add a testing group to it with tags for the pre-reqs and variables that the method needs to run.

Once those steps have been completed, you can run the unit testing script located in `fortpy/scripts/runtests.py`. PS: you may need to read some of the documentation after all if you don’t know how to do any of the things in the list. To get you started, here is the tag that needs to be at the top of output files to compare. If it isn’t there, they are assumed to be version 1.

￼￼    `<fortpy version="2"></fortpy>`

## Overview

The python package `fortpy.testing` allows unit tests to be dynamically generated using XML tags that decorate a subroutine or function. This document outlines the various XML tags and attributes available and how they change the behavior of the test generation and execution.

### Steps Performed to Generate a Test

Whenever the unit testing framework runs, it performs the following in order:

- Parse all modules in the specified directory as well as any dependencies of those modules.
- Look through all the XML doctags to find testing groups.
- If a testing group was found, complete the steps in the next list; otherwise do nothing.

For each module method that has a testing group:

- Create a folder for the module.method.
- Examine the code files that the subroutine or function needs to compile and see which have been modified.
- Copy any new/modified files across to the folder.
- Generate a `tester.f90` fortran program.
- Generate a Makefile for the program with the module in the correct order for dependencies.
- Compile the program; if it compiles run all tests specified in the testing group.

When the fortran program is generated, the framework determines which variables are needed and
initializes them based on the directives in the testing group. Any executable dependencies
(i.e. methods that need to be run before the one being tested) are executed in the correct order.
Results of comparing the output files to the model output files are saved to a `filename.results`
file in the test directory.