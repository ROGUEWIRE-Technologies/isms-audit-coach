# Compliance mapping template

Use this to map one requirement set onto another, for example NIS2 Article 21(2) onto ISO/IEC 27001:2022 Annex A, and for gap analysis.

## Header

- **Organisation:**
- **Requirement set:** e.g. NIS2 Art. 21(2)(a)-(j). Give each element a short ID such as N-a ... N-j.
- **Control set:** the controls you may map to, either a given subset or the full Annex A.
- **Case facts:** a numbered list of what the case states, so that rows can cite facts by number.

## Coverage levels

| Level | Use it when |
|---|---|
| Full | The control addresses what this requirement element asks for. Covering one element says nothing about the rest of the requirement. |
| Substantial | Most of the element is addressed. Name the missing part. |
| Supporting | The control helps, but does not deliver the requirement itself. |
| Not covered | Nothing in the control set addresses the element. |

## 1. Mapping table

Each row pairs one requirement element with one control.

| # | Requirement element | Control | Coverage | Why | Design evidence (record to pull) | Operating evidence (record, period or sample, what to check) | Shortfall |
|---|---|---|---|---|---|---|---|
| 1 | N-c: backups | A.8.13 | Full | Backup copies and checks that they can be restored are the subject of this control | Backup policy with frequencies and retention | Restore test logs from the last 12 months: success, duration against the target recovery time | Operating gap: restores of factory controller configurations never tested (fact 3) |
| 2 | N-? | none in the set | Not covered | | | | Design gap: ... |

Notes:
- A policy or procedure is design evidence only. To show the control works in practice, pull records from the period, such as tickets, logs, sign-offs and test results.
- If the case doesn't confirm a document exists, list it as evidence to request. Don't treat it as something already seen.

## 2. Controls not mapped

| Control | Reason |
|---|---|
| | |

## 3. Shortfalls

| Requirement element | Type | What is missing | Remediation | Responsible role |
|---|---|---|---|---|
| | Design / Operating / Assurance | | | |

- **Design gap:** no suitable control exists in the set. If the set is only part of a standard, check the rest of the standard first.
- **Operating gap:** the control exists on paper, but it isn't performed, or not everywhere in scope.
- **Assurance gap:** there isn't enough information to decide. Turn this into an information request.

## 4. Management summary (one page at most)

- Where the standard asks for more than the law, e.g. ISO/IEC 27001 6.1.3 (Statement of Applicability), 9.2 (internal audit), 9.3 (management review).
- Where the law asks for more than a certificate proves, e.g. NIS2 Art. 23 reporting deadlines, Art. 20 management body duties, registration and supervision.
- Why good coverage on paper is not the same as legal compliance.
- The three next actions, each with an owner role and a deadline.

## 5. Assumptions and information to request
