# Update Set Manifest

| | |
|---|---|
| Update set name | `<STORY-ID> - <short title> [<scope>]` |
| Application scope | <scope name and technical name> |
| Story ID | <STORY-ID> |
| State when exported | In progress / Complete (usually Complete: the platform's Export to XML link needs it) |
| Source instance | <development instance name> |
| Prepared by | Claude, reviewed by <human> |
| Date | <YYYY-MM-DD> |

## 1. Purpose
<!-- One or two sentences. -->

## 2. Contents
<!-- Taken from the update records on the instance, not from memory. -->
| # | Type | Name | Action (insert / update / delete) | Target table |
|---|---|---|---|---|
| 1 | | | | |

Total update records: <n>

Increments included: <1, 2, ...>

## 2A. Background noise and stray entries (checkpoint 3 decisions)
<!-- Every entry in the set that is not ours, with the decision made with the user. Removing an entry from the set is only done at the user's explicit request for that entry. -->
| Update record | Type | Decision (leave in / exclude / removed at user's request) | Decided by, when |
|---|---|---|---|
| None | | | |

## 3. Verification against the plan
- [ ] Every item in the build log appears above.
- [ ] No item above is missing from the build log.
- [ ] All items belong to the stated application scope.
- [ ] No item is an unintended change to an out-of-the-box record.
- [ ] No test data, credentials, or instance-specific values are included.

## 4. Dependencies
- Required plugins or applications:
- Required records that must already exist on the target:
- Other update sets that must be applied first:
- Cross-scope references:

## 5. Companion update sets
<!-- One update set captures one scope. List any others belonging to the same story. -->
| Update set | Scope | Purpose |
|---|---|---|

## 6. Manual changes and post-deployment steps
<!-- List every Manual Change Register entry for this story that must be performed when this update set is applied elsewhere. Link to the register; do not copy the runbook here. -->
| ID | Title | Run order (before / after this update set) | Reversible? | Register link |
|---|---|---|---|---|
| MC-001 | | | | |

Other post-deployment steps not in the register: <none / list>

## 7. Back-out steps
<!-- How to undo this change on a target instance. Be specific about order. -->

## 8. Known limitations