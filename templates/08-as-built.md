# As-Built Document: <feature name>

| | |
|---|---|
| Story ID | <STORY-ID> |
| Application scope | <scope name and technical name> |
| Update set(s) | <names> |
| Release built on | <instance release> |
| Version | <v> |
| Date | <YYYY-MM-DD> |

<!-- Describe what was actually built and verified, not what was intended. Keep it free of secrets and real data. Instance-specific identifiers only where a developer needs them to find the record. -->

## 1. Summary
<!-- What was built, why, and the solution level chosen (OOTB / configure / low-code / script / custom). State whether it is a customization. -->

## 2. Requirement and decision trail
- Clarified story: <link or reference>
- Plan: <link>, including the decisions made and who made them
- Options and decision record (customizations only): <link>, option chosen: <X>
- Deviations from the approved plan, and who approved them:

## 3. Solution design
<!-- A short narrative and, where useful, a simple diagram of how the pieces fit together. -->

## 4. Components
| Component | Type | Table / location | Purpose | Notes |
|---|---|---|---|---|
| | | | | |

### 4.1 Data model
<!-- New or changed tables, fields, choices, relationships. Mark anything new versus OOTB. -->

### 4.2 Automation
<!-- Flows, business rules, scheduled jobs: trigger, conditions, what it does, what it calls. -->

### 4.3 Scripts
<!-- Each script include or script: purpose, inputs, outputs, key logic. Do not paste long code; reference the record. -->

### 4.4 User interface
<!-- Catalog items and variables, forms, UI policies, client scripts, portal or workspace configuration. -->

## 5. Security and access
| Role / group | Access granted | Mechanism (ACL, role, criteria) |
|---|---|---|

- New ACLs:
- Data sensitivity considerations:

## 6. Configuration and properties
| Property / setting | Value or default | Purpose |
|---|---|---|

## 7. Dependencies
-

## 8. Testing
- Test plan and results: <link>
- Summary: <n> passed, <n> failed, <n> did not run
- Coverage gaps:

## 9. Deployment
- Update set manifest: <link>
- Manual Change Register: <link>. Entries: <IDs>. Run order relative to the update sets:
- Post-deployment steps:
- Back-out steps:

## 10. Support notes
- How to tell it is working:
- Common failure modes and checks:
- Where to look (logs, flow executions, tables):
- Who owns it:

## 11. Known limitations and future considerations

## 12. Change history
<!-- Update in place at each increment. Never rewrite earlier entries. -->
| Date | Version | Increment | Change | By |
|---|---|---|---|---|