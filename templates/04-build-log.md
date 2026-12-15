# Build Log

| | |
|---|---|
| Story ID | <STORY-ID> |
| Instance | <development instance name> |
| Access method | SDK / API / Browser UI |
| Acting identity | <dedicated account, or "user's own signed-in session"> |
| Built by | Claude |
| Date | <YYYY-MM-DD> |

Increment: <1 / n>. One build log per story. Add a dated section for each later increment and never overwrite earlier entries. Record in "Changes made" which increment each change belongs to.

## 1. Checkpoint 1: pre-write checks (all must pass before the first change of a session or increment)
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
| # | Incr. | Time | Action | Method (UI / REST in browser session / SDK) | Table / type | Record name | sys_id | Scope | Update set | Verified by read-back |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | Yes / No |

## 3. Checkpoint 2: post-build checks (once, when the build is done)
| Check | Result | Evidence |
|---|---|---|
| Every changed record appears in the intended update set | Pass / Fail | |
| Nothing from this work landed in `Default` or another update set | Pass / Fail | |
| Update records not in this log, each classified (ours / known background noise / unexpected) | Pass / Fail | |
| Cross-scope dependencies identified | None / Listed below | |

Update records not in the log:
| Update record | Type | Classification | Decision (made at checkpoint 3, with the user) |
|---|---|---|---|

## 4. Unexpected events
<!-- Anything surprising: a different scope, a failed save, an existing record, a redirect. What was done about it, and who was told. -->

## 5. Temporary and test records
<!-- Everything created for testing, so a human can find and remove it. -->
| Record | Table | sys_id | Marked as test? | To be removed by |
|---|---|---|---|---|

## 6. Not done / not verified
-