# Fast lane and heavy lane

Disclosure: A paid kit is being validated; it does not exist yet. Nothing is for sale, and no waitlist or email collection is offered.

## Choose by consequences

Two lanes keep coordination proportional to risk. Fast work removes ceremony from bounded tasks. Heavy work preserves controls when mistakes affect shared systems, other people, or difficult recovery. Lane choice is independent of model size and document length. A capable model does not make a public change reversible.

Token savings can come from avoiding re-reads, wrong-fit routing, duplicate runs, and courtesy loops. No percentage is guaranteed. Record the lane in `templates/lane-decision.md`, then load relevant instructions rather than every guide.

| Situation | Lane | Reason |
|---|---|---|
| Small internal single-file wording fix with known narrow test and rollback | Fast | One agent, reversible, all fast criteria required |
| Long isolated internal single-file document edit | Fast | All fast criteria required; length alone does not increase blast radius |
| One-line firewall or mail configuration change | Heavy | Connectivity, delivery, and security consequences |
| One-line public page or repository change | Heavy | Public exposure requires review |
| Several agents implementing an integrated feature | Heavy | Ownership and integration risks |
| Production, security-sensitive, or irreversible action | Heavy | Consequences exceed the edited file |

All fast conditions must hold. Unknown consequences require a read-only investigation or heavy classification, not an optimistic assumption.

## Fast lane checklist

- [ ] One agent, one file; no concurrent writer overlaps its scope.
- [ ] No config/auth/secret changes.
- [ ] Behavior is small, scope is tight, and rollback is understood.
- [ ] No production/public surface, security-sensitive effect, or irreversible action.
- [ ] Relevant rules, acceptance criteria, budget, and boundaries are known.
- [ ] A task ledger entry records owner, scope, lane, status, and evidence location.
- [ ] A narrow test or document read-back is known before starting and checks actual acceptance criteria.
- [ ] One delta report records results, evidence, limitations, and remaining work.

Skip plan review, a separate worktree, a handoff manifest, and line-diff feedback. Keep a brief goal and boundaries. A simple ownership check suffices with one writer; reduced ceremony never permits overwriting another worker's changes. See `TASK-LEDGER-AND-RECOVERY.md` for ledger and recovery details.

For internal prose, check required sections, placeholder consistency, and private identifiers. Do not invent a software test for prose. Report checks actually executed separately from proposed checks.

## Heavy lane checklist

- [ ] Confirm the writer lock and non-overlapping ownership before editing.
- [ ] Use an isolated worktree and a merge gate; inspect the integrated result.
- [ ] Keep a handoff manifest with changes, assumptions, evidence, and recovery instructions.
- [ ] Use line-specific feedback for observed defects.
- [ ] Audit intended public content and metadata before public action.
- [ ] Perform desktop and mobile visual QA for UI changes.
- [ ] Record approvals, rollback limits, budget reserve, and stop conditions.

Use `PARALLEL-WORKTREES-AND-MERGE-GATE.md`, `templates/handoff-manifest.md`, and `REVIEW-FEEDBACK-AND-UI-DEFECTS.md` for existing procedures. See `DESIGN-HANDOFF.md` when design intent needs transfer. Record visual QA as not applicable with a reason for non-UI work. Record public audit as not applicable only after establishing that no public output is involved. Lane selection never grants publication, spending, or production authority.

## Escalation triggers

Automatically escalate to heavy lane at any trigger: a second file, a second agent, config/auth/secret touched, the narrow test fails twice, or work becomes public/production-bound. Stop fast-lane edits at the trigger and apply heavy controls before continuing. Also stop for sensitive data, another writer's files, irreversible effects, or uncertain rollback. Preserve the diff, record the new risk and evidence in the ledger, and notify the coordinator. Resume only under a revised brief with heavy controls and required approvals established. Do not perform the risky action before escalating.

## Downgrade rules

The coordinator may downgrade before remaining work begins only when evidence shows every fast condition holds. An internal draft can be fast only when not already public-bound and every fast criterion holds. Public-bound drafting and release remain heavy. Record decision owner, reason, remaining scope, and retained checks. Deadline pressure or tokens already spent do not justify downgrade.

## Failure modes

File count conceals blast radius; one configuration edit can affect many users. Worktrees isolate files, not live services or external tools. A fast label can outlive its safe scope, so recheck at boundary changes. Heavy paperwork can consume context without improving checks; keep required controls focused and explain inapplicable checks. Neither lane supports an unverified completion claim.
