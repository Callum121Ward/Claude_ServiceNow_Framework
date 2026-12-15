# Known background noise in update sets

Update records that the platform or a background job writes into the current update set while you
work, even though your change did not create them. They are flagged at checkpoint 2, and decided with
the user at checkpoint 3 (see `CLAUDE.md` section 5). Add an entry here only after the user confirms
it is noise. Record releases and conditions, because behaviour differs between releases.

| Update record type | Example name | Cause (as observed) | Where seen | Usual decision |
|---|---|---|---|---|
| Password Reset Process (`pwd_process`) | pwd_process_<sys_id> | Background platform job, after a scope or update set switch | Personal developer instance, 2026-12 | Remove from set at user's request; underlying record is left alone |
| Module Access Policy (`sys_kmf_crypto_caller_policy`) | sys_kmf_crypto_caller_policy_<sys_id> | A mobile device signing in to the Agent app (OAuth grant), during a phone test | Personal developer instance, 2026-12 | Decide at checkpoint 3 (exclude or remove at user's request) |
| Crypto Module Key Policy (`sys_kmf_module_key_policy`) | sys_kmf_module_key_policy_<sys_id> | Same event as the Module Access Policy above | Personal developer instance, 2026-12 | Decide at checkpoint 3, together with the Module Access Policy |
| Talent Development entry (landed in `Default`) | | System-created, not caused by our work | Personal developer instance, 2026-12 | Leave it, and do not count it as ours |

## Rules for this list
- An entry being on the list does not make it safe to delete. Removing an update record from a set is
  a deletion and needs the user's explicit request for that entry. The underlying record is never
  deleted.
- Keep names generic: no real instance URLs, user names or record contents.