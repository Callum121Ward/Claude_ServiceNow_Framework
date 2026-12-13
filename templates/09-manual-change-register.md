# Manual Change Register

| | |
|---|---|
| Story ID | <STORY-ID> |
| Instance where changes were made | <development instance name> |
| Maintained by | Claude, reviewed by <human> |
| Last updated | <YYYY-MM-DD> |

<!--
A manual change is ANY change to an instance that an update set does not capture (CLAUDE.md section 5A).
Examples: plugin or application activation, Store installs, instance settings and private properties,
reference or master data, users, groups and role assignments, integration and identity configuration,
scheduled job state, anything not recorded as an update record.

Rules:
- Write each entry as Planned BEFORE the change. Get the user's approval of that specific action.
- Update it to Done, with evidence, AFTER the change.
- Never delete an entry. If it is replaced, mark it Superseded and say by what.
- The runbook must let a person repeat the change in another environment without Claude.
- Never record secret values. Record where a secret is held, not what it is.
-->

## 1. Summary
| ID | Title | Category | Run order vs update sets | Reversible? | Dev | Env 2 | Env 3 |
|---|---|---|---|---|---|---|---|
| MC-001 | | | Before / After <update set> / Independent | Yes / No | Planned / Done | | |

Environment columns hold: blank (not started), Done, N/A. Only a human marks environments other than the development instance.

## 2. Entries

### MC-001: <title>
- **Status:** Planned / Approved / Done (Dev) / Superseded by MC-<n>
- **Category:** Plugin or application activation / Store install / Property or setting / Data / Role or access / Integration or instance configuration / Other
- **Why an update set cannot capture it:**
- **Planned on:** <date>
- **Approved by:** <name>, <date>. **What exactly was approved** (action and target, in the approver's words or a faithful summary):
- **Prerequisites** (other entries, update sets that must be applied first, licences, access needed):
- **Run order:** Before / After <update set name>, or Independent. Reason:
- **Runbook** (numbered, exact, repeatable by someone who was not here; include menu paths, record names, values, and options chosen or deliberately left unchecked):
  1.
  2.
- **Expected duration and impact** (long-running, restart, outage, notifications):
- **Reversible:** Yes, by <how> / No. If No, say so plainly.
- **Verification** (how to prove it worked, and the expected result; use a read-back query or a visible check):
- **Evidence of execution on the development instance** (date, who or what performed it, what was observed):
- **Side effects observed:**
- **Secrets:** <where any secret is held, never the value>

#### Environment status
| Environment | Performed by | Date | Verified by | Notes |
|---|---|---|---|---|
| Development | | | | |
| <Environment 2> | | | | |
| <Environment 3> | | | | |

## 3. Capture-gap findings
<!-- Changes discovered during the build that an update set did not capture, and the entry created for each. -->
| Found during | What changed | Entry created |
|---|---|---|
