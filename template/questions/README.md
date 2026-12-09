# Open questions

Gaps in what is known, one file each, that a person or an agent can pick up. A question about what ought to be done does not belong here; it belongs in a shared problem.

## How it works

1. **Claim it.** Open a pull request that sets `status: claimed` and `claimed_by` in the question file.
2. **Do the work.** Findings go on the matching topic page; anything you read gets a source page.
3. **Close it.** Open a pull request with the findings and set `status: answered`, with links to what you added and a note on what is still open.

## What a question file holds

```markdown
---
status:        # open | claimed | answered
claimed_by:
opened:
topic:
---

# The question

**The question:**

**Why it matters:**

**What we have:**

**What would count as an answer:**
```

## Questions

| # | Question | Status |
|---|---|---|
