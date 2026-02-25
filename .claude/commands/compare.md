## Compare: $ARGUMENTS

Compare two or more options head-to-head to help make a decision.

### Process
1. Read `memory/profile.md`
2. Parse which options to compare from $ARGUMENTS
3. Check if any of these have been researched before in `research/`
4. If they haven't been researched, do quick research on each (spawn relevant agents)
5. Build the comparison based on what matters most to this person

### Output a Comparison

```markdown
# Head-to-Head: [Option A] vs [Option B]

## Quick Answer
**Go with [winner]** — [one sentence why]

| Factor | [Option A] | [Option B] | Winner |
|--------|-----------|-----------|--------|
| [Factor relevant to their situation] | [detail] | [detail] | [which] |
| [Factor 2] | [detail] | [detail] | [which] |
| [Factor 3] | [detail] | [detail] | [which] |
| [Factor 4] | [detail] | [detail] | [which] |
| [Factor 5] | [detail] | [detail] | [which] |
| **Overall** | | | **[winner]** |

## [Option A] Wins If...
[Scenario where A is the better choice for this specific person]

## [Option B] Wins If...
[Scenario where B is the better choice]

## The Verdict
[Clear recommendation with reasoning, referencing the user's specific profile and priorities.
Not "both are good" — PICK ONE.]

## If You Go With [Winner]
### This Week
1. [action]
2. [action]

### This Month
1. [action]
2. [action]
```

### Example Usage
```
/compare Bumble vs Hinge
/compare staying in PEI vs moving to Halifax after graduation
/compare gym membership vs home workout setup
/compare UPEI vs Holland College for [program]
/compare AIP vs PEI PNP immigration pathways
/compare remote work vs in-office job in Charlottetown
/compare freelancing vs full-time employment in PEI
```
