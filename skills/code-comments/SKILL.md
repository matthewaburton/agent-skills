---
name: code-comments
description: Writes and reviews code comments -- doc comments that state a contract, and step comments that say what each step of a body does, then why. Use when invoked via /code-comments, when the user asks to "add comments", "improve the comments", "document this code", or "check the comments". Not for replying to pull request comments, or for documents outside the code.
---

# Code Comments

The project's own comment conventions override the rules below. Look for them in its agent instructions, including any nested in directories you will touch.

For Go code, also read [references/go.md](references/go.md).

## When not to use

Do **not** use this skill for commit messages, READMEs, replies to review comments, or generated or vendored files.

## Rules

### 1. A doc comment is a contract

Say what callers can rely on, not how the code does it. Put the ordinary case first, then the edges that matter to a caller: nothing found, a zero or empty value, a repeated call, a failure partway, concurrent use.

- Weak: `Handles photo uploads.`
- Better: `Stores the photo and returns its id. Storing the same photo again returns the first id.`

Promise only what a guard, a test, or a document shows is intended, not what merely happens today. Document internal functions too, unless the name and signature say it all.

### 2. A step comment says what, then why

When a body does several things in turn, separate them with blank lines and put a comment before each. Error handling and a plain closing return belong to the step they end. If a comment could only repeat the next line, join that line to the step it serves.

- **What:** the purpose, in the problem's words, not the syntax's.
- **Why:** the reason, if reading the code would not reveal it. Look for lines a maintainer might tidy into a bug: a call that looks redundant, an error dropped deliberately.

Take reasons from the code, tests, docs, or `git blame`. If you find none, write only the what. Never guess.

- Weak: `Loop over the backups.`
- Better: `Delete all but the newest complete backups. Incomplete ones do not count as kept, or a run of failures would leave nothing to restore.`

A body that does one thing needs no step comment, unless it has a reason the code cannot show. Where a better name would do, rename instead.

### 3. Tests need reasons, not labels

Tests get step comments too. Tell what happens in the story, not `setup` or `verify`. Say why the data is what it is ("both photos share a timestamp, so time alone cannot order them").

### 4. Check sweeping words

Before writing or keeping `always`, `never`, `only`, or `every`, look for an exception in each branch, error path, zero value, cancellation, and interleaving. Narrow the claim to what the code enforces.

### 5. Leave out what goes stale unnoticed

Leave out what a search can answer: which functions call this one, counts, line numbers. Leave history and plans to the commit message.

Keep what a caller must do ("the caller holds the lock"), outside facts the code depends on, such as a provider's limit, and stable references, such as a decision's id.

### 6. Write plainly

Use full sentences in the present tense, except in short trailing comments. Use the code's own term every time: `fetch` does not become `pull`. Match the project's comment width.

## Procedure: comment pass

1. **Settle the scope:** what the user named, or the current change. If neither, ask.
2. **Read before writing:** each function, the code it calls, and its tests. Never infer a promise from a name.
3. **Fix what is there.** Delete comments that only repeat the code. When a comment and the code disagree, find out which is right. Correct the comment if the code is. If the code may be wrong, or you cannot tell, change neither and report it.
4. **Add what is missing,** riskiest code first: locks, money, retries, ordering, deletion.
5. **Change no code, names included.** Comments that tools read count as code: build tags, lint suppressions, type hints, expected output, license headers.
6. **Get a review** as below, and fix what it finds.
7. **Prove it.** Confirm that the diff changes only comments, docstrings, blank lines, and the formatter's alignment. Then run the project's checks.
8. **Report** untrue comments, code that looks wrong, and reasons you could not find.

## Procedure: comment review

No test catches an untrue comment. If you wrote the comments, hand the review to a fresh subagent or session, with the code and not your reasoning. Otherwise do it yourself. Change nothing.

1. For each comment, look for a counterexample: an input, state, error, cancellation, or interleaving that breaks what it says. Follow the calls it depends on.
2. Report each comment that is:
   - **untrue:** you have a counterexample. Say whether the comment or the code looks wrong.
   - **unsupported:** nothing in the code, tests, docs, or history backs its reason or promise.
   - **restating:** it only repeats the code.
3. List the contracts and steps that lack a comment.

## Anti-patterns

- Commenting every line, burying the ones that matter.
- Describing internals to make a promise sound precise.
