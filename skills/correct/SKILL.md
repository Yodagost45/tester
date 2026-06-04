---
description: Implement changes and fix problems with tests and funcitons flagged in comments 
disable-model-invocation: true
---

If two args are passed when invoked, for each function $2 (FUNCTION_NAME) in the ".py" file $1 (FILE_NAME) do the following:
Else if one arg is passed when invoked, for each function (FUNCTION_NAME) in the ".py" file $1 (FILE_NAME) do the following:
Else if no args are passed when invoked, for each function (FUNCTION_NAME) in each ".py" file (FILE_NAME) in this folder, including subfolders, do the following:

Implement new tests and fix existing tests for the Python function {FUNCTION_NAME} in
{FILE_NAME}.py, based on the QA annotations previously added to
{FILE_NAME}_{FUNCTION_NAME}_tests.py (and to the function itself).

Step 0 — Determine starting state

If the function comment above def {FUNCTION_NAME} in {FILE_NAME}.py reads
# WARNING: Function has no tests., OR the test file
{FILE_NAME}_{FUNCTION_NAME}_tests.py does not exist:
there is nothing to remediate yet. Invoke the `tester:create` skill, then continue to Step 3. 
If the create skill is not available, generate a full, comprehensive test suite from scratch
(read the function's name, code, docstring, comments, and type hints to design cases), create
`{FILE_NAME}_{FUNCTION_NAME}_tests.py`, then continue to Step 3.

 

Otherwise, read the test file and collect every QA annotation:

The top-of-file verdict block (# Function is comprehensively tested or
# WARNING: Function potentially missing test cases plus its bulleted notes).

Every inline # ISSUE: comment.
If the verdict is already # Function is comprehensively tested with no # ISSUE: comments
anywhere, there is nothing to do — report that and stop.

Step 1 — Fix existing tests (resolve every # ISSUE:)

For each # ISSUE: comment:

Apply the fix it describes (e.g. correct a wrong expected value, strengthen a weak assertion
to check the exact value, switch float == to pytest.approx, fix a misscoped
pytest.raises, rename a misleading test, remove a redundant/never-failing test).

Compute any new expected values yourself and verify them by reasoning about the function.

Once an issue is genuinely resolved, remove that # ISSUE: comment (keep the plain
description comment so the test stays documented).

Step 2 — Implement missing tests

For every missing case listed in the top-of-file WARNING notes (and any further gaps you
identify while working — e.g. untested branches, boundaries, type errors, ordering/symmetry,
special values), add a new, well-named test:

Give it a descriptive name (test_{function}_{scenario}) and a comment explaining what it
covers.

Assert a specific, correct expected value (computed by you), not just "returns something".

Use approximate comparison for floating-point results.

Do not duplicate existing tests.

Step 3 — Verify

Run the suite: python -m pytest {FILE_NAME}_{FUNCTION_NAME}_tests.py.

All tests must pass. If a newly fixed/added test fails, determine whether the test is wrong
(fix the test) or whether it has revealed a genuine bug in {FUNCTION_NAME}. Do NOT silently
change the function's behaviour to make a test pass — if you believe the function is buggy,
flag it clearly in your summary and ask before altering function logic.

Step 4 — Update verdict comments

Only after the suite passes and all issues/missing cases are addressed:

At the top of {FILE_NAME}_{FUNCTION_NAME}_tests.py, replace the WARNING block with:
# Function is comprehensively tested

Above def {FUNCTION_NAME} in {FILE_NAME}.py, replace the warning comment with:
# Function is comprehensively tested

If, after your work, some issue genuinely cannot be resolved (e.g. it depends on a function
bug you were told not to change), keep the WARNING verdict in both places but update its notes
to list only the remaining unresolved items.

Requirements

Editing test code and test/function COMMENTS is expected here (unlike the QA pass). Do not
change the behaviour of {FUNCTION_NAME} itself unless the user explicitly approves it.

After finishing, summarise: which issues you fixed, which tests you added, the final
pass/fail result, and the final verdict.

Variables to fill in:

{FILE_NAME}: the module containing the function (without .py)

{FUNCTION_NAME}: the function whose tests are being remediated