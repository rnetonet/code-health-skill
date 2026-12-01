---
name: code-health
description: Review and refactor code for readability, maintainability, and safe interfaces using Google's Code Health series. Use for code health reviews, focused cleanup, simplifying control flow, naming and comments, API design, or drafting and responding to code review feedback.
---

# Code Health

Improve how easily the next maintainer can understand, use, and change the code. Use the repository's conventions and the user's scope to decide which changes are worthwhile.

## Apply the guidance

1. Start with the diff or code in scope. Read enough surrounding code, call sites, and tests to understand the current behavior, caller contract, and conventions. Identify the decision, assumption, or coupling that makes the code hard to follow or change.
2. Use the smallest change that addresses that problem. Trace affected paths before and after a refactor. Check evaluation order, side effects, errors, defaults, and public contracts where they matter. Run the relevant existing checks and add coverage when an affected behavior would otherwise go unverified.
3. In a review, lead with concrete findings. Give the location, explain the consequence to the reader or caller, and propose an actionable change or ask a focused question if context is missing. Mark optional suggestions clearly. When addressing feedback, clarify the code or its contract where future readers could have the same question.

## Read the relevant reference

- [Readability](references/readability.md) covers naming, comments, branching, cognitive load, function structure, collections, and data flow.
- [Design and maintenance](references/design-and-maintenance.md) covers domain and value types, public contracts, external dependencies, exceptions, speculative abstractions, and incremental cleanup.
- [Code review and change history](references/code-review.md) covers focused diffs, self-review, feedback, commit messages, issue context, and team practices.

The references paraphrase the 31 posts in the [Google Testing Blog's Code Health series](https://testing.googleblog.com/search/label/Code%20Health). Each entry links to its original article.
