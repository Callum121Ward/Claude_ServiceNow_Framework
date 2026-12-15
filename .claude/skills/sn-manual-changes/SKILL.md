---
name: sn-manual-changes
description: Cross-cutting ServiceNow skill. Identifies, plans, gets approval for, performs, verifies and records every change an update set cannot capture (plugin or application activation, instance settings, reference data, role assignments and similar), in the Manual Change Register, so it can be repeated in other environments. Use whenever a needed action would not appear as an update record, and whenever a capture-gap check finds an uncaptured change.
---

# sn-manual-changes: record what update sets cannot carry

Follow `CLAUDE.md` hard rule 2 and section 5A. A **manual change** is any change an update set does
not capture, broadly defined. Everything an update set does not carry must still be repeatable.
The register (`templates/09-manual-change-register.md`) is how it becomes repeatable.

## When this applies
- **Plan:** you notice the solution needs something an update set cannot carry. List it in the plan
  with the exact action and target; approval of the plan approves what it names.
- **Build:** the capture-gap check finds a change with no update record.
- **Any time** the user asks for a change that is not captured.

## Steps
1. **Identify.** Decide whether the action would be captured. If you are unsure, treat it as a manual
   change and say so. Typical examples: plugin or application activation, Store installs, private or
   instance-specific properties, reference and master data, users, groups, memberships and role
   assignments, integration and identity configuration, scheduled job state.
2. **Plan the entry (status Planned), before acting.** In the register, record: title, category,
   why an update set cannot capture it, prerequisites, run order relative to the story's update
   sets, an exact repeatable runbook, expected duration and impact, whether it is reversible
   (say plainly if it is not), and how it will be verified.
3. **Ask for approval of that specific action and target.** State it in plain words, including
   anything long-running, irreversible, or with wide side effects (for example, a plugin adding many
   records and roles). Record who approved it, when, and what exactly was approved. One approval
   covers only what was named.
4. **Perform exactly what was approved.** If the real steps differ (an unexpected dialog, extra
   option, dependency), stop and ask. Where an option is optional (for example loading demo data),
   choose the more conservative setting unless told otherwise, and record the choice.
5. **Verify and record evidence.** Read the result back from the instance. Update the entry to Done
   (Dev) with the date, what was observed, and any side effects. Correct the runbook if the steps
   you actually took differ from the plan, so that it describes reality.
6. **Capture-gap check, in both directions.** Straight after every manual change, and for ordinary
   build actions at checkpoint 2 (`CLAUDE.md` section 5) or at once if a save behaves unexpectedly,
   compare what changed with the update records. Any change without an update record becomes a register entry
   (see "Capture-gap findings"). Never leave an uncaptured change unrecorded. Also check the other
   way: a change expected to stay out of update sets (for example a property marked private) can
   still be captured, in the wrong update set. Look up the record in the update records, count
   update records created since you began, and read back the neighbouring settings that the same
   save could have touched. Record anything unexpected as a side effect in the entry and report it.
   Do not remove or move such a record without the user's explicit request.
7. **Hand over.** Ensure the update set manifest lists every entry for the story with its run order,
   the as-built document links to the register, and the register is complete enough to be handed to
   a person who was not present.

## Rules
- Development instance only. Environments other than development are marked by humans.
- No secret values in the register or runbook. Record where a secret is held.
- Do not weaken security to make a manual change work.
- Entries are never deleted. Replace by marking Superseded.
- A manual change that proves reversible is still recorded, with its rollback steps.

## Do not
- Make a manual change first and record it afterwards from memory.
- Treat the user's approval of the story or the update set as approval of a manual change. Approval
  of a plan counts only for the manual changes the plan lists by action and target.
- Use a page that edits across scopes, or switch the current application, to make a manual change
  without the user's agreement. If a form is read-only because of scope, say so and ask.
- Describe a runbook as repeatable if you did not follow it yourself.