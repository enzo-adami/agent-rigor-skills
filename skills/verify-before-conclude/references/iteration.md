# Verification loops: iterative check-and-correct cycles

Structure verification as cycles: generate, self-check, correct, re-check, with credit assignment per step.

## When to use
- After any significant modifying action.
- When a result must be validated before it counts as done.
- For complex tasks, as a complement to a single verification checkpoint.

## What it is
A single checkpoint verifies once. A verification loop repeats the cycle until no blocking problem remains, within a fixed budget.

## Four phases

### Phase 1: Generate
1. Run the action or produce the result.
2. Record what was done (output, files changed, commands run).
3. Timestamp the start of the loop.

### Phase 2: Self-check
1. Critique the result against explicit criteria, not just "I check".
2. Use tools to check (read files, run commands, compare).
3. List the problems found with a severity: blocking, warning, minor.
4. Credit assignment: note which step supplied which piece of information.

### Phase 3: Correct
1. For each blocking problem: propose and apply a fix.
2. For each warning: document it and decide (fix, or ignore with a justification).
3. For each minor problem: note it for later.
4. Record the corrections applied.

### Phase 4: Re-check
1. Run Phase 2 again on the corrections.
2. New problems: loop back to Phase 3.
3. No blocking problem: mark as validated.
4. Record how many loops were needed and how effective they were.

## Validation criteria
- Each loop has clear credit assignment.
- Corrections are traceable (diff, commit, or a note in the work log).
- Maximum 3 loops; beyond that, report to the user.
- Minor problems do not trigger an extra loop.

## Pitfalls
- **The session's own budget wins.** If the current prompt sets a tool budget ("at most 4 tools", "no tools"), the loop lives inside that budget and never justifies exceeding it. Over-verifying a trivial task turns a short answer into a tool-heavy project and loses the final answer.
- **Do not loop forever.** Max 3 loops, then escalate.
- **Do not confuse verification with execution.** Verification critiques; it does not execute.
- **Do not ignore warnings.** Document them and fix them if possible.
- **Do not over-verify.** A simple action (reading a file) needs no loop.
- **Inverted canary.** A drift canary can come out green when it should be red. Check the direction of the exit code: `exit 0` is success/green, non-zero is failure/red. A canary that passes when there is no response at all is inverted.

## Examples
1. **File edit:** write, then check the write's receipt or read the file back, diff, correct if needed, re-check.
2. **Command execution:** run, then check output and exit code, then correct on error, then re-check.
3. **Skill creation:** draft, then read and validate the format, then correct, then re-check.

## Related
- `references/pre-action.md`: verification before the action.
