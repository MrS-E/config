---
name: junie-cross-review
description: Coordinate independent subagent reviews of local changes, a branch diff, or the last commit; use when you want multiple reviewers to check the same change.
skill-dependencies:
  - junie-model-awareness
---

Review parameters:

- `agents`: number of reviewers; defaults to `2` and must be at least `2`.
- `focus`: optional review focus to give every reviewer, such as correctness, security, or API compatibility.
- `scope`: optional `modified`, `branch`, `last-commit`, or explicit commit/branch range. An explicit scope takes precedence over automatic scope selection.
- `models`: optional model choice for the reviewers. A single chosen model may be used by all reviewers, or provide one choice per reviewer.

Determine the scope before starting reviewers:

1. Always inspect the checkout being reviewed for staged, unstaged, and untracked non-ignored files, even when the user explicitly requested a branch, commit, or range review.
2. If any such local changes exist, ask whether to include them in the review and wait for the answer before proceeding. For a requested branch, commit, or range, a yes adds the local changes to that scope and a no keeps the review limited to the requested committed scope. Never replace an explicit scope with local changes or include them without confirmation.
3. For a local-changes-only request or when no scope was specified, a yes confirms reviewing the detected local changes. If the user declines a local-only review, ask which committed scope they want instead; do not start an empty review. If no scope was specified and the checkout is clean, ask whether the user wants to review the current branch or the last commit.
4. For a branch review, establish the target base branch explicitly; ask if it is ambiguous. Compare the branch from the merge base to `HEAD`. For the last commit, compare `HEAD^` to `HEAD`; ask how to handle a root commit with no parent. For any requested range, preserve its exact boundaries when adding local changes.

Read the `junie-model-awareness` skill for the full configured-provider catalog. Before presenting reviewer choices, filter its entries to the exact provider IDs listed in the `spawn_subagent` tool's `modelProvider` description for this task. Ask which model to use for each reviewer unless the user already provided `models`; validate every preselected model/provider pair against the filtered catalog and ask for a corrected choice before launching if any pair is unavailable. A model may be repeated when the user chooses it for multiple reviewers. Use only exact model/provider pairs from the filtered catalog and pass both IDs as `model` and `modelProvider` to each `spawn_subagent` call. Never choose an exact model on the user's behalf, infer eligibility from project selected/default labels, or silently substitute an unavailable model/provider. If provider eligibility is unavailable, loading, or empty, or model discovery is loading, pause and explain why rather than trying another route. This skill launches in-process subagents; do not use a separate headless process as an automatic workaround for an ineligible route.

Put every eligible compact-catalog model in each reviewer's selectable model options, not just a few examples or one model per maker. Give every reviewer the same full eligible set; the user may choose the same model for multiple reviewers. Do not assume the form has an option-count limit, rely on a preceding chat list, or treat a free-text field as a substitute for selectable options. Only when the form client reports a limit, include the complete eligible list grouped by maker in the form's context while it remains open and state the reported limit. Narrow the choices only when the user requests a shortlist or specifies constraints; do not substitute capability tiers for concrete model choices.

Validate `agents` as an integer of at least `2`; do not silently reduce the requested count. Give every reviewer the same fixed scope, change content, and `focus`, and ask each to review independently without editing files. Ask for actionable findings with file and line references, impact, and a concise rationale; do not ask for a general summary in place of findings.

After all reviewers finish, compare their findings, verify cited locations against the review scope, combine duplicates, and preserve material disagreements rather than hiding them. Report the consolidated findings and note any unresolved disagreement. Do not modify the checkout.