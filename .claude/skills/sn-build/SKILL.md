---
name: sn-build
description: Builds the approved plan on the development instance inside the confirmed scope and update set, verifying each change by read-back, and keeps the Build Log. Use only after the user has approved the plan (and, for a customization, the options decision) and the pre-write checks have passed.
---

# sn-build: build what was approved, no more

Follow `CLAUDE.md` sections 1, 5, 6 and 7. This skill may be used **only** if:
- the user has approved the plan (and, for a customization, has decided on the options record), and
- `sn-scope-updateset` pre-write checks pass against what was approved.

If either is missing, stop and go back to `sn-plan`.

Work through the build continuously. Do not stop for approval after each change; the plan was the
approval. Stop only for the reasons listed below.

## Steps
1. Open `templates/04-build-log.md`. Copy in the pre-write check results from `sn-scope-updateset`.
   Record the access method and the identity acting (dedicated account, or the user's own signed-in
   session; if the latter, say so).
2. Share a short ordered list of what you are about to build, taken from the plan. Build only what
   the plan includes.
3. For each change, in order:
   - make the change in the confirmed scope;
   - **read the record back** and compare with what you intended;
   - log it (time, action, method UI or REST, table, name, sys_id, scope, update set, verified yes/no);
   - do **not** re-check the update set after every save. The capture check is done at checkpoint 2
     (step 7). Stop at once only if a save behaves unexpectedly (a different scope, a discarded
     save, a redirect), or if the change is one an update set may not capture: then it is a manual
     change, so follow `sn-manual-changes` (plan, approval, register) before continuing.
4. Follow the build standards in `CLAUDE.md` section 7: scope-prefixed naming, no hard-coded
   sys_ids or URLs, thin scripts with logic in script includes, least-privilege security, fake and
   labelled test data.
5. Mark anything created purely for testing as a test record in its name or description and list it
   in the log.
6. Re-run checkpoint 1 only on a trigger (see `sn-scope-updateset` step 5): a resumed session, a
   switch, a save through another scope's page, or an unexpected record, redirect or error.
7. **Checkpoint 2, once, when the build is done.** Run the post-build checks from `CLAUDE.md`
   section 5 and log the results: every changed record is in the intended update set, none leaked
   into `Default` or another set (look up each logged record in the update records, and count update
   records created since the work began across all sets; do not rely on browsing `Default`), and
   every update record not in the log is classified as ours, known background noise
   (`docs/known-background-noise.md`) or unexpected. Also confirm that every change an update set did
   not capture is in the Manual Change Register.
   Run it again at the end of any later rework or follow-on increment.
8. Move straight on to testing (`sn-test`). If a test fails, return here and fix it; that is rework,
   not a new plan, unless the fix goes beyond the approved plan. Present the build and test results
   together for review.

## Stop and report if
- a pre-write check no longer holds, or the scope or update set changed unexpectedly;
- a record you did not create is affected, or an OOTB record would have to be modified in place;
- a save fails, is discarded, or the browser redirects somewhere unexpected;
- a save changed something you did not intend, or landed in an update set you did not intend;
- the build needs something outside the approved plan (new customization, extra scope, new
  dependency, new manual change). Ask first.

## Browser access notes
Read `docs/browser-access-notes.md` before using the browser. The browser is the least reliable method. After each save, confirm it persisted by reading the
record from the server, not just from the screen. Be aware that actions in a user's own session are
attributed to them.

## Do not
- Delete anything, weaken security, or touch credentials or secrets.
- Fix a scope or update set mistake silently. Report it and ask.
- Declare the build complete until the post-build checks have passed or failures are reported.