---
name: sn-scope-updateset
description: The mandatory control before any write in ServiceNow development. Determines the correct application scope, reads back the current application and update set from the instance, validates them against the approved plan, and stops on any mismatch. Use when planning, immediately before the first change, whenever scope or update set could have changed, and after any application or update set switch.
---

# sn-scope-updateset: confirm scope and update set before writing

This is the most important control in the framework. Follow `CLAUDE.md` section 5. **No write is
permitted until every check below passes.**

This skill is **checkpoint 1** of three (start, end of build, pre-package; see `CLAUDE.md`
section 5). It runs before the first write of a session and of each increment, and again only on a
trigger (step 5). It is not repeated after every save.

## 1. Decide the intended scope (while planning)
- The scope comes from where the work belongs: an existing product scope it extends, a new scoped
  application, or Global. Use what `sn-plan` found on the instance.
- **Global** only if the user confirms the work genuinely belongs there.
- If the work touches several scopes, plan **one update set per scope** and list them.
- **If there is any doubt, ask the user.** Explain each option and its consequence.
- Check that the intended scope is actually offered by the application picker. If an application
  was recently activated and its scope is missing, the user's session probably predates the new
  roles: ask them to sign out and in again. Do not guess at other causes from a flag such as
  `can_edit_in_studio`, and do not work around it by building in another scope.

## 2. Read back the instance state (do not assume)
Read, from the instance itself:
- the **current application** (the working scope), and its technical name from `sys_scope`;
- the **current update set** (`sys_update_set`): its name, state, and application.

How to read it depends on the access method:
- **API:** query `sys_scope` and `sys_update_set`, and read the user's current-application and
  current-update-set preferences (`sys_user_preference`: `apps.current_app` and `sys_update_set`).
  Cross-check against the platform's own picker data (`/api/now/ui/concoursepicker/application` and
  `.../updateset`) because the preference and the picker can disagree after certain saves. If they
  disagree, stop and report.
- **Browser:** open the application and update set pickers in the platform's developer settings
  and read what they show. Take care that the picker reflects the saved selection.

Behaviors to expect: every scope has its own `Default` update set, switching the current
application can change the current update set automatically (and creates a `Default` for a scope
that has none), and the application field of an update set is read-only and follows the current
application. **Always re-read after any switch.**

## 3. Pre-write checks
| Check | Required |
|---|---|
| Current application matches the scope in the approved plan | Yes |
| Current update set is not `Default` (in any scope) | Yes |
| Update set state is In progress | Yes |
| Update set application matches the working scope | Yes |
| Update set name follows `<STORY-ID> - <short title> [<scope>]` | Yes |
| The user has approved that scope and update set (in the approved plan, or directly) | Yes |
| Every planned manual change is in the Manual Change Register as Planned and is named in what the user approved (`sn-manual-changes`) | Yes |

If an acceptable update set does not exist and the approved plan names one to be created, create it
in the correct scope and read it back. If the plan does not name it, ask first.

## 4. Report
Give the user a short table before the first write: intended scope, current application, current
update set (name, state, application), check results, and any mismatch. If everything matches what
the plan approved, continue. If anything failed or differs, say exactly what you found and what you
propose, and do not change scope or update set silently.

Record the results in the "Pre-write checks" section of `templates/04-build-log.md`.

## 5. Re-validate (on a trigger only)
Repeat steps 2 and 3, and re-confirm with the user if anything differs, when one of these happens.
Do not re-validate otherwise:
- the session has paused or been resumed, or the user has had to sign in again;
- you switch scope or update set for any reason;
- you save anything through a form or page that belongs to another scope (some forms are read-only
  unless the application is switched, and a page's own "edit in scope" link can change the current
  update set or write into an update set in another scope);
- any unexpected record, page redirect or error appears;
- the work moves to another scope in a multi-scope story.

## Do not
- Write anything, even a "harmless" test record, before the checks pass.
- Infer scope or update set from what a form looks like. Read it.
- Switch the current application, or use a page's link that does so, without the user's agreement.
- Move records between update sets or scopes to "fix" a mistake without user approval. Report it.