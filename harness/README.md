# harness

The shared harness that runs every agent the same way.

Planned contents:

- a fake review source that serves synthetic reviews and business profiles
- the fixed tool interface agents use: `list_reviews`, `get_profile`, `save_draft`, `escalate`
- a runner that executes an agent over a set of reviews and writes the run log
- the scorer: automatic pass or fail checks, with a missed escalation counted double

Not yet written.
