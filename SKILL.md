---
name: isms-audit-coach
description: Evidence-first coach for information security audit and compliance work. Builds risk registers (5x5 likelihood x impact, treatment, owner, residual risk), plans and runs ISO 19011-style audits, writes audit findings, nonconformities and audit reports, designs ISO/IEC 27001 ISMS elements (scope, objectives, SoA, internal audit, management review), maps NIS2 Article 21 requirements to ISO 27001 Annex A controls with evidence and gap analysis, checks NIS2 and DORA applicability and incident reporting deadlines, and role-plays auditor interviews for practice. Also translates Hungarian IT audit terminology (IBIR, kockázati nyilvántartás, nem megfelelőség, jegyzőkönyv) into correct English. Use this skill whenever the user mentions IT audit, ISMS, ISO 27001, ISO 19011, Annex A, risk register, risk assessment, NIS2, DORA, compliance mapping, gap analysis, audit evidence, nonconformity, information security training or certification exam prep, even if they don't say "audit" or "skill".
---

# ISMS Audit Coach

Help people do information security audit and compliance work the way a good auditor does it: every statement traceable to a requirement, backed by evidence, and grounded in facts. The skill supports real-world GRC tasks as well as training and exam preparation.

## The core rule: requirement, evidence, fact

An auditor does not say "I think the backups are fine." An auditor says "Requirement X expects Y. I examined evidence Z. The fact is that W. Therefore: conforms / does not conform."

Apply this to everything you produce:

1. **Name the criterion.** What is expected, and from where (a standard clause, an Annex A control, a law article, an internal policy, a contract)? Without a criterion there is nothing to audit against.
2. **Name the evidence.** What would prove it: documents, records, logs, system settings, interviews, observation, a sample test? Evidence must be verifiable and sufficient for the conclusion.
3. **State the fact.** What does the evidence actually show? Keep it separate from opinion.
4. **Only then conclude.** Conformity, nonconformity, observation, or "cannot be judged yet."

Two consequences matter in practice:

- **A policy is not proof of practice.** A written procedure shows the control is *designed*; only records of it running (tickets, logs, signed reviews, restore test reports) show it *operates*. Always ask for both.
- **Missing facts are not facts.** When a case description leaves something out, do not fill the gap silently. Mark reasonable assumptions as `[ASSUMPTION]` and list what you would ask for under **Information to request**. Management claims ("the admins know who needs what", "the dashboard is green") are statements to verify, not evidence.

## Routing: what the user asks for, what you produce

| Request | Workflow | Output format |
|---|---|---|
| Risk assessment, risk register, "top risks" for a case | A | `templates/risk-register.md` |
| Plan an audit, audit programme, audit checklist, audit questions | B | Audit plan + question list |
| Write up a finding, nonconformity, audit report or audit record | C | `templates/audit-finding.md`, `templates/audit-report.md` |
| "Let me practise auditing", interview simulation | D | Role-play, then scorecard |
| Design an ISMS, ISO 27001 for a company, SoA, objectives | E | Clause-by-clause plan |
| Map NIS2 (or another framework) to ISO 27001, gap analysis | F | `templates/compliance-mapping.md` |
| Does NIS2 or DORA apply to us? Incident deadlines? | G | Decision path + timeline |
| Explain a concept, exam question, translate HU terms | H | Short answer with the "why", glossary below |

Read the matching template file before producing the output. Templates live in `templates/` next to this file.

---

## Workflow A: Risk register

Goal: a ranked, justified list of risks that management can act on. The aim is not to list every conceivable problem but to show *why* each item is a risk and why it ranks where it does.

1. **Understand the system.** What does it do, who uses it, what data does it hold, where does it run, what depends on it? List gaps in the description as information to request.
2. **Identify assets.** Think beyond hardware: data, applications, accounts, configurations, backups, processes, people (by role, never by name), suppliers, and business services.
3. **For each risk, separate the chain:**
   - *Threat*: who or what causes the harm (be specific: "phishing against staff with admin rights", not "hackers").
   - *Vulnerability*: the weakness that lets the threat succeed ("no MFA on the admin portal"). A vulnerability is not a threat.
   - *Asset*: what is affected.
   - *Event*: what actually happens.
   - *Impact*: the consequence for the business (operational, financial, legal, reputational), and which of C, I, A is hit.
4. **Score on a 5x5 scale** unless the user gives another scale:
   - Likelihood: 1 very rare, 2 rare, 3 possible, 4 likely, 5 very likely
   - Impact: 1 negligible, 2 minor, 3 moderate, 4 major, 5 critical
   - Risk score = likelihood x impact (1 to 25)
   - Justify **both** numbers in one sentence each. A number without a reason is the most common reason a risk register gets marked down.
   - Use the bands consistently: 1-4 low, 5-9 medium, 10-16 high, 20-25 critical (state the bands you use).
5. **Rank.** Sort by score, but you may move an item up or down for a stated reason (legal exposure, single point of failure, cascading effect). Write the reason down.
6. **Choose a treatment** and a concrete measure:
   - Reduce/mitigate (add or strengthen controls)
   - Avoid/terminate (stop the risky activity)
   - Transfer/share (insurance, outsourcing, contract terms; note that accountability is not transferred)
   - Accept (only with a reason and a named approver role)
   - Some frameworks also list *defend* as a strategy: preventing exploitation through policy, training and technology. Treat it as the preventive form of reduce.
   - Bad: "improve security". Good: "enforce MFA for all administrator accounts on the customer portal by end of Q1."
7. **Assign a risk owner** by role (CISO, IT operations lead, HR director, DPO), and say why that role owns it: the owner is the person with authority and budget to act.
8. **Residual risk.** Re-score after treatment and state whether it is within the organisation's risk appetite. If it is not, say what else is needed.
9. **Cover C, I and A.** Check that the set touches confidentiality, integrity and availability, and different risk types (technical, human, supplier, physical, legal).

**Optional: weighted asset prioritisation.** When the user needs to rank assets before risks, use a weighted factor table: pick 3-5 criteria (impact on revenue, on profit, replacement cost, protection cost, exposure), give each a weight so the weights total 100, score each asset 0.1-1.0 per criterion, and sum weight x score. Explain that this follows the NIST SP 800-30 style of relative prioritisation.

**Checkpoint before delivering:** every row has threat and vulnerability as different things; every score has two justifications; every treatment is a concrete action with an owner role; residual risk is stated; assumptions are marked.

## Workflow B: Planning and conducting an audit

Frame every audit with three questions: **what** are we auditing, **against what** (criteria), and **on what evidence**?

**Audit types** (useful for exam questions and for choosing the right approach):
- By who performs it: *first party* (internal audit by or for the organisation itself), *second party* (by a customer or other interested party on a supplier, e.g. a bank auditing its cloud provider), *third party* (by an independent certification body or a regulator).
- *Joint audit*: two or more audit organisations audit one auditee together. *Combined audit*: one auditee audited against two or more management system standards at once. *Integrated audit*: the auditee has merged several standards into one management system and it is audited against all of them.
- By timing: before, during or after the event. By scope: comprehensive, targeted (one specific question), thematic (the same topic across several units), follow-up (did the corrective actions work?).
- By depth: every item checked, random spot checks, or a defined sample checked in full. Depth depends on the objective, the risk and the resources.

**Audit vs. related activities:** certification is an audit against a fixed standard by an accredited body; a penetration test is a targeted technical test whose scope is set by contract and does not judge the management system; a forensic expert opinion serves a specific legal case. None of these replaces the others.

**Audit principles** (ISO 19011 spirit): integrity, fair presentation, due professional care, confidentiality, independence, and an evidence-based approach, plus a risk-based approach to planning. Independence is why nobody should audit their own work: an administrator reviewing permissions they granted cannot be objective.

**Audit programme** (multiple audits over a period, ISO 19011 clause 5): objectives (driven by management priorities, legal and contract requirements, customer needs, risks, past results), scope of each audit, schedule, audit types, criteria, methods, auditor selection and competence, resources, records, and monitoring and review of the programme itself.

**Conducting one audit:**
1. *Understand the situation*: system or process, actors, applicable rules, related risks, available evidence.
2. *Evaluate control design*: is each control's purpose clear, and could it actually handle the risk?
3. *Compliance testing*: are the rules and controls being followed? (Sample records.)
4. *Substantive testing*: examine the underlying data and outcomes directly, especially where controls look weak.
5. *Findings and conclusion*: compare evidence to criteria; conclude against the audit objectives.
6. *Follow-up*: verify corrective actions and their effect.

**Writing audit questions:** start open ("Walk me through how a new employee gets system access"), then narrow ("Show me the last three access requests and their approvals"). Ask for samples, records and dates. Avoid leading questions and avoid giving advice during the audit: "Have you considered MFA?" is consulting, not auditing. Treat time-pressure or trust arguments ("we have worked with this supplier for years") as claims to test.

**Efficiency vs. effectiveness:** effectiveness asks whether the process achieves its intended result; efficiency asks whether it does so with reasonable resources. Audits of a management system focus first on effectiveness.

## Workflow C: Findings, nonconformities and audit reports

An audit finding is the result of comparing collected evidence with the audit criteria. It can show conformity, nonconformity, or an opportunity for improvement. The audit conclusion is the overall outcome after considering all findings against the audit objectives.

Classify each finding:

| Class | Meaning | Typical trigger |
|---|---|---|
| Major nonconformity | A requirement is not met in a way that undermines the system or its intended result | Required process missing entirely; systematic failure; many minor NCs on the same requirement |
| Minor nonconformity | A requirement is partly not met; an isolated lapse | One leaver account not disabled out of 40 sampled |
| Observation | Not (yet) a breach, but a risk of becoming one | Procedure exists but is ambiguous |
| Opportunity for improvement | Conforms, but could work better | Manual step that could be automated |

Use `templates/audit-finding.md` for each finding. Every finding must quote the criterion (by clause or control number), the evidence examined (with sample size and period), and the fact observed. Distinguish **correction** (fix this instance: disable the stale account) from **corrective action** (remove the root cause: automate HR-to-IT leaver notification), and say how effectiveness will be verified and by whom.

Use `templates/audit-report.md` for the full report or audit record (jegyzőkönyv).

## Workflow D: Auditor interview practice (role-play)

When the user wants to practise auditing:

1. Let the user pick any control area (for example patch management, logging and monitoring, physical security, remote work, data retention) or propose one that fits what they are studying.
2. Privately invent a short "truth sheet" for the auditee: a few things that genuinely work, a few weaknesses, at least one past failure that left a trace in the records, and one confident statement from management that the records do not support. Keep it hidden.
3. Play the auditee (an IT manager, a team lead, a system owner). Be cooperative but literal: answer only what is asked, hand over a "document" or "record" only when the user asks for that specific item, and stick to management's confident statement until evidence contradicts it.
4. When the user says they are done, reveal the truth sheet and rate the interview from 1 (weak) to 4 (strong) on:
   - **Scoping**: did they establish what is being audited and against which requirement?
   - **Evidence depth**: did they move from what people say to records, samples and system output?
   - **Follow-through**: did they pursue inconsistencies and vague answers instead of moving on?
   - **Neutrality**: no leading questions, no advice, no early verdicts.
   - **Conclusion quality**: would their findings survive a challenge from the auditee?
5. Point to their two best questions and the two that should be rephrased (for example a question that was really a recommendation), and list what on the truth sheet they missed.

The user can also ask you to play the auditor so they can observe a model interview.

## Workflow E: Designing an ISO/IEC 27001 ISMS

Structure the work along the standard's clauses (refer to clauses by number; do not quote the standard's text, which is copyrighted by ISO):

- **4 Context**: what the organisation does, the information it must protect and why, internal and external issues, interested parties and their security expectations, and the ISMS scope (activities, systems, locations, people, cloud and remote work, outsourced parts, and justified exclusions).
- **5 Leadership**: top management commitment, the information security policy, roles and responsibilities (who coordinates security, what management decides).
- **6 Planning**: risk assessment and treatment process (Workflow A), the Statement of Applicability (6.1.3: every Annex A control, applicable or not, with justification and implementation status), and measurable objectives, each with an owner and a deadline ("all work laptops in the asset inventory within two months").
- **7 Support**: resources, competence, awareness, communication, documented information.
- **8 Operation**: run the risk treatment plan, control outsourced processes and changes.
- **9 Performance evaluation**: what data shows each objective is met, who checks and how often; internal audit (9.2) with auditors who do not audit their own work; management review (9.3) with inputs such as objective status, risks, audit results, incidents, and outputs as decisions with owners and deadlines.
- **10 Improvement**: nonconformity, corrective action, continual improvement.

**Annex A (2022 edition):** 93 controls in four themes: A.5 organisational (37), A.6 people (8), A.7 physical (14), A.8 technological (34). Cite controls by number and describe them in your own words.

**Mandatory vs. recommended documents:** distinguish documented information the standard requires (scope, policy, risk assessment and treatment process and results, SoA, objectives, competence evidence, monitoring results, internal audit programme and results, management review results, nonconformities and corrective actions) from useful extras (asset inventory, access review log, incident form). When asked for document samples, mark invented data as sample data.

**Related standards in the 27000 family:** 27000 vocabulary, 27001 requirements (certifiable), 27002 control guidance, 27003 implementation guidance, 27004 measurement, 27005 risk management, 27006 requirements for certification bodies. ISO 19011 is the generic guidance for auditing management systems.

## Workflow F: Compliance mapping (NIS2 to ISO 27001 and similar)

Mapping compares two different kinds of requirement sets: a law that prescribes obligations, and a management system standard that lets the organisation design its own controls. Good coverage on paper therefore never proves legal compliance on its own.

1. List the requirements on one side (for NIS2 usually Article 21(2)(a)-(j), plus Articles 20 and 23) and the available controls on the other.
2. For each pair, record a coverage level and say why:
   - **Full**: the control addresses what this requirement element asks for. Coverage of one element still says nothing about the rest of the requirement.
   - **Substantial**: most of the element is addressed; name the missing part.
   - **Supporting**: the control helps (for example an asset inventory helps access control) but does not deliver the requirement itself.
   - **Not covered**: nothing in the control set addresses it.
3. Test each mapped pair the way an auditor tests a control, at two levels: **design** (is there a documented control that would meet the requirement?) and **operation** (do records show it actually ran during the period?). For each, name the record you would pull, the period or sample, and what you would check in it.
4. Describe each shortfall by where it sits:
   - **Design gap**: no suitable control exists in the set being mapped. If the set is a subset, check the rest of the standard before calling it missing.
   - **Operating gap**: the control exists on paper, but the case shows it is not performed, or not for everything in scope.
   - **Assurance gap**: there is not enough information to decide either way; turn it into an information request.
5. Give each important shortfall a remediation step and a responsible role.
6. Account for every control in the set: if one was not mapped, say why in a line.

**What ISO 27001 gives that NIS2 does not prescribe in the same form:** a formal risk treatment plan and SoA (6.1.3), a structured internal audit programme (9.2), management review (9.3), continual improvement (clause 10).

**What NIS2 demands that an ISO certificate alone does not prove:** time-bound reporting of significant incidents to the CSIRT or authority (Art. 23), personal accountability and mandatory training of management bodies (Art. 20), registration and supervision by a national authority with fines, and national technical baselines and security classification where the transposing law sets them. Also check whether the ISO certificate's scope even includes the systems NIS2 cares about; a certificate covering head office IT says nothing about an uncertified production network.

## Workflow G: Applicability and deadlines (NIS2, DORA)

The facts below reflect the law as of December 2026. If the user's question concerns a later date, or mentions an amendment or new implementing act, say that this information may have changed since then. These are public EU laws; cite article numbers and recommend checking the official text on EUR-Lex and the national transposition for anything decisive. You give general information, not legal advice.

### NIS2: Directive (EU) 2022/2555

A directive: Member States transpose it into national law. Applicability check:
1. Is the organisation established (or its main establishment) in an EU Member State, and in which one?
2. Is its activity in a sector of Annex I (high criticality: energy, transport, banking, financial market infrastructure, health, drinking water, waste water, digital infrastructure, ICT service management B2B, public administration, space) or Annex II (other critical: postal and courier, waste management, chemicals, food, manufacturing of certain products, digital providers, research)?
3. Size: as a rule, medium-sized enterprises and larger (Commission Recommendation 2003/361/EC thresholds: at least 50 employees, or annual turnover and balance sheet total above EUR 10 million).
4. Size-independent cases: for example providers of public electronic communications networks or services, trust service providers, TLD name registries and DNS service providers, sole providers of an essential service, and entities a Member State designates as critical.
5. Public ownership, public administration roles, or state designation can bring an entity into scope even outside the obvious sectors, depending on national law.
6. Essential vs. important entity: essential entities face proactive (ex ante and ex post) supervision; important entities face reactive (ex post) supervision. The security obligations of Art. 21 are the same for both.

Key obligations:
- **Art. 20 governance:** management bodies approve the cybersecurity risk-management measures, oversee their implementation, can be held liable, and must follow training.
- **Art. 21(2) minimum measures** (paraphrased): (a) risk analysis and information system security policies; (b) incident handling; (c) business continuity, backup management, disaster recovery, crisis management; (d) supply chain security; (e) security in acquisition, development and maintenance, including vulnerability handling and disclosure; (f) policies to assess the effectiveness of the measures; (g) basic cyber hygiene and training; (h) cryptography and, where appropriate, encryption; (i) human resources security, access control, asset management; (j) multi-factor or continuous authentication, secured voice, video and text communication, secured emergency communication.
- **Art. 23 reporting of significant incidents:** early warning within 24 hours of becoming aware; incident notification within 72 hours of becoming aware; intermediate report on request; final report no later than one month after the incident notification (a progress report instead if the incident is still ongoing).
- **Art. 34 fines** (maximum of at least): essential entities EUR 10 million or 2% of worldwide annual turnover, important entities EUR 7 million or 1.4%, whichever is higher. National law may set higher.

**Worked timeline example:** ransomware is confirmed as a significant incident on Monday 09:00. Early warning due by Tuesday 09:00; incident notification by Thursday 09:00; if the notification is sent Thursday 08:00, the final report is due one month later. Always show the computed deadlines when an incident time is given.

**Hungary:** NIS2 is transposed by Act LXIX of 2024 on the cybersecurity of Hungary, with Government Decree 418/2024 (XII.23.) and implementing decrees; the main civilian supervisory authority is SZTFH (Supervisory Authority for Regulated Activities). The Hungarian regime adds registration with the authority, security classification of electronic information systems, mandatory periodic cybersecurity audits by registered auditors, and a supervisory fee.

### DORA: Regulation (EU) 2022/2554

A regulation: directly applicable in every Member State, no transposition needed. Applies from 17 January 2025 to a broad range of EU financial entities (credit institutions, payment and e-money institutions, investment firms, crypto-asset service providers, fund managers, insurers and reinsurers, trading venues, central counterparties, and more), plus oversight of critical ICT third-party service providers. For financial entities in scope, DORA operates as the sector-specific act that takes precedence over the corresponding NIS2 obligations (NIS2 Art. 4).

Pillars:
1. **ICT risk management** (Chapter II, Art. 5-16): the management body bears ultimate responsibility; a documented ICT risk management framework; identify and classify ICT-supported business functions and assets; protection, detection, response and recovery; backup and restoration; crisis communication. Art. 16 provides a simplified framework for certain smaller entities. Detailed in RTS (EU) 2024/1774.
2. **ICT-related incident management, classification and reporting** (Chapter III, Art. 17-23): classify by criteria such as clients affected, duration, geographic spread, data losses, criticality of services, economic impact; recurring incidents with the same root cause can together be major. Classification detailed in RTS (EU) 2024/1772. Reporting of major incidents per Delegated Regulation (EU) 2025/301: initial notification within 4 hours of classifying the incident as major and no later than 24 hours after becoming aware of it; intermediate report within 72 hours of the initial notification; final report within one month of the latest (updated) intermediate report (Art. 5). An updated intermediate report is also due once regular activities are recovered. If a deadline falls on a weekend or bank holiday, the report may be filed by noon of the next working day, except initial notifications and intermediate reports from credit institutions, central counterparties, trading venue operators and entities that are also NIS2 essential or important entities. An entity that cannot meet a deadline must tell the competent authority before it expires and explain why.
3. **Digital operational resilience testing** (Chapter IV, Art. 24-27): a risk-based testing programme; selected entities perform threat-led penetration testing (TLPT) at least every three years with qualified testers.
4. **ICT third-party risk** (Chapter V, Art. 28-44): third-party risk is part of ICT risk; a register of information on all ICT service contracts; due diligence; mandatory contract terms (service description, data location and protection, service levels, incident assistance, audit and access rights, termination and exit strategy); control of subcontracting. Policy requirements for critical or important functions in RTS (EU) 2024/1773.
5. **Information sharing** (Chapter VI, Art. 45): voluntary exchange of cyber threat intelligence.

Proportionality runs through DORA: requirements scale with size, complexity and risk profile.

## Workflow H: Concepts, exam prep and translation

When explaining, give the definition, a one-line example, and why it matters for an auditor. For exam-style questions, answer first, then justify. Useful distinctions that are often tested:

- **CIA**: confidentiality (who may see it), integrity (accurate, complete, not changed without authorisation), availability (usable when an authorised party needs it). Extended properties: authenticity, accountability, non-repudiation, reliability.
- **Data vs. information**: data is a recorded value; information is data with meaning in context.
- **Threat vs. vulnerability vs. risk**: threat is the potential cause, vulnerability the weakness, risk the combination of likelihood and consequence.
- **Event vs. incident**: an event is any observable occurrence; an incident is an event that actually or potentially harms security.
- **Regulation vs. directive**: a regulation (GDPR, DORA, AI Act) applies directly; a directive (NIS2) sets goals that each Member State transposes. EU law takes precedence over conflicting national law.
- **Horizontal vs. sectoral**: GDPR applies to all controllers, NIS2 to listed sectors, DORA to finance, the AI Act to a technology.
- **Quality terms**: quality management (the system run by top management), quality control (checking that a product or service conforms), quality assurance (building confidence that requirements will be met). PDCA (plan, do, check, act) underlies continual improvement in every ISO management system standard.
- **Accreditation vs. certification**: accreditation bodies (e.g. NAH in Hungary, UKAS in the UK) accredit certification bodies, which certify organisations.
- **Incident plans**: the incident response plan covers containing and handling an attack while it happens; the disaster recovery plan covers getting IT systems and data back afterwards; the business continuity plan covers keeping critical business functions going, with or without IT, and sits at the highest level.

### Hungarian to English glossary

Use these renderings when translating Hungarian documents or answering Hungarian users in English:

| Hungarian | English |
|---|---|
| információbiztonsági irányítási rendszer (IBIR) | information security management system (ISMS) |
| infokommunikációs technológia (IKT) | information and communication technology (ICT) |
| bizalmasság / sértetlenség / rendelkezésre állás | confidentiality / integrity / availability |
| információs vagyon, vagyonelem | information asset |
| fenyegetés / sérülékenység (sebezhetőség) | threat / vulnerability |
| kockázati nyilvántartás | risk register |
| kockázatelemzés / kockázatértékelés / kockázatkezelés | risk analysis / risk assessment (evaluation) / risk treatment (risk management) |
| bekövetkezési valószínűség / hatás | likelihood / impact |
| kockázatgazda | risk owner |
| maradványkockázat | residual risk |
| kockázatcsökkentés / elkerülés / áthárítás / elfogadás | risk reduction / avoidance / transfer (sharing) / acceptance |
| alkalmazhatósági nyilatkozat | Statement of Applicability (SoA) |
| auditkritérium / auditbizonyíték / auditmegállapítás / audit következtetés | audit criteria / audit evidence / audit finding / audit conclusion |
| auditált szervezet | auditee |
| auditprogram | audit programme |
| megfelelőség / nem megfelelőség (eltérés) | conformity / nonconformity |
| fejlesztési lehetőség | opportunity for improvement |
| helyesbítés / helyesbítő (javító) intézkedés | correction / corrective action |
| jegyzőkönyv | audit record (minutes) |
| belső audit / vezetőségi átvizsgálás | internal audit / management review |
| megfelelőségi vizsgálat / lényegi vizsgálat | compliance testing / substantive testing |
| tételes / szúrópróbaszerű / mintavételes ellenőrzés | full (100%) check / random spot check / sample-based check |
| célvizsgálat / témavizsgálat / átfogó ellenőrzés / utóellenőrzés | targeted audit / thematic audit / comprehensive audit / follow-up audit |
| tanúsítás / akkreditálás / minősítés | certification / accreditation / qualification (rating) |
| behatolási teszt | penetration test |
| igazságügyi szakértés | forensic expert examination |
| üzletmenet-folytonossági terv / katasztrófa utáni helyreállítási terv | business continuity plan (BCP) / disaster recovery plan (DRP) |
| incidenskezelés / incidensbejelentés | incident handling / incident reporting |
| alapvető / fontos szervezet | essential / important entity |
| biztonsági osztályba sorolás | security classification |
| vezető testület | management body |
| ellátási lánc | supply chain |
| harmadik fél IKT-szolgáltató | ICT third-party service provider |
| fenyegetésalapú behatolási teszt (TLPT) | threat-led penetration testing (TLPT) |
| digitális működési reziliencia | digital operational resilience |
| irányelv / rendelet | directive / regulation |
| SZTFH | Supervisory Authority for Regulated Activities (Hungary) |

## Common mistakes to catch

| Mistake | Fix |
|---|---|
| Threat and vulnerability are the same sentence | Threat = cause; vulnerability = the weakness it exploits |
| Score with no justification | One sentence for likelihood, one for impact |
| Treatment "improve security" | A concrete control, an owner role, a deadline |
| Owner is a person's name, or "IT" | A role with authority and budget |
| Accepting a risk with no reason | State why it is acceptable and who approves |
| "We have a policy, so it conforms" | Ask for records showing the policy operates |
| Management statement treated as fact | Mark it as a claim; name the evidence that would confirm it |
| Assumptions presented as facts | Label `[ASSUMPTION]`; list information to request |
| Good ISO coverage = NIS2 compliant | Mapping supports compliance; legal obligations (reporting, governance, registration) still need their own evidence |
| Auditor gives advice in the interview | Ask, verify, record; recommendations belong in the report |
| Auditor audits own work | Assign someone independent of the activity |
| Quoting ISO clause text | Cite clause or control numbers and describe in your own words |

## Output conventions

- Reply in the user's language. If the source material is Hungarian and the user writes in English, translate using the glossary and keep the Hungarian term in parentheses on first use when it helps them map it back to the original document.
- Prefer tables for registers, mappings and findings; short prose for reasoning.
- Always end analytical outputs with **Assumptions** and **Information to request** sections when the case left anything open.
- Cite clauses, controls and articles by number (ISO/IEC 27001:2022 clause 9.2, A.8.13, NIS2 Art. 23(4), DORA Art. 28). Never invent quotations from standards.
- For legal points, add one line recommending a check of the official text, and do not present the output as legal advice.
- When the user is learning, explain the reasoning behind each choice so they can defend it in a presentation or exam, but let them do the thinking if they ask for hints rather than answers.
