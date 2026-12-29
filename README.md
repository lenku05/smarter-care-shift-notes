# Process Improvement Proposal: Smarter care shift notes

A business analysis project by Allan Mpaa, 29 December 2026. It proposes a change to how a home care provider records visit notes.

> **This is a concept, not a live service.** The 245-hour saving is an estimate. It has not been measured, and the pilot described below has not been run. The staffing and visit numbers are example figures.

## Summary

**Value proposition.** For home carers who write a note after every visit, smarter shift notes would fill in what the care app already knows and turn a few spoken words into a clear draft. Carers would get more time for the people they support, and managers would get more complete records. The carer still checks and approves every note.

Carers could get back an estimated 245 hours every 4 weeks if each visit note took 2.5 minutes less to write. The proposed service fills in what the care app already knows, lets the carer speak the rest, and uses AI to draft a note that the carer checks and approves.

The recommendation is a small pilot in three steps: prefill first, then voice input, then AI drafting. The 2.5 minutes is an assumption that has not been timed, so the pilot’s first job is to test it.

**Decision needed:** the Registered Manager’s agreement to a two-week baseline study and a pilot with a small group of carers.

## Stage 1: Problem and scope

**Problem statement.** Carers write a note after every visit, on a phone, often as they are about to leave for the next client. The app already holds the client, the visit times and the completed tasks, yet the carer still writes the whole note by hand. This takes time, and notes written in a rush or from memory can miss details.

This is a starting view of the problem. Stage 3 sets out how it would be checked with carers and the office.

**Objective.** Cut the time to write and check a visit note by an average of 2.5 minutes, with no drop in note quality.

| In scope | Out of scope |
| --- | --- |
| Daily visit notes written by carers on the care app | Care plans, assessments and risk assessments |
| Prefill, voice input and AI drafting | AI making decisions about care, risk or safeguarding |
| Carer review and approval of every note | Medication administration records |
| How the office reads and queries notes | Clocking in and out of visits |

## Stage 2: Stakeholders

The Registered Manager and the app provider decide whether this happens; carers decide whether it works.

| Stakeholder | Interest | Power | How to involve them |
| --- | --- | --- | --- |
| Carers | High: they write the notes and stay responsible for what is in them | Low | Observation, interviews, survey, pilot group |
| Care coordinators | High: they read notes, chase gaps and act on concerns | Medium | Interview, sample note review |
| Registered Manager | High: accountable for records and CQC compliance | High | Decision meetings, pilot sponsor |
| App provider | Medium: wants to keep the contract, but bears the build cost | High: only they can change the app | Change request through the manager |
| Clients and families | High: the notes describe their care and they can ask to see them | Medium | Plain-language notice, consultation before the pilot |
| Data protection lead | High: voice and AI add new uses of health data | High: can stop the pilot | Data protection impact assessment (DPIA) before any live data |

## Stage 3: Information gathering

No evidence has been collected on note writing yet, so these five activities come before any build request.

| Technique | What it needs to answer | Output | Status |
| --- | --- | --- | --- |
| Observation | How long does a note take now, from opening it to saving it? | Timed sample of at least 100 visits | To do |
| Interviews | What slows carers down, and what do they leave out? | Causes and workarounds from about 10 carers | To do |
| Survey | How common is the problem? Would carers speak a note aloud? | Response counts by question | To do |
| Document analysis | Which parts of a note repeat data already in the app? | Anonymised review of 50 past notes | To do |
| Provider questions | Can the app prefill notes, and does the provider have voice or AI features planned? | Written answer from the provider | To do |

Use codes such as Carer 1 and C1 throughout. Client names, addresses and care details stay out of the project files.

## Stage 4: Current and future process

The time saving comes from removing repeated writing. The carer’s check stays, because the carer remains responsible for the record.

![Process diagram. Today the carer finishes care tasks, opens a blank note, writes the whole note and saves it. In the future service the note is prefilled, the carer speaks or types only what is new, AI drafts the note, and the carer checks, corrects and approves it before it is saved.](images/process-today-and-future.png)

*Visit note process, today and future. Today's steps are to be confirmed by observation.*

A note is never the way to raise an urgent concern. If something is wrong with a client, the carer still phones the office or emergency services first, then records it.

## Stage 5: Future service concept

The service has three parts, and each one can be switched on separately.

| Part | What it does | What it must not do |
| --- | --- | --- |
| Prefill | Puts the client, visit times and completed tasks into the note | Mark a task as done when the carer has not ticked it |
| Voice input | Turns the carer’s spoken words into text | Record the visit or listen in the background |
| AI drafting | Turns the prefilled data and the carer’s words into a clear note, and flags gaps | Add details nobody gave it, or judge risk or care needs |

### Options considered

| Option | Time saving | Effort for the provider | Main risk |
| --- | --- | --- | --- |
| A. No change | None | None | Notes stay slow and rushed |
| B. Prefill only | Some | Lowest, if the data is already in the app | Carers accept prefilled text without reading it |
| C. Prefill and voice | More | Medium | Noise, accents and privacy in the client’s home |
| D. Prefill, voice and AI drafting | Highest; the basis for 245 hours | Highest | Wrong or invented details in a care record |

**Recommendation: option D, reached through B and C.** Adding one part at a time shows how much each one saves. If AI drafting adds little beyond prefill and voice, the project can stop at option C and avoid the highest risk.

## Stage 6: Requirements

Eight of the twelve draft requirements are musts, and most of those protect the accuracy of the record. Interviews and the provider’s answers may change this list.

| ID | Who | Requirement | Priority | Accepted when |
| --- | --- | --- | --- | --- |
| R1 | Carer | The note opens with client, visit times and completed tasks filled in | Must | All prefilled fields match the visit record in 20 test visits |
| R2 | Carer | Nothing is saved to the record until I approve it | Must | An unapproved draft never appears in the client record |
| R3 | Carer | I can type the whole note myself | Must | A note can be completed with voice and AI switched off |
| R4 | Carer | The AI draft uses only the visit data and my own words | Must | No added details in 50 test notes checked by a coordinator |
| R5 | Carer | Missing information is flagged, not filled in | Must | Every planned gap is flagged in the test notes |
| R6 | Coordinator | I can see who approved a note, when, and any later changes | Must | The history shows name, time and previous version |
| R7 | Client | I can say no to voice or AI being used for my notes | Must | The setting applies to every carer who visits that client |
| R8 | Manager | Client data stays in an approved tool and is not used to train AI | Must | Confirmed in the provider’s contract and the DPIA |
| R9 | Carer | I can speak the note and see the text straight away | Should | Works for carers with a range of accents in the pilot group |
| R10 | Carer | I can finish a note with poor signal | Should | The draft is kept on the phone and sent when signal returns |
| R11 | Carer | Words that suggest a concern prompt me to phone the office | Should | The prompt appears in every scripted test case |
| R12 | Carer | I can start my note while the app finishes saving something else | Could | The note screen stays usable while other actions save |

## Stage 7: Benefits

Each group would gain something different, and the pilot tests each benefit.

| Who | Expected benefit | How the pilot would show it |
| --- | --- | --- |
| Carers | About 2.5 minutes back per visit, or 17.5 minutes a shift | Timed notes, before and after |
| Clients and families | A carer who is less rushed, and notes that reflect their care | Client feedback question |
| Care coordinators | Fewer gaps to chase | Completeness checklist |
| Registered Manager | More complete records to support CQC compliance | Completeness checklist and weekly sample |

### How the 245 hours is worked out

The estimate is 245 carer hours every 4 weeks, from 5,880 visit notes that each take 2.5 minutes less.

```math
\frac{30 \text{ carers} \times 28 \text{ days} \times 7 \text{ visits} \times 2.5 \text{ minutes}}{60} = 245 \text{ hours}
```

| Input | Value | Basis | How to confirm it |
| --- | --- | --- | --- |
| Carers on shift each day | 30 | Example figure | Office rota |
| Days in the period | 28 | Assumes the same cover every day | Office rota, including weekends |
| Visits per carer per shift | 7 | Example figure | Visit report from the app |
| Minutes saved per note | 2.5 | Assumption, not yet timed | Baseline study and pilot |

For one carer, that is 17.5 minutes per shift.

### How the estimate changes

The 245 hours assumes every carer uses the service for every note. Hours saved per 4 weeks fall quickly if either figure is lower.

| Minutes saved per note | All notes | 75% of notes | 50% of notes |
| --- | --: | --: | --: |
| 1.0 | 98 | 74 | 49 |
| 1.5 | 147 | 110 | 74 |
| 2.0 | 196 | 147 | 98 |
| **2.5** | **245** | 184 | 123 |

### What the hours mean

- The saving is time returned to carers in small amounts across a shift. It is not a cut in the wage bill.
- Time spent checking and correcting the draft must be counted, so 2.5 minutes is the saving after the check.
- Provider charges, training and set-up time are not included. They are needed before a full business case.
- Clearer notes should also mean fewer follow-up calls from the office. This benefit has no figure yet.

## Stage 8: Risks and safeguards

The biggest risk is a wrong detail reaching a care record, so every safeguard starts with the carer’s check.

| Risk | What could happen | Safeguard |
| --- | --- | --- |
| AI invents or changes a detail | The next carer acts on a false record | Carer approval on every note; coordinators check a weekly sample |
| Carers approve without reading | Errors pass through and the check means little | Keep drafts short; highlight AI wording; include this in training |
| Voice is overheard | A client’s private information is disclosed | Speak in a private place or type instead; no names aloud |
| Client data is misused | Loss of trust and a data protection breach | DPIA first; approved tool only; agreed deletion date for audio |
| Client or family objects | The client feels recorded or ignored | Explain it in advance; offer a typed note without AI |
| Provider cannot or will not build it | No change to the app | Ask for prefill alone; do not move client data to another tool |
| Saving is smaller than estimated | The effort is not worth the cost | Stop or continue decision after each pilot step |

### Rules this has to meet

- **Care records.** [CQC Regulation 17](https://cqc.org.uk/node/10021/pdf_print) requires a secure, accurate and complete record for each person, made at the time of care.
- **AI in social care.** [Government guidance for England](https://www.gov.uk/government/publications/artificial-intelligence-ai-in-social-care/ai-in-social-care), published on 20 November 2026, is non-statutory. It treats AI text as a first draft, keeps staff responsible for records, and rules out AI decisions on risk, safeguarding or care planning.
- **CQC’s view of AI.** [CQC’s principles](https://www.cqc.org.uk/about-us/transparency/artificial-intelligence-health-social-care-cqcs-role-expectations-plans) include human oversight, trained staff, a DPIA and clear information for the people receiving care.
- **Data protection.** The [ICO’s list](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/examples-of-processing-likely-to-result-in-high-risk) requires a DPIA for innovative technology, including AI, when another high-risk factor applies. This project uses health data about people who may be vulnerable, so plan for one.

## Stage 9: Pilot and next steps

A 10-week study with six volunteer carers would show whether the 2.5 minutes is real. The group size, timings and targets below are proposals for the Registered Manager to agree.

1. **Baseline, 2 weeks.** Time notes as they are written now and score a sample for completeness. Ask clients the feedback question.
2. **Prefill, 2 weeks.** Switch on prefill and repeat the timing.
3. **Voice input, 2 weeks.** Add voice for carers and clients who agree.
4. **AI drafting, 4 weeks.** Add AI drafts, with a coordinator checking a weekly sample. Ask clients the feedback question again at the end.

At the end of each step, the manager decides whether to continue, change or stop.

| Measure | Target | Source |
| --- | --- | --- |
| Time to write and check a note | 2.5 minutes less than baseline | Timed sample |
| Notes with all key details | No lower than baseline | Coordinator checklist |
| Saved notes containing an invented detail | 0 | Weekly sample check |
| Notes written with the new service | At least 75% | App report |
| Pilot carers who want to keep it | At least 5 of 6 | End-of-pilot survey |
| Clients who say their carer had enough time for them | No lower than baseline | Feedback question: “Did your carer have enough time for you today?” |

### Next steps

- [ ] Time 100 visit notes and record the results by carer code
- [ ] Confirm carers on shift and visits per shift with the office
- [ ] Interview about 10 carers and one care coordinator
- [ ] Ask the app provider about prefill, voice and AI drafting, and the cost of each
- [ ] Ask who leads on data protection, and agree who writes the DPIA
- [ ] Update the 245-hour estimate and take the pilot request to the Registered Manager

## Sources

- [AI in social care](https://www.gov.uk/government/publications/artificial-intelligence-ai-in-social-care/ai-in-social-care): Department for Education and Department of Health and Social Care
- [Regulation 17: Good governance](https://cqc.org.uk/node/10021/pdf_print): CQC
- [Artificial intelligence in health and social care](https://www.cqc.org.uk/about-us/transparency/artificial-intelligence-health-social-care-cqcs-role-expectations-plans): CQC
- [Examples of processing likely to result in high risk](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/examples-of-processing-likely-to-result-in-high-risk): ICO
