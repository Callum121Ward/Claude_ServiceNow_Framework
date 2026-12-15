---
name: sn-package
description: The on-demand package module of ServiceNow development (checkpoint 3 of the update set protocol). Verifies the contents of each update set against the build log, and produces an Update Set Manifest with dependencies, post-deployment steps and back-out steps. Use when the user wants a release candidate, after build and test, before documentation is finalised and before any human promotion.
---

# sn-package: verify and describe the update set(s)

Follow `CLAUDE.md` section 5 (post-build checks). Packaging never promotes a change. Moving an update
set to another instance is always a human action.

Packaging is **on demand**, when the user wants a release candidate. It is not a step every
increment must end with, and one manifest can cover several increments. It is checkpoint 3 of the
update set protocol (`CLAUDE.md` section 5).

## Steps
0. Confirm which increments this package covers, and that each has had its build and test reviewed.
   Bring the user guide and as-built document up to date for those increments (`sn-document`).
1. For each update set belonging to the story, read its **update records** from the instance
   (`sys_update_xml` filtered by the update set). Take the contents from the instance, not from
   memory.
2. Compare with the build log, in both directions:
   - every logged change is in the update set;
   - nothing in the update set is missing from the log.
3. Check that every record belongs to the update set's application scope, that no OOTB record has
   been modified in place, and that no test data, credentials or instance-specific values are
   included.
4. Check that nothing from this work sits in `Default` (in any scope) or in another update set. Do
   this by looking up each logged record in the update records, not by browsing `Default`, which can
   hold unrelated platform-generated records.
   **Decide every background-noise or stray entry with the user** (see
   `docs/known-background-noise.md`): leave it in, exclude it from the package, or remove it from the
   set only if the user explicitly asks for that entry. Record each decision in the manifest. Do not
   delete the underlying record.
5. Work out dependencies: required plugins or applications, records that must exist on the target,
   update set ordering, cross-scope references.
6. List post-deployment steps for anything not captured by an update set (system property values,
   data, role assignments).
7. Write back-out steps that a human can follow, in order. List every Manual Change Register entry
   for the story in the manifest (ID, title, run order relative to the update sets, status), and
   check each is complete: approved, repeatable runbook, verification and evidence recorded.
8. Fill in `templates/05-update-set-manifest.md`, one manifest per update set, and cross-reference
   companion update sets.
9. Set the update set state only if the user asks. Do not export, commit, preview or apply update
   sets on any other instance.

## Discrepancies
Report any mismatch between an update set and the build log (a record in the set that is not in the
log, or the reverse) to the user, and resolve each before documentation is finalised. Proceed to
`sn-document` once the manifest is clean; the user reviews the manifest and the documents together.

## Do not
- Move records between update sets, scopes or applications without the user's approval.
- Promote, export to another instance or "retrieve" update sets on other instances.
- Describe contents you did not read from the instance.