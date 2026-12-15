---
name: sn-test
description: Tests a completed build against its acceptance criteria. Starts with hand-run checks that record what the platform really does, then builds an automated test (ATF) for the happy path only where it adds value, runs the remaining paths by hand, and reports results truthfully including failures and tests that did not run. Part of the build and test module; use after the build and post-build checks (checkpoint 2), and again after any rework.
---

# sn-test: test against the acceptance criteria

Follow `CLAUDE.md` section 8. Testing covers manual checks and, where worthwhile, the Automated Test
Framework (ATF). Anything you create on the instance for testing (tests, steps, suites) is a change:
it follows the same scope and update set rules (`sn-scope-updateset`) as any build.

The order matters. **Manual first, automation second.** A hand-run check is cheap, shows what the
platform really does, and finds wrong assumptions in minutes. An automated test built on a wrong
assumption costs a failed run, and runs are usually started by a person, so each failure costs them
a round trip.

## Steps
1. **Plan** in `templates/06-test-plan-and-results.md`:
   - list every path: the success path, each validation block, each rejection or failure outcome,
     and each edge case the design actually defines;
   - do not plan a test for behaviour the design does not define (record it as a limitation or a
     decision for the user);
   - trace every acceptance criterion to at least one path;
   - include role cases (a user who should succeed and one who should not);
   - decide which paths are run by hand and whether the happy path also earns an automated test (step 4).
2. **Walk the happy path by hand, and write down what you observe.** Use the same kind of user and
   the same interface real users use. Record in the test plan's observations table, for each thing a
   test will later rely on:
   - what the platform produced (record titles and numbers, field values, state changes), which can
     differ from what the configuration suggests (for example a template label that is not applied
     to the record you expected);
   - which fields were left empty (so a query on them can never match);
   - how long asynchronous steps took (flows, approvals, generated tasks);
   - gates and dialogs on the way (confirmation pages, comments required on a rejection);
   - which interface and form the user really meets.
   Stop short of the final submit unless the plan says to run it, and then run it once as labelled
   test data. This is the rehearsal that the automated test is built from.
3. **Run every other path by hand, once each.** Re-read the application and update set before and
   after. Label what each run creates as test data, list it, and do not delete it. Record what you
   did, what you saw, and pass, fail or did not run. If you used impersonation, say it was in the
   signed-in user's session, and that it shows the logic works, not how a real login behaves.
   Check what the run did not change as well as what it did (for example that a blocked submission
   created nothing, by comparing counts before and after).
4. **Decide whether to automate, and keep it to the happy path.** Automate where the test guards
   something we built (fields, rules, flows, scripts) and will be re-run; do not spend a long test
   re-proving standard platform behaviour. One automated test per feature, for the main success path
   only.
   - Confirm ATF is available and enabled. Enabling test execution is a manual change
     (`sn-manual-changes`): if the plan did not name it, do not enable it without asking, and rely on
     the manual checks meanwhile. After enabling it, read back the neighbouring ATF properties and
     the update records: a save of one property has been seen to change another and to be captured
     in an unintended update set.
   - Re-run the scope and update set pre-write checks. Tests live in the same update set as the
     change, or in a clearly named companion update set in the same scope, as named in the plan.
   - Choose step types to match what you observed in step 2: for example classic and Service Portal
     catalog steps are different step types, and one built for the wrong interface fails even though
     the item works.
5. **Build the automated test from your observations** (`sys_atf_test`, steps in `sys_atf_step`,
   grouped in a suite in `sys_atf_test_suite`).
   - Assert on what you observed, not on what the configuration says.
   - **Link to this run's own records.** Take the record from the step that created it (its output)
     and query by that record or its parent. Do not match on text such as a title, which breaks as
     soon as leftover test data from manual runs exists.
   - **Pair every "no records" check with a positive check** that the same kind of query can find a
     record, or otherwise show the negative check can fail. A negative check on a query that can
     never match passes for the wrong reason.
   - Set timeouts from the observed timing, with margin.
   - Use clearly fake, labelled test data. Prefer tests that clean up after themselves; list any
     residue.
   - If a step type proves wrong, add the right one and deactivate the wrong one, rather than
     deleting it, unless the user asks for a deletion.
   - **Read every saved step back** (its description and settings). A save through the interface
     can silently keep a different value, such as an empty condition that matches everything.
6. **Run the automated suite.** Where a person has to start the run, make sure everything that can
   be checked beforehand has been checked. After a failure, first look at the evidence read-only
   (results, step outputs, logs, the records involved) and form a theory you have checked. Then
   change one thing per run. Record the result of every test: pass, fail, or did not run.
7. **Report plainly.** A failing or non-running test is a finding, not an inconvenience. Do not
   weaken a test to make it pass. If a test is wrong, say so and ask before changing it.
8. **Record coverage gaps and their risk**, including what impersonated or manual runs cannot show.

## Review
Testing is part of the build and test module. Present the build log and the test results together.
Failures go to the user before packaging. Do not package a change with unexplained
failures without the user's decision.

## Do not
- Report "tests pass" unless they were run and passed. State the number run, passed, failed and
  not run.
- Build an automated test before the hand-run walk-through has been done and recorded.
- Create tests that depend on real personal or client data.