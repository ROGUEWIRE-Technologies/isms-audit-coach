# isms-audit-coach

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757.svg)](SKILL.md)

An evidence-first Claude skill for information security audit and compliance work: risk registers, ISO 19011-style audits, audit findings, ISO/IEC 27001 ISMS design, NIS2 to ISO 27001 mapping, NIS2 and DORA applicability checks, and auditor interview practice.

The idea at its core is something good auditors repeat often:

> Don't tell me what you think is true. Show me the requirement, the evidence and the fact your claim rests on.

The skill makes Claude work that way. Every conclusion is tied to a criterion (a clause, control or law article), to evidence that could verify it, and to an observed fact. Assumptions are labelled, and missing information turns into a list of things to request.

## What it does

| You ask for | You get |
|---|---|
| "Build a risk register for this case" | Threat and vulnerability kept separate, justified 5x5 scores, concrete treatments, owner roles, residual risk |
| "Plan an internal audit of our backup process" | Scope, criteria, methods, sampling, open-then-targeted audit questions |
| "Write this up as a nonconformity" | A finding with criterion, evidence, fact, classification, root cause, and correction vs. corrective action |
| "Let me practise interviewing an IT manager" | Claude plays the auditee with hidden facts, then scores your questioning |
| "Design an ISO 27001 ISMS for a 25-person accounting firm moving to Microsoft 365" | Clause-by-clause plan: context, scope, objectives, SoA, internal audit, management review |
| "Map NIS2 Art. 21 to these Annex A controls" | Coverage levels, design and operating evidence, gap types, management summary |
| "Does NIS2 apply to a regional bus operator? When is the incident report due?" | Applicability path and computed reporting deadlines |
| "What's the difference between a combined and an integrated audit?" | Short exam-ready explanation |
| Hungarian audit or compliance documents | Correct English terminology (built-in HU-EN glossary) |

## Install

### Claude Code

Clone this repository (or download it as a ZIP from the green **Code** button and extract it) into your personal skills folder:

- macOS / Linux: `~/.claude/skills/isms-audit-coach`
- Windows: `%USERPROFILE%\.claude\skills\isms-audit-coach`

Make sure `SKILL.md` sits directly inside that folder. Restart Claude Code; the skill loads automatically when a request matches its description. You can also call it explicitly with `/isms-audit-coach`.

### Claude.ai / Claude desktop

Zip the folder (with `SKILL.md` at the top level) and upload it under **Settings > Capabilities > Skills**, if your plan and organisation allow custom skills.

## Example prompts

```
Here's a case: a regional logistics company, 300 staff, a warehouse management
system, 40 delivery vans with telematics, payroll outsourced to a bureau.
Give me the 8 most important risks, ranked, with owners and residual risk.
```

```
Our policy says admin rights are reviewed quarterly. I sampled the last two
reviews: one is signed, the other is missing. Write the finding.
```

```
Translate this risk register from Hungarian to English and check that every
row separates threat from vulnerability.
```

## Repository layout

```
SKILL.md                   the skill: core rule, routing, workflows A-H, glossary, common mistakes
templates/
  risk-register.md
  audit-finding.md
  audit-report.md
  compliance-mapping.md
evals/                     test cases (runnable with `claude plugin eval .`)
```

## How current it is

Last reviewed: December 2026. The skill reflects these texts as they stood then:

- ISO/IEC 27001:2022 (Annex A with 93 controls) and ISO 19011:2018
- NIS2: Directive (EU) 2022/2555
- DORA: Regulation (EU) 2022/2554, with Delegated Regulations (EU) 2024/1772, 2024/1773, 2024/1774 and 2025/301
- Hungary: Act LXIX of 2024 on the cybersecurity of Hungary and Government Decree 418/2024 (XII.23.)

The NIS2 and DORA deadlines and fines were checked against the official texts on EUR-Lex. Laws, implementing acts and standards change, so anything published after this date is not covered.

## Scope and limits

- **Not legal advice.** The NIS2 and DORA facts are summarised from public EU law. Always check the current official text on [EUR-Lex](https://eur-lex.europa.eu) and the national transposition before deciding anything.
- **ISO standards are copyrighted** and sold by ISO and national standards bodies. The skill refers to clauses and Annex A controls by number and describes them in its own words. It contains no standard text. Buy the standard if you need the wording.
- National detail is limited. A short note on the Hungarian NIS2 transposition is included because that is where the skill started; other countries are not covered.

## Background and credits

The concepts and methods are standard audit and GRC practice. The text, scenarios, templates and examples are original.

The structure borrows ideas (not text) from two popular open-source skill collections, both MIT-licensed:

- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) (`isms-audit-expert`): finding records with fixed fields and validation checkpoints.
- [Sushegaad/Claude-Skills-Governance-Risk-and-Compliance](https://github.com/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance): a task-to-output routing table and worked incident-deadline examples.

It adds what those skills don't cover: ISO 19011 audit methodology, interview practice with scoring, a mapping method with coverage levels and design, operating and assurance gaps, and Hungarian terminology.

## License

MIT, see [LICENSE](LICENSE).
