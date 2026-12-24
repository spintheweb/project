# Architectural proposals

Use this directory for exploratory architectural proposals that are not
approved decisions. Do not put an accepted decision here as a substitute for
an ADR, and do not implement a proposal as if it were approved.

## Proposal convention

- Create one Markdown file per substantial proposal:
  `proposal-<short-kebab-case-title>.md`.
- Begin with title, status (`Draft`, `Exploring`, `Ready for decision`,
  `Deferred`, `Withdrawn`, or `Decided`), owner/reviewer if known, and
  affected repositories.
- State the problem, goals and non-goals, verified facts with source links,
  constraints, assumptions, alternatives, trade-offs, risks, compatibility,
  validation ideas, and unresolved questions.
- Update the proposal as exploration progresses. Keep unknowns visible; do not
  convert an assumption into a fact without verification.
- When ready for a decision, create an ADR draft with status **Proposed** and
  link it here. A proposal's `Ready for decision` status is not approval.
- When the ADR is accepted or rejected, set the proposal status to `Decided`
  and link the ADR. The ADR is the durable decision record. Follow the
  [decision workflow](../decisions/README.md) for AI-assisted discussion
  closeout and human approval.
