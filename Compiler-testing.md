# Overview

QuteFuzz's testing stage is performed by a single python library file called `lib.py`. This file contains all the testing procedures a user desires to perform on the generated quantum circuits/programs. There are a few conventions to adhere to when adding testing functions, and built-in methods in a base class help to streamline some repeated processes like KS-test and shot count collation.

## Testing Classes

These are the classes that should be invoked at the end of every quantum program. They should be then defined as a child of the parent class `BaseClass` and have testing methods compliant with the following variations:

- Compare uncompiled circuit with compiled circuit
- Compare compiled circuit with the same circuit but converted to another language and compiled
- Simply catch for crashing errors without any differential testing

# Base Class and helper functions

#TODO