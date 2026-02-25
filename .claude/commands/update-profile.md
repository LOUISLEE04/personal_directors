## Update Profile: $ARGUMENTS

Update your personal profile with new information.

### Process
1. Read current `memory/profile.md`
2. Parse what the user wants to update from $ARGUMENTS
3. Update the appropriate section in profile.md
4. Show the user what changed (old → new)
5. Confirm the update

### Example Usage
```
/update-profile I started working at [company] last month
/update-profile just joined the UPEI badminton club
/update-profile I got my PGWP approved
/update-profile I'm now looking for a job in tech
/update-profile loneliness level is pretty high right now
/update-profile I moved to Charlottetown from Summerside
/update-profile I know React and Node.js now
/update-profile my main priority right now is finding a job
/update-profile I got permanent residency last week
/update-profile I'm in a relationship now
/update-profile I graduated in April
```

### Rules
- Never delete existing profile info — add or modify
- If something contradicts existing info, update it (this isn't an append-only log like decisions.md)
- Ask for confirmation before making major changes to goals or priorities
- If the user reveals something sensitive, handle it with respect and discretion
- Update the "Last updated" date at the bottom
