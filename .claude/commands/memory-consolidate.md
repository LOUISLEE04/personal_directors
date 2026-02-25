## Memory Consolidation

Run this periodically (weekly recommended) to keep memory files clean and useful.

### Process

#### 1. Research Log Cleanup (`memory/research-log.md`)
- Read the entire file
- Entries older than 30 days: compress to 1-2 lines each (just topic, category, verdict, date)
- Entries in last 30 days: keep detailed
- Remove any duplicate entries
- Ensure total file stays under 3000 words
- If over 3000 words after compression, archive oldest entries to `memory/archive/research-log-archive.md`

#### 2. Profile Enrichment (`memory/profile.md`)
- Read through recent research log and decisions
- Infer any new permanent facts about the user:
  - New skills, courses, or certifications
  - Life changes (joined clubs, started dating, new job, moved, etc.)
  - Career progress (internship, job offer, new skills)
  - Immigration status changes
  - Changed priorities or goals
- Add to profile.md under appropriate sections
- DO NOT remove existing profile info unless clearly outdated

#### 3. Open Questions Review (`memory/open-questions.md`)
- Read through all open questions
- Check if any were answered in recent research (cross-reference research-log.md)
- Mark answered questions as resolved with date and brief answer
- Move resolved questions to bottom under "## Resolved" section
- Highlight any questions that have been open for >2 weeks (might need dedicated research)

#### 4. Decisions Audit (`memory/decisions.md`)
- This file is append-only, never delete
- But add a "## Summary" section at the top with the latest state:
  - Active commitments and plans
  - Decisions made (and any that need revisiting)
  - Pending decisions

#### 5. Report to User
After consolidation, briefly tell the user:
- How many advisory topics are in the log
- Any open questions that need attention
- Any patterns noticed (e.g., "You've asked about career 3 times in 2 weeks — maybe time for a /deep-dive")
- Memory health status (file sizes, any issues)
- Top suggestion: what to research or act on next
