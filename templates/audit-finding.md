# Audit finding template

One block per finding. The finding must stand on its own: a reader who was not at the audit should understand what was expected, what was examined, and what was found.

```
Finding ID:        AUD-<year>-<number>
Audit / area:      <audit name>, <process or system>
Classification:    Major NC / Minor NC / Observation / Opportunity for improvement / Conformity

Criterion:         <what is required, and its source: standard clause or control number,
                   law article, internal policy section, contract clause>
Evidence examined: <documents, records, logs, settings, interviews, observation;
                   sample size and period, e.g. "40 leaver tickets, Jan-Jun 2026">
Fact observed:     <what the evidence shows, stated neutrally, with numbers>
Gap:               <how the fact differs from the criterion>
Risk / impact:     <why it matters, which of C/I/A>

Root cause:        <filled in by the auditee; why it happened, not just what happened>
Correction:        <immediate fix of this instance>
Corrective action: <change that removes the root cause>
Owner (role):      <who is responsible>
Due date:          <date>
Verification:      <how and when effectiveness will be checked, and by whom>
Status:            Open / Action planned / Implemented / Verified / Closed
```

## Example (sample data)

```
Finding ID:        AUD-2026-03
Audit / area:      Internal ISMS audit, user access management
Classification:    Minor NC

Criterion:         ISO/IEC 27001:2022 Annex A control A.5.18; internal Access Control
                   Policy section 4.2: leaver accounts disabled on the last working day
Evidence examined: HR leaver list and Active Directory account status, sample of
                   25 leavers, January-June 2026
Fact observed:     23 of 25 accounts disabled on the last working day; 2 accounts
                   were still active 34 and 51 days after the leaving date
Gap:               2 of 25 sampled leavers (8%) not handled as the policy requires
Risk / impact:     Former employees could still access internal systems (C, I)

Root cause:        Leaver notification depends on a manual e-mail from line managers
Correction:        Disable the 2 accounts and review their activity logs since leaving
Corrective action: Automated HR-to-IT leaver workflow; monthly reconciliation of HR
                   leavers against active accounts
Owner (role):      IT operations lead, with HR director
Due date:          2026-09-30
Verification:      Follow-up audit samples 25 leavers from Q4 2026
Status:            Action planned
```
