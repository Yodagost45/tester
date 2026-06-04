---
description: Evaluate and QA all unit tests of each function in a python file and it's tests in a corresponding test file
disable-model-invocation: true
---

If two args are passed when invoked, for each function $2 (FUNCTION_NAME) in the ".py" file $1 (FILE_NAME) do the following:
Else if one arg is passed when invoked, for each function (FUNCTION_NAME) in the ".py" file $1 (FILE_NAME) do the following:
Else if no args are passed when invoked, for each function (FUNCTION_NAME) in each ".py" file (FILE_NAME) in this folder, including subfolders, do the following:

Comprehensively evaluate and QA all tests for the Python function {FUNCTION_NAME} in
{FILE_NAME}.py, whose tests live in {FILE_NAME}_{FUNCTION_NAME}_tests.py.

Step 0 — Check the test file exists

If {FILE_NAME}_{FUNCTION_NAME}_tests.py does NOT exist, do not create it. Instead, add a
comment directly above the def {FUNCTION_NAME} line in {FILE_NAME}.py:
# WARNING: Function has no tests.
Then stop.

If it exists, proceed.

Step 1 — Understand the function under test

Read {FUNCTION_NAME} carefully — its name, code/logic (every branch, operator, return path),
docstring, comments, and type hints. From this, build your own mental list of the cases that
SHOULD be covered for the function to be considered comprehensively tested.

Step 2 — Evaluate each existing test

For every test in the test file:

Add an inline comment (above the test, or above the relevant assertion) describing what the
test does / what it is testing for — but ONLY if such an explanatory comment does not already
exist. Do not duplicate existing descriptions.

Critically assess the test for problems, e.g.:

Incorrect expected value (the assertion's expected result is wrong).

Weak/meaningless assertions (asserts "something" rather than a specific correct value).

Wrong use of equality for floats (== instead of approximate comparison).

Test name/description not matching what it actually checks.

Redundant/duplicate tests, or tests that can never fail.

Brittle or incorrectly-scoped exception handling.

If you find an issue, add an inline comment marking it. Place it on the specific line where the
issue lies; if the issue concerns the test as a whole, place it just below that test's
description comment. Prefix each with # ISSUE: and explain the problem clearly.

Step 3 — Assess overall coverage

Compare the existing tests against the case list you built in Step 1. Identify any missing
coverage (untested branches, edge cases, boundary values, negative/zero/None inputs, type
errors, ordering/symmetry, large values, etc.).

Step 4 — Verdict comment at the top of the TEST file

Add a comment block at the very top of {FILE_NAME}_{FUNCTION_NAME}_tests.py:

If every test is correct AND coverage is comprehensive with no issues:
# Function is comprehensively tested

Otherwise:
# WARNING: Function potentially missing test cases
Immediately below this warning, list every issue found and every missing test case, as a
bulleted comment, so the reader knows exactly what needs fixing or adding.

If a verdict comment already exists at the top, update it to reflect the current evaluation
rather than adding a second one.

Step 5 — Verdict comment at the top of the FUNCTION

Add a comment directly above the def {FUNCTION_NAME} line in {FILE_NAME}.py:

If the function is comprehensively tested with no issues:
# Function is comprehensively tested

Otherwise:
# WARNING: Function potentially missing test cases - see {FILE_NAME}_{FUNCTION_NAME}_tests.py for details

If such a comment already exists, update it rather than duplicating it.

Requirements

Do NOT change any test logic, assertions, or the function's behavior — this is a
read/annotate-only QA pass. Only add or update COMMENTS.

Run the test suite (e.g. python -m pytest {FILE_NAME}_{FUNCTION_NAME}_tests.py) as part of
your evaluation so verdicts reflect actual pass/fail behavior, not just inspection.

After finishing, give a short summary of your verdict and the key issues / missing cases.

Variables to fill in:

{FILE_NAME}: the module containing the function (without .py)

{FUNCTION_NAME}: the function whose tests are being evaluated