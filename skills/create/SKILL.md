---
description: Create a comprehensive test file for each python function in a folder where none exists
disable-model-invocation: true
---

If two args are passed when invoked, for each function $2 (FUNCTION_NAME) in the ".py" file $1 (FILE_NAME) do the following:
Else if one arg is passed when invoked, for each function (FUNCTION_NAME) in the ".py" file $1 (FILE_NAME) do the following:
Else if no args are passed when invoked, for each function (FUNCTION_NAME) in each ".py" file (FILE_NAME) in this folder, including subfolders, do the following:

Comprehensively test the Python function {FUNCTION_NAME} located in {FILE_NAME}.py.

Test file location

Place the tests in a file named {FILE_NAME}_{FUNCTION_NAME}_tests.py (e.g. tests for
multiply_three in math_functions.py go in math_functions_multiply_three_tests.py).

If that test file already exists, APPEND the new test functions to the end of it — do not
overwrite or remove anything already there, and avoid duplicating existing test names.

If it does not exist, CREATE it, including the necessary imports (e.g. import the function
under test from its module) and a pytest-style structure.

What to test

First, read the target function carefully and design test cases based on:

The function's NAME and what it implies the function should do.

The actual CODE / logic of the function (every branch, operator, and return path).

Any COMMENTS, docstrings, or type hints inside the function.

Then additionally test for the following caller-specified cases (may be empty):
{THINGS_TO_TEST}

Coverage expectations

Think hard about edge cases and generate thorough coverage, including where applicable:

Typical / "happy path" inputs with known expected outputs.

Boundary values (0, 1, -1, very large/small numbers).

Negative numbers, floats vs ints, and mixed types.

Special values (None, empty inputs, zero divisors) and whether they should raise.

Commutativity / ordering of arguments if relevant.

Expected exceptions — assert the correct error type is raised for invalid input.

Floating-point comparisons using approximate equality (e.g. pytest.approx) rather than ==.

Requirements

Use clear, descriptive test function names (test_<function>_<scenario>).

Each test should assert a specific, correct expected value — compute it yourself, don't just
assert the function returns "something".

Make the file runnable with pytest and self-contained.

After writing, briefly summarize which cases you covered and any behavior you found ambiguous
or potentially buggy in the original function.

Variables to fill in:

{FILE_NAME}: the Python module containing the function (without .py)

{FUNCTION_NAME}: the function to test

{THINGS_TO_TEST}: optional list of specific cases the user wants verified (leave blank if none)