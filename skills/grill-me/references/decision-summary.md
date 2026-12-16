# Plain Decision Summary Template

Use this format to wrap up a `grill-me` conversation. Keep every line short, concrete, and easy to scan. Drop any section that doesn't apply.

```markdown
## Summary: <Topic / Feature Name>

### What We're Building
- <1–2 plain sentences on the goal and what "done" looks like.>

### What We're Skipping for Now
- <Things we agreed are out of scope so we don't overbuild.>

### Decisions We Agreed On
| Topic | What We Chose | Why |
| :--- | :--- | :--- |
| <e.g., Duplicate clicks> | <Ignore the second click> | <Avoids creating duplicate orders> |
| <e.g., Failed requests> | <Show a retry button> | <Simple and transparent for users> |

### Key Rules & Limits
- <Important behavior, formats, permissions, or constraints we agreed on.>

### Weird Cases & Errors
- When <scenario happens> -> <agreed behavior>

### How We'll Check It Works
- <Tests or checks we'll run before calling it done.>

### Saved for Later
- <Open items intentionally postponed, and when to revisit them.>

---
Does this match what you have in mind? Once you give the green light, we can move on to planning or coding.
```
