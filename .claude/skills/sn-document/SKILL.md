---
name: sn-document
description: Produces the User Guide (for end users) and the As-Built Document (for technical and support teams) for a completed, tested and packaged change, describing what was actually built and verified. A living module: use at the end of an increment when behaviour or design changed, always before a package is reviewed, and when an existing change is updated.
---

# sn-document: user guide and as-built

Follow `CLAUDE.md` section 9. Documentation is a core deliverable. It describes what **actually exists
and was verified**, not what was intended.

## Living documents
The user guide and as-built document are **updated in place** across increments, not rewritten. Run
this skill at the end of an increment when user-visible behaviour or the design changed, and always
before a package is reviewed. Each update adds a change-history entry (date, version, increment,
what changed) to both documents. Describe only what is built and verified: an increment that is not
yet tested stays out, or is marked "not yet verified".

## Steps
1. Gather the facts from the instance and the earlier outputs: the plan (and options record, if
   there is one), build log, update set manifest, test results, Manual Change Register, and the
   records themselves. Re-read the built records where the documentation depends on exact names,
   fields or settings.
2. **User guide** (`templates/07-user-guide.md`). Its audience is the **end users and fulfillers**
   who use the change, not the people who support it. Keep the two documents separate.
   - write in plain language and short numbered steps, with no technical detail they do not need;
   - describe what they will see, what happens next, and what to do if something goes wrong;
   - state limitations honestly.
3. **As-built document** (`templates/08-as-built.md`). Its audience is the **technical and support
   teams** who need to understand how the system works but do not necessarily use it:
   - summary, including the solution level and whether it is a customization;
   - the decisions made (from the plan) and any deviations from what was approved;
   - components, data model, automation, scripts (summarised, not pasted), and user interface;
   - security and roles, properties, dependencies;
   - test results, including gaps, deployment and back-out steps, and the manual changes (from the
     register) with their run order;
   - support notes: how to tell it works, common failures, where to look.
4. Check consistency: names, scopes and update set names match the manifest; test counts match the
   results; every claim is backed by something you verified.
5. Remove secrets, real data and unneeded instance-specific identifiers.
6. State clearly in the documents anything not verified.

## Gate
The user reviews the documents. Promotion of the change is a human decision made after that review.

## Do not
- Document intended behavior that was not built or not tested as if it were fact.
- Include credentials, personal data or client data.
- Leave the "known limitations" section empty without checking.