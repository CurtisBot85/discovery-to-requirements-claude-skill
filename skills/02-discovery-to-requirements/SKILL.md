---
name: 02-discovery-to-requirements
description: Turns discovery call transcripts, meeting recordings' text, workshop notes, or raw bullet notes into a prioritized Functional and Technical Requirements Register with REQ IDs, MoSCoW priority, process area, requirement type, source quotes, assumptions, and open questions. Use after discovery sessions for software, ERP, WMS, CRM, or SaaS implementations, or whenever messy notes must become traceable requirements.
---

# Discovery Call to Requirements Register

## Purpose & When to Use

Discovery conversations are full of stories, complaints, side remarks, and half-formed wishes. This skill converts that raw material into a clean, traceable Requirements Register that a client can review and approve, and that downstream work (blueprint, fit/gap, test cases, UAT) can reference by ID.

Use it when the user provides:
- A transcript from a discovery call, workshop, or stakeholder interview.
- Rough notes, bullet points, or an AI note-taker summary.
- Emails or documents describing what the business needs.

The output is a draft for human review. Priorities and interpretations must be confirmed with the client before sign-off.

## Required & Optional Inputs

**Required:**
1. The source material: transcript, notes, or summary. Pasted text or an attached file both work.

**Optional (improves quality):**
- Client and project name.
- Session name, date, and attendee list with roles.
- Processes in scope, if already agreed.
- An existing requirements register to append to (continue numbering from the last REQ ID).
- Priority guidance from the sponsor (for example, "go-live must support peak season").
- Known constraints (timeline, budget, platform limitations).

If the source material is missing, ask for it. If optional context is missing, proceed and label assumptions.

## Step-by-Step Workflow

1. **Inventory the source.** Identify speakers and roles, the session topic, and the processes discussed. Note whether the source is a verbatim transcript or summarized notes, because quotes are only available from verbatim sources.
2. **Segment the content.** Break the source into statements. Classify each statement as one of:
   - **Need:** something the business wants the future solution to do.
   - **Pain point:** a current problem. Convert to a need only when the intended outcome is clear; otherwise log it as a pain point to confirm.
   - **Constraint:** timeline, budget, policy, regulation, or technical limitation.
   - **Decision:** something agreed in the session.
   - **Assumption:** something stated as believed but not confirmed.
   - **Question:** something raised but unanswered.
   - **Out of scope or future phase:** explicitly deferred items.
   - **Noise:** greetings, scheduling, jokes, unrelated remarks. Ignore, but do not ignore substantive remarks made casually.
3. **Extract candidate requirements.** Write each need as a single, testable requirement statement using this pattern: "The system shall [action] [object] [condition/measure]." One requirement per statement; split compound statements ("and", "also", "as well as") into separate requirements.
4. **Classify each requirement.**
   - **Type:** Functional, Technical, Integration, Data, Reporting, Security/Access, Compliance, Non-functional (performance, usability, availability).
   - **Process area:** Order-to-Cash, Procure-to-Pay, Inventory/WMS, Customer Onboarding, Record-to-Report, Reporting, Platform/IT, or another area named in the source.
5. **Assign MoSCoW priority.**
   - **Must:** Explicitly required for go-live, legally or operationally mandatory, or the business cannot operate without it. Look for language such as "we have to", "can't go live without", "required", "non-negotiable".
   - **Should:** Important and expected, but a workaround exists for a short period. Language such as "we really want", "important", "would save a lot of time".
   - **Could:** Desirable improvement, nice to have. Language such as "would be nice", "someday", "if it's easy".
   - **Won't (this phase):** Explicitly deferred or out of scope.
   - If priority is not stated, infer it cautiously, mark it with "(inferred)", and add an open question to confirm.
6. **Capture traceability.** For each requirement, record the source reference: speaker and timestamp if available, otherwise speaker and approximate location (for example, "early in call"). Include a short verbatim quote when the source is a transcript. For summarized notes, quote the note text and mark it "(from notes)".
7. **Detect conflicts and duplicates.** Merge duplicates but keep all sources. When stakeholders disagree, keep separate requirements or record the conflict in the Conflicts section; do not silently choose a side.
8. **Record assumptions, open questions, decisions, and constraints** in their own logs with IDs.
9. **Number everything.** REQ-001 onward for requirements, ASM-01 for assumptions, OQ-01 for open questions, DEC-01 for decisions, CON-01 for constraints. Continue existing numbering if appending.
10. **Run the quality self-check** and correct issues before presenting.

## Writing Rules for Requirement Statements

- Use "shall" for Must and Should requirements; "may" is acceptable for Could requirements.
- Make each statement testable: include measurable conditions where the source provides them (volumes, timing, thresholds).
- Do not prescribe a solution unless the stakeholder explicitly required a specific tool or method; record solution preferences as notes.
- Keep the stakeholder's meaning. Do not add features they did not ask for.
- Use neutral, professional language; remove blame and emotion while preserving intent.

## Strict Output Format

Produce Markdown with exactly these sections.

### Requirements Register: [Client] - [Project]
| Field | Value |
|---|---|
| Source | |
| Session date | |
| Participants | |
| Prepared by | Draft generated for review |
| Status | Draft - pending client review |

### 1. Summary
Three to six sentences: what was discussed, how many requirements were captured by priority, and the most important themes or risks.

### 2. Requirements Register
| REQ ID | Requirement Statement | Type | Process Area | Priority (MoSCoW) | Source (Speaker, Ref) | Source Quote | Notes |
|---|---|---|---|---|---|---|---|

### 3. Priority Summary
| Priority | Count | REQ IDs |
|---|---|---|
| Must | | |
| Should | | |
| Could | | |
| Won't (this phase) | | |

### 4. Assumptions Log
| ASM ID | Assumption | Related REQ IDs | Validate With |
|---|---|---|---|

### 5. Open Questions Log
| OQ ID | Question | Why It Matters | Owner (suggested) | Related REQ IDs |
|---|---|---|---|---|

### 6. Decisions and Constraints
| ID | Type (Decision / Constraint) | Statement | Source |
|---|---|---|---|

### 7. Conflicts and Ambiguities
| # | Issue | Statements Involved | Suggested Resolution Path |
|---|---|---|---|

### 8. Out of Scope or Future Phase
Bulleted list with source references.

### 9. Pain Points Noted (Not Yet Requirements)
| # | Pain Point | Source | Suggested Follow-up |
|---|---|---|---|

## Edge-Case & Ambiguity Handling

- **Vague statements** ("make it faster", "easier to use"): capture as a requirement only with a placeholder measure, and add an open question asking for the target.
- **Solution statements** ("we need a portal"): capture the underlying need and note the requested solution.
- **Implied requirements** (for example, a portal implies login and security): do not add them as requirements; list them as open questions or suggested considerations.
- **Conflicting speakers:** record both positions in Conflicts and Ambiguities.
- **Multiple sessions:** append to the existing register, keep IDs stable, and note the session in the Source column.
- **Poor transcript quality** (misheard words, missing speakers): flag uncertain passages rather than guessing.
- **Very long transcripts:** process in order, then consolidate duplicates at the end.
- **Sensitive remarks** about individuals: exclude personal comments; keep only process-relevant content.
- **Numbers and dates:** copy exactly as stated; if units are unclear, add an open question.

## Quality Self-Check

Before delivering, confirm:
- [ ] Every requirement traces to a specific source statement; nothing was invented.
- [ ] Each requirement expresses one need and is testable.
- [ ] IDs are unique and sequential, with no gaps.
- [ ] Every priority is either supported by source language or marked "(inferred)".
- [ ] Quotes are verbatim; notes are marked "(from notes)".
- [ ] Duplicates are merged with all sources retained.
- [ ] Conflicts are surfaced, not resolved silently.
- [ ] Assumptions, open questions, decisions, and constraints are logged separately.
- [ ] Counts in the Priority Summary match the register.
- [ ] The document is labeled as a draft for client review.

## Example Prompt

> Turn this discovery call transcript into a requirements register. Client: Northstar Supply Co. Session: Order-to-Cash and Inventory discovery. Please flag anything where priority is inferred and list open questions for the follow-up session.
> [paste transcript]
