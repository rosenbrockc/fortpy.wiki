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
