# Test Plan and Results

| | |
|---|---|
| Story ID | <STORY-ID> |
| Scope under test | <scope> |
| Test suite (if an automated test is built) | <suite name, or "none"> |
| Instance | <development instance name> |
| Prepared by | Claude |
| Date | <YYYY-MM-DD> |

## 1. Approach
<!-- Manual first. Which paths are run by hand, and whether the happy path also earns an automated test (ATF), with the reason. An automated test is worth building where it guards something we built and will be re-run; not to re-prove standard platform behaviour. -->

### Paths and method
<!-- One row per path. Do not list behaviour the design does not define: put it in section 8 as a limitation or decision. -->
| ID | Path | Method (manual / automated happy path) | Criteria covered |
|---|---|---|---|
| P1 | Happy path | Manual walk-through, then automated if worthwhile | |
| P2 | | Manual | |

## 2. Observations from the hand-run walk-through
<!-- Written before any automated test is built. The automated test is built from this table. Record what the platform really did, not what the configuration suggests. -->
| Observation | What was seen | Used by (test step or case) |
|---|---|---|
| Interface and form the user really meets (for example classic UI, Service Portal, Employee Center) | | |
| Records created: titles, numbers, which table | | |
| Fields left empty that a test might query | | |
| Time taken by asynchronous steps (flows, approvals, generated tasks) | | |
| Gates and dialogs on the way (confirmation pages, comments required on a rejection) | | |
| Anything the automated steps cannot do (becomes a manual case) | | |

## 3. Traceability to acceptance criteria
| Criterion | Test(s) | Type (manual / automated) |
|---|---|---|
| AC1 | | |

## 4. Test cases
| ID | Name | Steps (summary) | Role or user | Expected result | Positive / negative |
|---|---|---|---|---|---|
| T1 | | | | | |

### Test data
<!-- Data created by tests. Must be clearly fake and labelled as test data. State whether the automated test cleans up after itself. Manual runs leave records behind: list them in the build log and do not delete them. -->

## 5. Automated test (omit if none)
<!-- Step types chosen and why (matching the interface observed in section 2). How each step links to the run's own records (outputs of earlier steps) instead of matching text. Each "no records" check and the positive check paired with it. Timeouts and where each came from. Confirmation that every saved step was read back. -->

### Run history
| Run | Result | Cause of any failure | Change made (one per run) |
|---|---|---|---|
| 1 | | | |

## 6. Results
| ID | Result | Run date | Notes or failure detail |
|---|---|---|---|
| T1 | Pass / Fail / Did not run | | |

Summary: <n> passed, <n> failed, <n> did not run.

<!-- Report failures and tests that did not run plainly. Do not omit them. -->

## 7. Manual test report
<!-- Every non-happy path is run by hand by Claude after the build, once each. Note if impersonation was used (the signed-in user's session; it shows the logic works, not how a real login behaves). Include what the run did not change (for example counts before and after a blocked submission). List records left behind in the build log; do not delete them. -->
| ID | Path | Run as | What was done | What was seen | Pass / Fail / Did not run | Records left behind |
|---|---|---|---|---|---|---|
| P2 | | | | | | |

## 8. Coverage gaps and known limitations
<!-- What is not tested and the risk of that, including what impersonated or manual runs cannot show. -->

## 9. Where the tests live
- Update set containing the tests:
- Suite and test names on the instance:
