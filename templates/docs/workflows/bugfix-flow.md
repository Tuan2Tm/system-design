# Bugfix Flow

## Goal
Fix bugs without broad refactors or guesswork.

## Step 1: Reproduce
Capture:
- failing scenario
- error message
- affected code path

## Step 2: Add regression coverage
When practical, write a failing test that reproduces the issue.

## Step 3: Identify root cause
Do not patch symptoms blindly.

## Step 4: Apply the smallest fix
- keep scope tight
- avoid unrelated cleanup
- preserve existing architecture unless the bug proves the architecture is wrong

## Step 5: Validate
Run the failing test and all relevant checks.

## Step 6: Record learning
Add a short note in the final summary about root cause and why the fix prevents recurrence.
