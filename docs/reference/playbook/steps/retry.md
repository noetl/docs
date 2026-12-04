# Retry in steps

There is no step-level `retry:` block.

Retry is a policy rule on an item of a tool list (`spec.policy.rules`), run by the
worker's `task_sequence` after the item finishes. On a single tool the rules are ignored, so
write a one-item list to retry one call.

## See also
- [Policy rules](/docs/reference/tools/#policy-rules)
