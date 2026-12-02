# Runtime loop patterns

Operational details not already covered by the main `anti-loop` protocol.

## Repeated mutation or identical failure

- After a mutating tool call, inspect its result before another mutation.
- After two identical failures, change the causal hypothesis or the input; changing only the tool name is not a pivot.
- At a hard repeat guard, stop the blocked invocation, not automatically the whole mission. Identify which dependency is unavailable, keep verified results, and continue any authorized independent gap. Report a task-level blocker only when no useful authorized action remains. Do not ask for a generic "continue" merely to restart the same preparation.

## Code written without syntax validation

Compile or lint generated Python or shell before running it. When validation identifies a line, correct that line; do not rewrite the same payload blindly.

## Role alternation in message history

An empty-response retry can create adjacent assistant or tool messages, which some APIs reject. If a provider error mentions role alternation, check how the retry path builds the message sequence before blaming the model or the provider.

## Cross-turn repetition

A runtime repeat counter can span turns. A lookup blocked after a new turn is still the same unresolved campaign: use the previous result, make one material pivot, or land.

## User stop contracts

An explicit user stop point or tool budget is a hard ceiling. Internal task lists and completion protocols do not override it.
