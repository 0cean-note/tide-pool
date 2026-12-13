# Repository guidance

This repository contains public individual Muse space design specifications and illustrative SVG samples. Review documentation changes as design changes, not as application code.

## Code Review Rules

- Check changed individual specifications against all referenced shared specifications in https://github.com/0cean-note/0cean-note/tree/main/ebb-and-flow. Read relevant references in full when accessible. Flag consequential conflicts, missing required references, or duplication that causes inconsistent implementations. Preserve explicitly intended space-specific overrides and per-user settings. If a required reference cannot be retrieved, state the verification limitation; do not infer its contents.
- Flag changes that could cause data loss, false deduplication, incorrect aggregation, fabricated missing values, failed-refresh overwrites, or unexpected replacement or resurrection of user-edited or deleted records. Check applicable abnormal cases and boundaries, and distinguish observations from forecasts, assumptions, and AI assessments where relevant. Check README and SVG sample consistency when a mismatch would materially mislead implementation or use.
- Report actionable findings in Japanese, citing the changed file and relevant lines, the conflicting requirement or evidence, the practical impact, and a concise correction. Avoid cosmetic preferences, speculative requirements, and unnecessary enterprise-level complexity. Respect the repository's intended scope of personal-use design specifications. Do not change files or merge pull requests as part of review.

### Specification clarity

- Flag redundant wording, explanations that do not help define or apply a requirement, and unnecessary restatements of requirements. Focus on specification value rather than stylistic preferences.
- State requirements directly and concisely. Flag unnecessary contrasts (such as “not X, but Y”) when the required behavior can be stated on its own.
- Remove or generalize examples that make a general rule appear narrower than intended. Keep examples that clarify a real distinction or boundary.
- Preserve design rationale, constraints, exceptions, and boundary conditions needed for correct implementation.
