---
name: sn-atf
description: Plans, builds and runs Automated Test Framework (ATF) tests for a completed build, traced to acceptance criteria, and reports results truthfully including failures and tests that did not run. Part of the build and test phase; use after the build and post-build checks. Falls back to a manual test script where ATF is unsuitable.
---

# sn-atf: test against the acceptance criteria

Follow `CLAUDE.md` section 8. ATF tests are changes: they follow the same scope and update set rules
(`sn-scope-updateset`) as any build.

## Steps
1. Confirm ATF is available and enabled on the instance. Enabling test execution is a manual
   change (`sn-manual-changes`): if the plan did not name it, do not enable it without asking the
   user, and use the manual script meanwhile. After enabling it, read back the neighbouring ATF
   properties (for example scheduled execution) and the update records: a save of one property has
   been seen to change another and to be captured in an unintended update set.
2. Plan in `templates/06-atf-plan-and-results.md`:
   - trace every acceptance criterion to at least one test;
   - include negative cases and role cases (a user who should succeed and one who should not);
   - decide what ATF can and cannot cover, and give a manual script for the rest.
3. Re-run the scope and update set pre-write checks. Tests live in the same update set as the change,
   or in a clearly named companion update set in the same scope, as named in the plan.
4. Build the tests (`sys_atf_test`, steps in `sys_atf_step`, grouped in a suite in
   `sys_atf_test_suite`). Use the platform's own step types, for example service catalog steps for
   catalog items and flows, form and record steps for logic, and impersonation steps for roles.
5. Use only clearly fake, labelled test data. Prefer tests that clean up after themselves. List any
   residue.
6. Run the suite. Record the result of every test: pass, fail, or did not run.
7. Report plainly. A failing or non-running test is a finding, not an inconvenience. Do not
   weaken a test to make it pass. If a test is wrong, say so and ask before changing it.
8. Record coverage gaps and their risk.

## Review
Testing is part of the build and test phase. Present the build log and the test results together.
Failures go to the user before packaging. Do not package a change with unexplained
failures without the user's decision.

## Do not
- Report "tests pass" unless they were run and passed. State the number run, passed, failed and
  not run.
- Create tests that depend on real personal or client data.
