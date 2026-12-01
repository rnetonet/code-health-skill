# Code review and change history

## Prepare a change

- Review the actual diff before handing it off. Look at it as a new reader, revisit design choices once the change works, and seek early design feedback when a decision is expensive to reverse. Preserve important context in the code where future maintainers will encounter it. After substantial review feedback, reread the full change. [Too Many Comments on Your Code Reviews?](https://testing.googleblog.com/2017/06/code-health-too-many-comments-on-your.html)
- Keep each pull request focused on a single purpose so the reviewer can trace the change, verify tests, and reason about rollback. Preserve a working intermediate state when splitting changes. A cross-cutting migration can still be focused even when it touches many files. [In Praise of Small Pull Requests](https://testing.googleblog.com/2024/07/in-praise-of-small-pull-requests.html)
- Write a commit subject that makes sense in a history listing. Put the reason and relevant tradeoffs in the body. Link to the issue when it records the problem, design discussion, or related changes. Small standalone edits can carry their context in the commit itself. [Providing Context with Commit Messages and Bug Reports](https://testing.googleblog.com/2017/09/code-health-providing-context-with.html)

## Give and respond to feedback

- When you cannot follow a block after a reasonable read, flag the exact point where you lost the thread. Ask for a clearer name, simpler structure, or clarification. Review the revised code for correctness once the intent is visible. [Understanding Code In Review](https://testing.googleblog.com/2018/05/code-health-understanding-code-in-review.html)
- Assume competence and discuss the code and its effects. Explain the rationale, give specific next steps, and mark optional feedback as such. Ask for missing context and explain tradeoffs when you disagree. [Respectful Reviews == Useful Reviews](https://testing.googleblog.com/2019/11/code-health-respectful-reviews-useful.html)
- State what prompted the comment and what outcome would address the concern. Give a short example when the requested change is difficult to describe, and leave room for the author to choose the implementation. If repeated exchanges stall, suggest a direct discussion and record the decision on the review. [Better Feedback Makes for Faster Reviews](https://testing.googleblog.com/2023/08/testing-on-toilet-presents.html)
- Treat a reviewer's confusion as evidence that the code may need clarification. Fix straightforward issues in the diff. For contested feedback, ask what concern drove the suggestion and look for a change that resolves it. Explain any contract or constraint that led to the current choice. [The Secret to Great Code Reviews: Respect Reviewers' Comments](https://testing.googleblog.com/2023/10/the-secret-to-great-code-reviews.html)

## Improve the team's practices

- For team-wide work, identify recurring sources of maintenance friction. Shared review guidance, education, and tooling can address problems that repeat across teams. Let teams with codebase context own local changes and share practices that prove useful. [Google's Internal Code Quality Efforts](https://testing.googleblog.com/2017/04/code-health-googles-internal-code.html)
