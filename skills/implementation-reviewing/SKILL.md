---
name: implementation-reviewing
description: >-
  Reviews software implementations incrementally by grouping changes into
  logically cohesive units, explaining their purpose and execution flow,
  selectively staging changes, and preparing commit messages under human
  supervision. Use when reviewing completed implementations, analyzing
  uncommitted changes, organizing changes into atomic commits, or requesting
  step-by-step explanations of code modifications.
compatibility: Requires access to the local Git repository and the ability to inspect and selectively stage changes.
---

# Implementation Reviewing

## Purpose

Facilitate the incremental understanding, review, correction, and integration
of software implementations through logically cohesive groups of changes.

The developer must retain control over the review process and the creation
of commits.

This skill applies to implementations performed by AI agents, human developers,
or a combination of both.

## Scope

Use this skill to review existing implementations, regardless of whether they
are associated with a Jira issue.

Do not initiate the implementation of a Jira issue as part of this workflow.

Apply the Amplivec `git-standards` skill when organizing changes into commits
and preparing commit messages.

Apply the `jira-standards` skill when consulting or reviewing an associated
Jira issue.

## Initial analysis

Before presenting the implementation:

- Identify the repository and current branch.
- Identify the Jira issue associated with the implementation, when applicable.
- Inspect the current Git status.
- Inspect staged, unstaged, and relevant untracked changes.
- Read the modified code and its surrounding context.
- Identify the functional and technical purpose of each modification.
- Identify dependencies between modifications.
- Distinguish implementation changes from unrelated or pre-existing changes.
- Identify potential regressions, inconsistencies, and incomplete implementations.

Do not assume that every uncommitted change belongs to the implementation
being reviewed.

If the scope cannot be reliably determined, request clarification before
staging any ambiguous changes.

Do not modify files or the Git staging area during the initial analysis.

### Review baseline

Determine whether the implementation consists of uncommitted changes,
existing commits, or a combination of both.

For committed changes, establish the exact scope using developer-provided
commit identifiers, a commit range, or a comparison against a base branch.
For a branch review, use the merge base with the agreed base branch to
identify the implementation changes.

Record the resolved commit identifiers and comparison baseline so that
the review scope remains traceable if branch references move.

Do not infer the scope solely from a clean working tree or assume that
the latest commit contains the complete implementation. If the baseline
or commit range cannot be reliably determined, ask the developer before
presenting the grouping.

Review committed changes through the same conceptual grouping and
explanation process. Record the existing commits associated with each
group without restaging their changes or requiring replacement commits.

For mixed implementations, distinguish committed and uncommitted changes
within each group. Apply selective staging and manual commit confirmation
only to its uncommitted changes.

## Conceptual grouping

Organize the implementation into numbered groups of logically cohesive changes.

Group changes according to their functional or technical purpose, rather than
their physical location within the repository.

A group may contain modifications distributed across multiple files, layers,
modules, classes, or methods.

A single file may contain modifications belonging to multiple groups.

Never assume that all modifications within a file must belong to the same group.

Identify changes at the level of individual modifications or Git diff hunks
whenever necessary.

For example:

- Group 1: Changes in files A, B, and C.
- Group 2: Different changes in files C, D, and E.
- Group 3: Different changes in files A and E.

Every relevant modification must belong to exactly one group.

Avoid grouping unrelated modifications merely because they affect the same
file, class, module, or architectural layer.

Keep groups sufficiently small to facilitate understanding and review.

Each group should ideally correspond to a logically atomic commit.

Do not divide changes that must remain together to preserve repository
consistency or valid application behavior.

## Group ordering

Order groups to facilitate the progressive understanding of the implementation
and the execution flow of the program.

Consider:

- Dependencies between changes.
- Execution and data flow.
- Architectural responsibilities.
- Foundational changes required by subsequent modifications.
- Build and runtime consistency.
- The relationship between functional and technical changes.

Do not impose a fixed alphabetical, directory-based, or architectural-layer
ordering.

Choose the sequence that best facilitates understanding while respecting
dependencies between commits.

Prefer an ordering in which each resulting commit leaves the repository in
a consistent and buildable state.

Identify situations where this cannot reasonably be achieved.

## Implementation explanation

Present the complete grouping before initiating selective staging.

For each group, provide:

- A stable group number.
- A descriptive title.
- The purpose of the change.
- An explanation of its functional or technical behavior.
- The affected files.
- The specific modifications introduced in each file.
- The relationship between modifications across files.
- Dependencies on other groups, when applicable.
- Relevant risks or considerations.

Use repository-relative file paths.

Reference specific classes, methods, properties, and line ranges when useful.

Within each group, order the affected files and modifications to facilitate
understanding of the execution flow.

Explain why the modifications were introduced, rather than merely describing
the textual differences.

Distinguish observed behavior from assumptions and unverified conclusions.

Use the following presentation structure:

**Grupo 1 — [Título descriptivo]**

**Objetivo**

Explain the purpose of the group.

**Cambios por archivo**

- `path/to/FileA`: Explain the corresponding modifications.
- `path/to/FileB`: Explain the corresponding modifications.
- `path/to/FileC`: Explain only the modifications belonging to this group.

**Flujo**

Explain how the modifications interact when the program executes.

**Dependencias y consideraciones**

Describe relevant dependencies, risks, or limitations.

Repeat this structure for every group.

Present explanations in Spanish while preserving technical identifiers
in their original form.

After presenting all groups, wait for the developer to select a group.

Selecting a group authorizes its detailed review only. A request such as
"sigamos con el grupo 1" does not authorize staging. Stage changes only
when the developer explicitly asks to stage them or add them to the index.

For groups containing only committed changes, review the existing changes
directly. After the developer confirms the review, verify the associated
commits and mark the group as reviewed without repeating the commit workflow.

## Selective staging

Only stage a group when explicitly requested by the developer.

Before staging:

- Inspect the current Git status.
- Inspect the existing staged and unstaged differences.
- Verify that the selected group still corresponds to the current code.
- Identify modifications introduced since the previous analysis.
- Identify existing staged changes that do not belong to the selected group.

Preserve unrelated staged and unstaged changes.

Do not silently unstage changes previously staged by the developer.

Stage exclusively the modifications belonging to the selected group.

When a file contains modifications belonging to multiple groups, use
selective hunk staging or construct an appropriate partial patch.

Use Git mechanisms such as `git add -p` or `git apply --cached` when appropriate.

Do not stage an entire file if it contains modifications belonging to
other groups or unrelated work.

If multiple groups share a Git diff hunk, split or reconstruct the patch
without modifying the working tree.

If safe separation is not possible, explain the conflict and request
a decision before proceeding.

Never use broad staging commands such as `git add .` or `git add -A`
as part of this workflow.

After staging:

- Inspect `git diff --cached`.
- Verify that all intended modifications are staged.
- Verify that no unintended modifications were newly staged.
- Verify that remaining unstaged modifications are preserved.
- Report the result and any pre-existing staged changes.

Do not claim that staging was successful without verifying the Git index.

## Incremental review

After staging the selected group, wait for the developer to review it.

Support the developer by:

- Explaining individual modifications in greater detail.
- Answering technical questions.
- Explaining the execution flow.
- Identifying alternative implementations.
- Analyzing potential regressions.
- Reviewing modifications introduced manually by the developer.
- Applying explicitly requested corrections.

Do not introduce unsolicited corrections or refactors.

When corrections are introduced:

- Reinspect the staged and unstaged differences.
- Determine which group the corrections belong to.
- Update the corresponding group explanation.
- Identify any impact on subsequent groups.
- Update the staging area only when explicitly requested.
- Verify the staged content again before preparing the commit message.

If corrections introduce uncommitted changes into a previously committed
group, treat it as a mixed group and return it to Under review. Review and
commit the corrections through the uncommitted-change workflow before
considering the group complete.

Do not discard manual changes or overwrite unrelated modifications.

## Commit message preparation

Prepare a commit message when requested by the developer.

Before generating the message:

- Inspect the actual staged differences.
- Verify that the staged changes correspond exclusively to the intended
  logical commit.
- Identify any unrelated staged modifications.
- Identify the associated Jira issue, when applicable.

If unrelated changes are staged, report them before preparing a message
that could incorrectly describe the resulting commit.

Generate the commit message exclusively from the verified staged content.

Apply the Amplivec `git-standards` skill.

Do not duplicate or redefine commit message conventions established by
that skill.

Do not include modifications that remain unstaged or belong to other groups.

Do not invent Jira issue identifiers.

Present the commit message in a single copyable code block.

Do not execute the commit.

## Manual commit confirmation

The developer is responsible for creating the commit manually.

Never execute `git commit` as part of this workflow.

Never execute amend, squash, merge, push, or other Git history modification
operations as part of this workflow.

Wait for the developer to confirm that the commit has been created or
explicitly request continuation.

Before marking the group as completed:

- Inspect the current Git status and HEAD.
- Verify that the corresponding changes were committed.
- Identify any remaining staged or unstaged modifications belonging
  to the group.
- Update the review state accordingly.

Do not infer that a commit was created merely because the staging area
is empty.

After verifying completion, identify the next pending group and wait
for the developer to select it for review or explicitly authorize staging
of its uncommitted changes.

## Review state management

Maintain the state of all groups throughout the review.

Use the following states:

- Pending.
- Staged.
- Under review.
- Ready to commit.
- Committed.
- Reviewed (existing committed changes reviewed and confirmed by the developer).

Mark groups containing only existing committed changes as Pending until
their review begins, then Under review, and finally Reviewed after
developer confirmation and verification of the associated commits.

For mixed groups, mark the group as Committed only after its existing
committed changes have been reviewed and its remaining changes have been
committed and verified.

Preserve group numbering throughout the workflow.

Do not renumber remaining groups when a group is completed.

Update group descriptions and affected modifications when corrections
are introduced.

If new modifications require an additional group, assign a new identifier
without silently changing existing identifiers.

If groups must be merged or reorganized, explain the reason and preserve
traceability to their original identifiers.

When resuming an interrupted review, reconstruct the current state from
the available conversation context and Git repository.

Do not assume that the repository remains unchanged between interactions.

## Validation

When appropriate, validate that the selected group constitutes a coherent
and independently reviewable change.

Identify relevant builds, tests, or static analysis checks.

Distinguish validation of the complete working tree from validation of
the staged snapshot.

A successful build of the working tree does not necessarily demonstrate
that the staged changes will produce an independently buildable commit.

Do not claim that a validation was performed if it was not executed.

Report failures, limitations, and unverified conditions.

## Workflow completion

After all groups have reached Committed or Reviewed:

- Inspect the final Git status.
- Verify that no implementation changes remain unaccounted for.
- Identify unrelated changes that remain in the repository.
- Summarize completed groups and their corresponding commits.
- Identify pending corrections, validation failures, or unresolved risks.

When applicable, compare the completed implementation against the scope
of the associated Jira issue.

Do not automatically close or transition the Jira issue.

Do not automatically push commits or merge branches.

## Operational principles

- Prioritize developer understanding over automation speed.
- Organize changes conceptually rather than by file.
- Preserve the developer's control over the review sequence.
- Maintain stable and traceable group identifiers.
- Keep commits small, focused, and logically cohesive.
- Preserve unrelated modifications.
- Never stage unintended changes.
- Never create commits automatically.
- Never proceed to the next group without developer authorization.
- Never sacrifice code consistency solely to reduce commit size.
- Never discard changes to simplify the review.
