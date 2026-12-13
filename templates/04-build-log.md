# Build Log

| | |
|---|---|
| Story ID | <STORY-ID> |
| Instance | <development instance name> |
| Access method | SDK / API / Browser UI |
| Acting identity | <dedicated account, or "user's own signed-in session"> |
| Built by | Claude |
| Date | <YYYY-MM-DD> |

## 1. Pre-write checks (all must pass before the first change)
| Check | Result | Evidence (what was read back) |
|---|---|---|
| Current application scope read back and matches the agreed scope | Pass / Fail | |
| Current update set read back | Pass / Fail | |
| Update set is not `Default` | Pass / Fail | |
| Update set state is In progress | Pass / Fail | |
| Update set application matches the working scope | Pass / Fail | |
| Update set name follows the convention | Pass / Fail | |
| User confirmed scope and update set in this session | Yes / No | <who, when> |

## 2. Changes made, in order
| # | Time | Action | Table / type | Record name | sys_id | Scope | Update set | Verified by read-back |
|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | Yes / No |

## 3. Post-build checks
| Check | Result | Evidence |
|---|---|---|
| Every changed record appears in the intended update set | Pass / Fail | |
| Nothing from this work landed in `Default` or another update set | Pass / Fail | |
| Cross-scope dependencies identified | None / Listed below | |

## 4. Unexpected events
<!-- Anything surprising: a different scope, a failed save, an existing record, a redirect. What was done about it, and who was told. -->

## 5. Temporary and test records
<!-- Everything created for testing, so a human can find and remove it. -->
| Record | Table | sys_id | Marked as test? | To be removed by |
|---|---|---|---|---|

## 6. Not done / not verified
-
