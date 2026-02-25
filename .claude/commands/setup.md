## Setup: First-Run Profile Builder

Welcome to your PEI Board of Directors! Before your advisors can give you personalised advice, they need to know who you are.

This command runs a short interview to build your profile. It takes about 5 minutes and makes every piece of advice you get far more useful.

### Process

1. Check `memory/profile.md` — if it already has real content (not just the template), confirm with the user before overwriting
2. Run the interview below using AskUserQuestion
3. After all answers are collected, write a filled-out `memory/profile.md`
4. Confirm what was saved and explain what to do next

---

### The Interview

Run these questions using AskUserQuestion. Ask all 4 rounds in sequence — wait for each answer before proceeding.

**Round 1: Who are you?**

Questions to ask (use AskUserQuestion):
- "What's your name? And how long have you been in PEI?" → [open text]
- "What brings you to PEI?" → Student at UPEI / Student at Holland College / Working in PEI / New immigrant/newcomer / Long-time PEI resident / Other
- "How old are you, roughly?" → Under 20 / 20-25 / 26-30 / 31-40 / 40+ / Prefer not to say

**Round 2: What's your career situation?**

Questions to ask (use AskUserQuestion):
- "What's your field or industry?" → Tech / Computer Science / Business / Healthcare / Trades & Construction / Hospitality & Tourism / Education / Government / Creative/Arts / Other
- "What are you hoping to do career-wise in the next 1-2 years?" → Find a job in PEI / Get an internship or co-op / Start a business / Change careers / Stay in Canada (immigration goal) / Still figuring it out / Other
- "Are you an international student or newcomer to Canada?" → Yes, international student on a study permit / Yes, other immigration status / No, I'm a Canadian citizen or PR / Prefer not to say

**Round 3: Social life & personality**

Questions to ask (use AskUserQuestion):
- "What's your social situation right now?" → Just moved here, starting from scratch / Have some connections, want more / Decent social life, want to improve specific areas / Generally happy socially
- "What social area do you most want help with?" → Making new friends / Dating and relationships / Building community / Dealing with loneliness / Work/school social dynamics / Not a priority right now
- "How would you describe yourself socially?" → Introvert (prefer small groups, quiet settings) / Extrovert (love meeting people, social energy) / Ambivert (somewhere in between) / Depends on the situation

**Round 4: What matters most to you right now?**

Questions to ask (use AskUserQuestion):
- "Rank what you want help with most (pick your top priority):" → Social life and relationships / Career and job hunting / Personal growth and confidence / Navigating PEI life / Health and wellness / Figuring out immigration/staying in Canada
- "Is there anything specific going on that you'd like your advisors to know about? Any context that would help them give better advice?" → [open text — optional, they can skip]

---

### After Collecting All Answers

Write `memory/profile.md` with the following structure:

```markdown
# My Profile

> Update anytime with: /update-profile [new info]

## Basic Info
- **Name:** [from answer]
- **Time in PEI:** [from answer]
- **Age Range:** [from answer]
- **Reason for being in PEI:** [student/worker/resident/newcomer]

## Academic / Career Status
- **Field/Industry:** [from answer]
- **Career Stage:** [student/early career/mid-career/career changer]
- **Immigration Status:** [from answer — international student / Canadian citizen/PR / other]
- **Career Goal (1-2 years):** [from answer]

## Social Life
- **Current social situation:** [from answer]
- **Social personality:** [introvert/extrovert/ambivert]
- **Main social focus:** [from answer]

## Priorities
- **Top priority:** [from answer]
- **Secondary priorities:** [inferred from other answers]

## Additional Context
[From the free-text field in Round 4, if provided]

## What I Want Help With Most
- [1] [Top priority from answer]
- [2] [Second priority — inferred]
- [3] [Third priority — inferred]
- [4] [Fourth — inferred]
- [5] [Fifth — inferred]

---
*Last updated: [today's date]*
*Set up via /setup*
```

---

### After Writing the Profile

Tell the user:

1. What was saved (brief summary of their profile)
2. That their advisors will reference this profile in every piece of advice
3. They can update it anytime with `/update-profile [info]`
4. Suggested first command based on their top priority:
   - Social → `/research [their main social challenge]`
   - Career → `/research [their main career goal]`
   - PEI Life → `/research things to do in PEI for [their interests]`
   - Health → `/quick-research [health topic]`
   - Immigration → `/research PGWP and immigration pathways for [their situation]`

### Quick Start Suggestions

After setup, suggest:
```
# Try these based on your situation:
/research [first thing based on their priority]
/quick-research [a simpler follow-up question]
/review  # See your life dashboard any time
```
