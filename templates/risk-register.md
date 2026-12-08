# Risk register template

Use this layout for any risk assessment. Keep each cell short; put longer reasoning under the table, numbered by risk ID.

## Header

- **Organisation / system:**
- **Scope of the assessment:**
- **Prepared by (role) / date:**
- **Scale:** Likelihood 1-5 (very rare, rare, possible, likely, very likely) x Impact 1-5 (negligible, minor, moderate, major, critical) = score 1-25
- **Bands:** 1-4 low, 5-9 medium, 10-16 high, 20-25 critical
- **Risk appetite:** (e.g. residual score of 9 or below is acceptable with owner sign-off)

## Register

| ID | Risk name | Threat | Vulnerability | Affected asset | Possible event | Impact (and C/I/A) | L | I | Score | Treatment option | Concrete measure | Risk owner (role) | Residual L x I | Residual score | Acceptable? |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| R1 | | | | | | | | | | Reduce / Avoid / Transfer / Accept | | | | | Yes / No |

## Justification of scores

- **R1**: Likelihood X because ... Impact Y because ...

## Ranking

List risks in priority order. If the order differs from the raw score, give the reason (legal exposure, single point of failure, cascading effect, regulatory deadline).

1. R? (score) - reason it is first
2. ...

## Assumptions

- [ASSUMPTION] ...

## Information to request

- ...

## Example row (sample data)

| ID | Risk name | Threat | Vulnerability | Affected asset | Possible event | Impact (and C/I/A) | L | I | Score | Treatment option | Concrete measure | Risk owner (role) | Residual L x I | Residual score | Acceptable? |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| R1 | Payroll fraud via changed bank details | Criminal sending a spoofed e-mail that appears to come from an employee | HR updates bank account details on e-mail request without call-back verification | Payroll master data | Salary paid to the attacker's account | Direct financial loss, employee distress (I) | 3 | 4 | 12 | Reduce | Require call-back to the number on file and a second approver for every bank detail change, effective next payroll cycle | HR director | 1 x 4 | 4 | Yes |

Justification: likelihood 3 because this kind of fraud is common and the current process has no verification step; impact 4 because one fraudulent change can divert a full monthly salary, and repeated cases would be noticed only on payday.
