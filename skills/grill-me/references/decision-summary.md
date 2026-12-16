# Design Consensus Summary Template

Use this structure when wrapping up a `grill-me` interview. Keep each section crisp and omit sections that do not apply.

```markdown
## Design Consensus Summary: <Topic / Feature Name>

### Goal
- <1–2 sentences describing the agreed objective and success criteria.>

### Non-Goals (Out of Scope)
- <Explicitly excluded items to prevent scope creep.>

### Key Decisions
| Area | Decision | Rationale / Trade-off |
| :--- | :--- | :--- |
| <e.g., Data Model> | <Chosen approach> | <Why this beat the alternatives> |
| <e.g., Error Handling> | <Chosen approach> | <Why this beat the alternatives> |

### Interfaces & Constraints
- <Agreed API/UI/CLI contracts, invariants, performance or security constraints.>

### Edge Cases & Failure Modes
- <Scenario> -> <Agreed behavior>

### Verification Plan
- <How correctness will be verified (unit/integration tests, checks, acceptance criteria).>

### Explicitly Deferred / Open Follow-ups
- <Items intentionally postponed, with any trigger condition for revisiting them.>

---
Does this match your understanding? Once you confirm, we can move on to planning or implementation.
```
