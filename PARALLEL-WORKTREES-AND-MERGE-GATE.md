# Parallel worktrees and merge gate

Disclosure: A paid kit is being validated; it does not exist yet. Nothing is for sale, and no waitlist or email collection is offered.

## Decide whether parallel work earns its cost

Parallel writers help when tasks have clear boundaries and each result can be checked independently. They add coordination, setup, review, and integration costs. Two agents changing the same shared component can finish their drafts quickly while making the final merge slower. Start with one writer unless independent tasks justify the overhead. More branches do not automatically produce more useful work.

Before dispatch, check:

- [ ] Each task has an owner, acceptance check, and allowed paths.
- [ ] Dependencies and shared interfaces are written down.
- [ ] Available quota covers both implementation and integration.
- [ ] A coordinator can review the combined behavior.
- [ ] A sequential fallback fits the remaining budget.

## Assign one worktree and branch per writer

Give every writer an isolated worktree and a unique branch. Record the starting commit, branch, worktree location placeholder, task identifier, and scope in the ledger. Confirm the worktree is clean before work starts. Never point two active writers at the same working directory, even if their prompts describe different files.

A branch isolates committed history; a separate worktree also isolates working files. Neither isolates shared databases, background servers, generated caches outside that directory, or external services. Assign separate local resources when necessary and document any resource that cannot be isolated.

| Task | Writer | Branch | Owned scope | Base |
| --- | --- | --- | --- | --- |
| Form validation | Writer A | task/form-checks | Form module and its checks | {{BASE_COMMIT}} |
| Help text | Writer B | task/help-copy | Help document only | {{BASE_COMMIT}} |

The table is a fictional assignment, not evidence of completed work. Shared configuration belongs to one designated owner. Other writers request changes through that owner instead of silently expanding their scope.

## Keep the base and synchronization explicit

Record a full base commit identifier, not merely a branch name that can move. Pin interface assumptions before implementation. If integration changes those assumptions, pause affected tasks and update their briefs.

At a synchronization checkpoint:

- [ ] Save or commit the writer's work and inspect the diff.
- [ ] Confirm the intended upstream revision with the coordinator.
- [ ] Update only the writer's branch using the agreed merge or rebase method.
- [ ] Rerun checks affected by the new base.
- [ ] Update the ledger and handoff manifest.

Rebase rewrites commit history. Do not rebase a branch another writer is using without agreement. Never resolve an unexpected dirty worktree with a blind reset or discard operation.

## Review before merging

The coordinator reviews each branch for scope, functional evidence, sensitive content, and dependencies. Passing isolated checks is necessary but does not prove combined correctness. Integrate accepted branches in an explicit order, then run checks covering their interaction. Keep the target revision and test evidence in the merge record.

- [ ] Diff matches ownership and acceptance criteria.
- [ ] Required checks ran against the reviewed revision.
- [ ] No unresolved review findings remain.
- [ ] Integration checks pass on the combined revision.
- [ ] The designated merger approves the final change.

## Conflicts, cleanup, and abort criteria

When a conflict appears, stop affected writers. Assign one resolver who understands both intended behaviors. Read both changes and their requirements; choosing one entire side is not a substitute for resolution. Recheck the affected behavior and obtain review of the resolved diff.

Abort parallel work when ownership repeatedly overlaps, shared dependencies keep changing, evidence cannot identify the tested revision, or review costs exceed the remaining budget. Preserve useful work in a manifest and continue sequentially.

After acceptance, verify that no process still uses each worktree. Confirm commits and remaining untracked files are accounted for before removing the worktree or branch. Cleanup should be an explicit, reviewable action. A failed check or merge conflict is a reason to investigate, not permission to erase another writer's work.
