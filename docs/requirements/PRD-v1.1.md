# Reverse Social — Product Requirements Document

| Field | Value |
| --- | --- |
| Version | 1.1 — expanded beta audience |
| Status | Product scope approved; detailed edge cases identified in Section 12 |
| Owner | Product & Requirements |
| Last updated | 2026-12-25 |
| Intended repository path | `docs/requirements/PRD-v1.md` |
| Audience | Product, System Architecture, AI, Backend, Frontend and Testing |

**Revision 1.1:** D26 amended to include middle-aged corporate professionals alongside university students in beta validation. The MVP feature scope, success targets, participant count and validation duration are unchanged.

## 1. Product definition

### 1.1 Vision

Reverse Social is an AI-powered personal growth platform that helps people clarify their aspirations, develop sustainable habits and make meaningful progress through personalised planning, accountability and reflection.

The product should help people become more intentional and self-sufficient, rather than dependent on the application. Unlike engagement-driven social media, Reverse Social prioritises progress outside the application over time spent inside it.

### 1.2 Problem statement

University students and middle-aged corporate professionals can struggle to translate aspirations into realistic recurring actions. Academic or professional commitments, inconsistent routines and a lack of constructive accountability can make it difficult to sustain progress. Habit trackers can record activity without helping users understand whether their plans are realistic or meaningful.

Reverse Social addresses this by connecting personal goals to user-approved habit plans, simple accountability, reflection and visible progress.

### 1.3 Product objectives

- Help users articulate who they want to become and what they want to achieve.
- Translate aspirations into manageable, measurable habits.
- Encourage accountability without shame, competition or pressure to be perfect.
- Help users reflect on difficulties and adapt their plans.
- Make progress and consistency understandable.
- Validate whether the core experience improves goal clarity and habit consistency before expanding scope.

### 1.4 Product principles

- **User autonomy:** AI recommends; the user decides.
- **Sustainable progress:** Support realistic targets and recovery from missed actions.
- **Low friction:** Onboarding, daily check-ins and reflections should not become burdensome.
- **Meaningful accountability:** Encourage honest self-reporting; evidence is optional.
- **Privacy by design:** Personal goals, reflections and progress are private.
- **Self-sufficiency:** Established habits continue to receive accountability without encouraging compulsive app use.
- **Generic habit engine:** DSA, fitness and journaling are initial examples, not separate product engines.

## 2. Target users and beta scope

### 2.1 Eligibility

The initial beta is restricted to invited participants aged 18 or above from two groups: university students and middle-aged corporate working professionals. Participants must explicitly consent to participation and to AI processing of relevant personal information. Access is free.

Validation will involve 5–10 participants in total across both groups over 2–4 weeks. Recruit from both groups; the exact participant split and operational definition of middle-aged for recruitment remain to be confirmed. This is a formative pilot, not a statistically powered efficacy study. Inclusion of working professionals in beta does not imply additional corporate or enterprise features or a final decision about the long-term target market.

### 2.2 Illustrative personas

These profiles illustrate the approved beta audience; they are not findings from completed user research.

| Persona | Need | Relevant habit examples |
| --- | --- | --- |
| Career-focused student | Build consistent skills despite academic demands | DSA problem practice |
| Student balancing well-being and coursework | Establish a sustainable routine that fits changing schedules | Exercise or walking |
| Reflective student | Understand personal aspirations and track an existing or new routine privately | Paper or digital journaling |
| Middle-aged corporate professional | Build sustainable personal and professional routines around work and other commitments | Regular exercise, reading, professional learning or journaling |

A user may combine these needs and define habits outside these examples.

### 2.3 Core loop

Goals → AI-recommended, user-approved plan → Daily check-in → Weekly reflection → Simple progress view → User-approved adjustments as needed.

## 3. MVP scope and prioritisation

All in-scope requirements below are part of the approved beta baseline unless explicitly described as optional or deferred.

| Capability | MVP priority and scope |
| --- | --- |
| Access and onboarding | Required: invited adult participants from either approved beta group, consent, concise onboarding with optional deeper conversation |
| Goals and habits | Required: multiple goals, standalone or goal-linked habits, flexible scheduling, generic tracking types and lifecycle |
| Planning | Required: personalised recommendations, user approval, manual creation/editing and AI failure fallback |
| Daily accountability | Required: four check-in states, optional explanations, seven-day retrospective logging, journal accountability preferences |
| Optional evidence | Required capability; user participation optional. Journal entry upload for acknowledgement only, with no AI reading and no retained evidence |
| Reflection | Available and strongly encouraged weekly; participation optional |
| Progress | Required: simple progress dashboard, consistency indicators and established/needs-attention states |
| Habit capacity | Required: initial limit of five, consistency-based expansion and warning-based override |
| Reminders | Required capability: one consolidated daily and one weekly reflection reminder; user-configurable |
| Privacy, safety and reliability | Required release conditions |
| Beta evaluation | Required: consent-based measurement and participant feedback |

### 3.1 Explicitly out of scope

- Personalised visual progress trackers based on interests or passions (e.g., puzzle-based trackers), gamification, rewards and streak counters.
- Social feeds, communities, leaderboards, public profiles, competitive rankings and other social interaction features.
- An always-available AI coach or general-purpose chatbot.
- Reading, analysing or providing AI feedback on journal entries.
- Personalised articles, Substack links and motivational content recommendations.
- Habit-specific reminders.
- Wearables and third-party application integrations.
- Subscriptions, payments or monetisation functionality.

Post-MVP ideas require separate prioritisation after beta validation; inclusion here is not a delivery commitment.

## 4. User journeys

### 4.1 First-time experience

1. An eligible invited participant authenticates and provides the required beta and AI processing consent.
2. The user completes a concise conversational onboarding, optionally continuing into deeper reflection.
3. The user identifies goals and up to five initial habits, with relevant tracking and accountability preferences.
4. The AI recommends a plan with realistic actionable targets based on the user's inputs.
5. The user reviews the plan, gives feedback and accepts, modifies or rejects recommendations.
6. An approved plan becomes active; the user can also use manual planning if AI fails.

### 4.2 Daily experience

1. The user sees the habits and targets relevant to the current day or week, plus current progress.
2. The user records completion, partial completion or an intentional skip, optionally explaining difficulties.
3. For journaling, the user follows their selected acknowledgement preference.
4. The user receives at most one consolidated daily reminder covering pending habits, when enabled.
5. The user may correct recent records within the approved retrospective window.

### 4.3 Weekly experience

1. The user views weekly performance against planned targets and consistency over time.
2. A reflection reminder encourages the user to reflect on successes, barriers and target manageability.
3. The AI recommends adjustments using recorded check-ins and reflection responses.
4. The user accepts, modifies or rejects individual recommendations. If reflection is skipped, the existing plan continues.
5. Progress indicators and habit capacity eligibility reflect the approved consistency rules.

### 4.4 Ongoing habit management

The user may create or edit goals and habits, pause or resume a habit, and archive a goal or habit. Habits can become established, remain active and continue receiving accountability, or move to Needs attention if consistency declines. Additional habit slots become available with sustained consistency; the user may override the recommendation after a warning.

## 5. Functional requirements and acceptance criteria

Each requirement has a stable identifier. Acceptance criteria describe observable behaviour, not implementation technologies.

### 5.1 Access and onboarding

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-01 | Restrict beta access to eligible invited participants. | An invited adult from either approved beta group who provides required consent can access the beta; an ineligible or non-consenting person cannot participate. Participants are not charged. |
| FR-02 | Provide concise, conversational onboarding with optional depth. | Before personalised plan generation, collect the user's goals or aspirations, desired habits, current experience and consistency, available time and preferred frequency. Deeper questions concerning motivations, personality and lifestyle are optional; declining them does not prevent plan generation. |
| FR-03 | Support up to five initial habits. | The user can select no more than five habits during onboarding. Additional habit eligibility and overrides apply after onboarding, as specified in Section 6.3. |
| FR-04 | Collect relevant habit tracking preferences. | Habit setup captures the selected tracking type, target, schedule and relevant accountability preference. Journal setup asks paper versus digital and how completion should be acknowledged. |

### 5.2 Goal management

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-05 | Allow multiple personal goals. | A user can express multiple desired outcomes and edit or archive goals as aspirations evolve. |
| FR-06 | Support goal-linked and standalone habits. | Multiple habits can contribute to a goal; a habit can also exist without a goal. |
| FR-07 | Separate goals from recurring actions. | The product distinguishes desired outcomes from measurable habits and presents their relationship clearly. |

### 5.3 Habits and scheduling

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-08 | Provide a generic habit engine supporting completion, quantity and duration tracking. | Users can create a Yes/No habit, a measurable quantity target and a duration target without requiring a separate engine for each subject. Targets are interpretable in the relevant units. |
| FR-09 | Support three scheduling modes. | A user can choose daily actions, specific days of the week or flexible weekly targets. Unscheduled days do not count as missed commitments; flexible weekly targets are evaluated at week end. |
| FR-10 | Allow editing, pausing, resuming and archiving habits. | Users can edit targets or frequency, suspend tracking during pauses, resume tracking and archive a habit without losing history. Past completion records and original targets remain unchanged by prospective plan edits. |
| FR-11 | Enforce initial capacity and support subsequent growth. | After onboarding, the system unlocks one additional habit following each qualifying two-week period. Adding beyond the current recommended capacity is possible after the user acknowledges a supportive warning. |

Examples (not prescribed targets):

| Habit | Tracking type | Example schedule |
| --- | --- | --- |
| Journaling | Completion | Daily |
| DSA practice | Quantity (problems) | Flexible weekly |
| Exercise | Duration (minutes) | Selected days |

### 5.4 AI-assisted planning

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-12 | Generate a personalised initial plan. | Recommendations consider stated aspirations, habits, current consistency, experience, time availability and preferences. The plan is ongoing and includes actionable weekly targets. |
| FR-13 | Require explicit user approval before applying AI recommendations. | The user can review, modify, accept or reject recommendations, including individual proposed changes. Unapproved AI output does not change active targets or schedules. |
| FR-14 | Support prospective manual and AI-approved plan edits. | Users can manually edit plans at any time; approved changes take effect the following local day. Prior targets and completion records are preserved. |
| FR-15 | Preserve core functionality when AI is unavailable. | Users can retry a failed request or manually create/edit habits. Existing approved plans, check-ins and progress remain usable and unchanged after an AI failure. |
| FR-16 | Restrict AI interactions to approved workflows. | AI is used for personalised onboarding, initial planning, refinement based on feedback and weekly reflection/adjustments. No general-purpose coach is provided in beta. Any human-assisted AI planning used during validation must respect the same approval, consent and privacy requirements. |

### 5.5 Daily check-ins and accountability

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-17 | Provide the four approved check-in states. | Scheduled targets can be Completed, Partially completed, Skipped or Not logged. An intentional skip is distinct from no recorded response. Partial quantity or duration progress is measurable. |
| FR-18 | Capture optional explanations. | A user can submit a reason or note about missed or partial progress, but an explanation is not required to complete a check-in. Relevant responses can inform weekly reflection. |
| FR-19 | Support retrospective logging and corrections. | Users can log or correct completion for the previous seven days. Records outside this window cannot be retrospectively edited through this feature. An edit updates the associated progress rather than creating duplicate credit. |
| FR-20 | Offer journal-specific acknowledgement preferences. | For paper or digital journaling, a user may choose self-reported Yes/No completion or optional entry upload. A user who does not share an entry is still able to self-report completion. |
| FR-21 | Process journal evidence solely for acknowledgement. | An uploaded journal entry is not read or analysed by AI, used for feedback or treated as proof of content quality. After acknowledgement the evidence is discarded; only the completion record remains. Journal content is not available for subsequent AI planning or reflection. |

### 5.6 Weekly reflection

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-22 | Provide a short AI-guided weekly reflection. | The flow covers what went well, barriers to progress, target manageability and what should change. It considers relevant check-in data and user responses when available. |
| FR-23 | Encourage reflection without making it a prerequisite. | A user may skip reflection and continue the existing plan. No punishment, locked functionality or automatic plan change results from skipping. |
| FR-24 | Present recommended changes for user review. | The user can approve, modify or reject individual recommendations. Approved changes follow FR-14; declined changes leave existing targets unchanged. |

### 5.7 Progress and habit establishment

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-25 | Provide a simple progress view. | The user can see completion rate, actual effort versus planned weekly targets, consistency trends across weeks and habit establishment status. No streaks, gamified rewards or competitive rankings are shown. |
| FR-26 | Calculate progress deterministically. | Completed, partial, skipped and unlogged targets contribute according to Section 6.2. Paused and unscheduled targets are excluded. Excess effort on one target cannot offset another missed target. |
| FR-27 | Identify established habits. | A habit meeting at least 80% target achievement across four consecutive qualifying weeks receives a green Established indication. The meaning of the indicator is communicated in text as well as colour, consistent with accessibility requirements. |
| FR-28 | Identify declining consistency in established habits. | If an established habit falls below 80% for two consecutive weeks, show Needs attention and suggest reviewing its targets during reflection. Historical achievements are retained; no penalties apply. |
| FR-29 | Continue accountability for established habits. | Establishment does not automatically archive a habit or remove its check-ins, tracking or applicable reminders. The user can continue monitoring it. |

### 5.8 Reminders

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-30 | Provide a consolidated daily check-in reminder. | When enabled, one daily reminder at the selected local time covers pending habits rather than sending one reminder per habit. |
| FR-31 | Provide one weekly reflection reminder. | When enabled, one weekly reminder encourages reflection at the user's configured time without requiring completion. |
| FR-32 | Provide reminder controls and supportive language. | Users can disable or reschedule reminders. Messages avoid guilt, shame, pressure and punitive wording. Per-habit reminders are out of scope. |

### 5.9 Privacy, safety and beta feedback

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-33 | Keep personal information private and isolated. | Other participants cannot access a user's goals, habits, check-ins, reflections, plans or progress. No public sharing or social functionality is provided. |
| FR-34 | Provide permanent account and personal-data deletion. | A user can request permanent deletion of their account and associated personal data. The implementation must meet the deletion requirement across applicable storage and processing systems. |
| FR-35 | Obtain appropriate consent and disclose AI processing. | Beta participation and AI processing are explicitly consented to. Users are informed when their information is processed by AI. Beta feedback and product analytics are collected only with explicit consent. |
| FR-36 | Prohibit use of personal data for AI model training. | Neither the product nor selected AI processing arrangements may use participants' personal data to train AI models. Journal evidence is excluded from AI processing entirely. |
| FR-37 | Enforce AI safety and respect autonomy. | Recommendations avoid medical diagnosis, treatment instructions, extreme fitness targets, unhealthy productivity expectations and shaming. They are not presented as professional advice; serious physical or mental health concerns prompt appropriate encouragement to seek professional support. |
| FR-38 | Support the approved beta evaluation process. | The team can collect consented baseline, optional in-beta and exit feedback and evaluate the success metrics in Section 9 without collecting journal content. |

## 6. Business rules

### 6.1 Time, plans and history

- Weeks run from Monday through Sunday and use the user's local timezone.
- Scheduling, check-ins and reminders use that local timezone.
- A user's first incomplete week contributes to progress reporting but is excluded from habit establishment and additional habit eligibility.
- AI-proposed plan changes require explicit approval; manual or approved plan changes take effect from the next local day.
- Historical scheduled targets and completion records must not be retrospectively rewritten by a plan change. The approved seven-day completion correction feature is the exception for correcting recorded effort, not historical target definitions.
- A paused habit is excluded from completion calculations while paused. An archived habit preserves its history.
- A flexible weekly target is finalised for performance assessment at the end of the week. During the week, the product can show actual effort accumulating towards that target.

### 6.2 Progress calculation

Term definitions:

- **Target:** A scheduled completion commitment for a daily, specific-day or flexible weekly habit.
- **Actual effort:** The user's recorded achievement in the relevant unit.
- **Achievement credit:** The numeric contribution of an eligible target to completion rate; bounded from 0 to 1.
- **Eligible target:** A scheduled target that is not excluded because it was paused or unscheduled.

For measurable quantity and duration targets:

```text
achievement_credit = min(actual_effort / planned_target, 1)
```

| Result | Credit |
| --- | ---: |
| Completed | 1.00 |
| Partially completed | Actual effort / planned target, capped at 1.00 |
| Skipped | 0.00 |
| Not logged | 0.00 |
| Unscheduled or paused | Excluded |

For completion-based Yes/No habits, a completed target has credit 1 and an uncompleted target has credit 0. A proportion for partial completion cannot be inferred from a binary response; see Section 12.

For a set of eligible targets with a nonzero count:

```text
completion_rate (%) = 100 × sum(achievement_credits) / count(eligible_targets)
```

This is the direct operational expression of the approved proportional-credit and exclusion rules. Do not cap or erase the actual effort displayed when a user exceeds a target; cap only the achievement credit used for completion-rate calculations.

Example: a user completes a target of 3 DSA problems, completes 15 of 30 planned exercise minutes, skips one scheduled journal entry, and has one paused habit. The rate is (1 + 0.5 + 0) / 3 × 100 = 50%. The paused target is excluded.

A flexible weekly goal of 15 problems with 12 recorded by Sunday receives 80% achievement credit for that weekly target. A weekly goal of 15 problems with 18 recorded receives 100% credit; actual effort remains 18.

Do not assign an artificial 0% or 100% rate to a period containing no eligible targets. Its treatment for consecutive-week eligibility remains a clarification in Section 12.

### 6.3 Additional habit capacity

- During onboarding, the maximum is five habits.
- After onboarding, the recommended capacity grows by one additional habit for each qualifying period of two consecutive weeks with at least 80% overall target completion.
- Each subsequent automatic unlock requires another qualifying two-week period; the same qualifying period must not be credited twice.
- The first incomplete week cannot contribute to eligibility.
- A user who wants to exceed the recommended capacity may proceed after acknowledging a non-judgmental warning. The warning must communicate that adding commitments prematurely may make consistency harder, not prevent the user's choice.
- No fixed lifetime maximum was approved.
- Edge cases for the relationship between overrides, paused/archived habits and unlock accounting are identified in Section 12.

### 6.4 Establishment and regression

| Status | Approved rule |
| --- | --- |
| Not yet established | Habit has not satisfied the establishment condition. |
| Established | At least 80% habit target achievement for four consecutive qualifying weeks; represented by a green visual indication. |
| Needs attention | Established habit has fallen below 80% for two consecutive weeks; suggest review in weekly reflection. |

The consecutive-week threshold is interpreted as meeting the stated threshold in each qualifying week, rather than allowing a high-performing week to compensate for a low-performing one. This is consistent with the approved no-compensation and consistency principles.

Establishment is a product indicator of observed consistency, not a claim that the habit has become automatic or that the service is clinically effective. No status transition may remove historical achievements or penalise the user.

## 7. Non-functional requirements

| ID | Area | Approved beta requirement / acceptance evidence |
| --- | --- | --- |
| NFR-01 | Performance | Standard actions complete within 2 seconds under normal beta conditions. Verify representative onboarding, habit-management, check-in and dashboard actions. |
| NFR-02 | AI responsiveness | Plan generation completes within 30 seconds under normal conditions. Verify during beta-load testing and demonstrate retry/fallback behaviour when AI is unavailable. |
| NFR-03 | Security | Require authentication, encrypted communication and strict user data isolation. Test that one participant cannot read or modify another participant's data. |
| NFR-04 | Reliability | No loss of acknowledged check-ins or approved plans. Verify persistence and recovery behaviour, including during interruptions. |
| NFR-05 | Usability | Responsive, mobile-friendly interface. Test core journeys on mobile and desktop layouts. |
| NFR-06 | Accessibility | Target WCAG 2.2 AA. Verify core workflows for keyboard navigation, accessible labels, readable contrast and progress state indicators that do not rely solely on colour. |
| NFR-07 | Capacity | Support at least 10 concurrent beta users under normal conditions. |
| NFR-08 | Cost | No paid subscriptions required from participants during validation. |

Technical test environments, latency measurement methodology and operational controls must be specified by the Architecture and Testing workstreams without weakening these product targets.

## 8. Cross-cutting privacy and AI constraints

- Collect necessary personal information to support the approved workflows; do not make deeper personal disclosure or journal upload a condition of participation or completion.
- Inform users about AI processing and obtain required consent before processing their information.
- Keep personal data isolated; no social sharing or peer visibility.
- Do not use personal data for AI model training. AI provider or human-assisted processing arrangements must be evaluated against this requirement before use.
- Use journal evidence for acknowledgement only. Do not retain the content after acknowledgement, analyse it, send it to an AI model or include it in analytics.
- Beta feedback and product analytics require explicit consent; non-consented analytics are not part of validation data.
- Users retain control of goals, habit targets and approved plan changes. AI output must not bypass product validation, privacy or capacity rules.
- Do not present the product as a medical, mental health or professional advisory service. Do not recommend dangerous exercise or unhealthy behaviour and do not use shame or guilt to motivate users.
- Do not optimise for session duration, compulsive usage or dependency.

## 9. Success metrics and beta validation

### 9.1 Validation hypotheses

- Participants from both beta groups can complete onboarding and approve a manageable action plan.
- Daily accountability and weekly reflection are sufficiently useful to sustain participation.
- Participants report clearer aspirations and improved consistency.
- The experience supports autonomy without overwhelming participants or creating unhealthy pressure or dependence.

### 9.2 Approved success targets

| ID | Metric | Target |
| --- | --- | ---: |
| MET-01 | Onboarding completion | ≥80% |
| MET-02 | Initial plan approval | ≥80% |
| MET-03 | Scheduled check-in participation | ≥70% |
| MET-04 | Weekly reflection participation | ≥60% |
| MET-05 | Users reporting improved goal clarity | ≥70% |
| MET-06 | Users reporting improved consistency | ≥70% |

Check-in participation is distinct from habit target achievement: recording an honest skip or partial result constitutes participation, not necessarily successful completion of the habit.

These thresholds are preliminary validation targets. With 5–10 participants, results should include observed counts and sample sizes alongside percentages. Do not treat small-sample results as a statistical proof of effectiveness. Where consent and sample size allow, note qualitative differences between students and working professionals; avoid drawing statistically significant cohort comparisons from this pilot.

### 9.3 Validation process

| Stage | Activities |
| --- | --- |
| Before beta | Recruit eligible invited participants from both groups, obtain consent and assess baseline goal clarity and existing habit consistency. |
| During beta (2–4 weeks) | Measure consented core-loop participation; invite optional feedback about usability, recommendations, barriers and manageable targets. |
| After beta | Collect an exit survey and short participant interview. Compare self-reported clarity and consistency with baseline and evaluate whether users felt overwhelmed, pressured or dependent on the product. |

Exact survey items, measurement denominators and treatment of non-response need confirmation in the beta measurement protocol. Report only consented data, identify missing observations and distinguish observed completion from self-reported improvement.

### 9.4 Evaluation and release acceptance

Before inviting participants, test all in-scope functional acceptance criteria, non-functional targets, privacy requirements and AI safety constraints. In particular, demonstrate that:

- An eligible participant from either beta group can complete the core loop from onboarding through weekly reflection using any approved tracking or scheduling type.
- Users can choose not to upload journal evidence and uploaded evidence is discarded without AI processing.
- AI failures and rejected recommendations cannot corrupt existing plans or tracking.
- Scheduling, corrections and progress respect the business rules in Section 6.
- Access is private; participants can request permanent deletion.
- Reminders and reflection respect user preferences and autonomy.
- Beta participation and analytics consent can be handled correctly.

The four-week establishment behaviour and two-week regression behaviour may need scenario-based testing independent of the pilot duration because not every pilot participant will have sufficient elapsed time to exhibit both states.

The product owner reviews qualitative feedback alongside metric results when deciding whether to iterate on the core loop or consider deferred features. Meeting numeric targets is not automatic approval of additional scope.

## 10. User story coverage

| ID | As a user, I want to… | So that… | Requirement references |
| --- | --- | --- | --- |
| US-01 | Explain my aspirations in a short onboarding | I can start without spending excessive time answering questions | FR-01–04 |
| US-02 | Define goals and connect them to habits | My daily actions support meaningful outcomes | FR-05–09 |
| US-03 | Review and personalise AI suggestions | My plan is achievable and under my control | FR-12–16 |
| US-04 | Track habits using Yes/No, quantities or time | I can measure different types of personal growth | FR-08–09, FR-17 |
| US-05 | Record partial progress or a missed target honestly | I can reflect without needing to pretend I was perfect | FR-17–19 |
| US-06 | Choose how to acknowledge journaling | I can maintain accountability while preserving my privacy | FR-04, FR-20–21 |
| US-07 | Reflect on my week and adjust future targets | I can learn from barriers without losing prior progress | FR-14, FR-22–24 |
| US-08 | See my progress and established habits | I understand consistency without competitive rewards | FR-25–29 |
| US-09 | Add, pause, resume, edit or archive habits | My plans can adapt to changes in my schedule and priorities | FR-10–11, FR-14 |
| US-10 | Choose when to receive reminders | The application supports me without constant notifications | FR-30–32 |
| US-11 | Manage my consent and personal data | I can use the product with confidence in my privacy and autonomy | FR-33–38 |

Acceptance criteria for each story are the combined criteria of its referenced functional requirements.

## 11. Engineering handoff and boundaries

This PRD specifies product behaviour, not a technology stack or system architecture.

- The System Architecture workstream owns component boundaries, technology choices, data models, APIs, deployment, security implementation and technical design.
- The AI workstream owns recommendation design and evaluation within the defined interaction, consent and safety boundaries.
- Deterministic application logic must handle permissions, validation, scheduling and progress calculations. AI output must not directly control these decisions.
- Backend, Frontend and Testing workstreams should refer to the stable requirement identifiers in implementation and test documentation.
- The project-level engineering preference for a modular monolith and avoiding unnecessary multi-agent designs remains guidance for the System Architecture workstream; it is not a new architecture selection made by this PRD.
- Changes to the approved scope or behaviour must be reviewed with Product & Requirements and reflected in version-controlled documentation before implementation.

## 12. Detailed clarification register

The 30 product decisions are approved. The following narrower edge cases were not explicitly decided during that discussion. They are recorded to prevent engineering from silently inventing rules. Obtain Product approval before implementing behaviour that depends on them; unaffected design and implementation can proceed.

| ID | Clarification | Affected requirements |
| --- | --- | --- |
| CL-01 | For a Yes/No habit, should Partial be unavailable or should the user explicitly specify partial credit? No fractional value can be inferred from a binary response. | FR-08, FR-17, FR-26 |
| CL-02 | How should a flexible weekly target be handled if a habit is started, paused, resumed, archived or its target is changed partway through the week? How are target credit and weekly history preserved in that case? | FR-09–10, FR-14, FR-26 |
| CL-03 | Should weeks with no eligible targets interrupt or pause consecutive-week qualification? How should subsequent re-establishment after Needs attention work? | FR-11, FR-27–28 |
| CL-04 | Do paused habits count towards the recommended active-habit capacity, and how do override additions affect future automatic unlock eligibility? | FR-10–11 |
| CL-05 | How should retrospective corrections affect an already-applied unlock or status transition, and how should changing timezone affect historical day/week assignments? | FR-11, FR-19, FR-27–28 |
| CL-06 | What happens to linked habits when their goal is archived? Whether a habit may link to more than one goal was not decided. | FR-05–06 |
| CL-07 | What reminder channel(s) and exact weekly timing controls are appropriate for beta? The daily/weekly frequency and ability to disable or reschedule are approved. | FR-30–32 |
| CL-08 | Define beta metric denominators, consent-aware event collection, baseline/exit survey items and handling of dropouts and unanswered questions before validation starts. | FR-35, FR-38 |
| CL-09 | Determine acceptable evidence file formats, acknowledgement failure behaviour and technical deletion verification, including temporary data and backups. Confirm permanent account-deletion process with Architecture. No evidence content may be retained after acknowledgement. | FR-20–21, FR-34, FR-36 |

The precise handling of these cases remains open; this register is not an expansion of MVP scope. The project owner should also compare the baseline against the original PRD v1.0 if that document becomes available, since its complete text was not available during consolidation. Do not reinstate deferred features by default.

## 13. Approved decision traceability

Every decision approved in the Product & Requirements discussion is mapped below. Descriptions are consolidated, not new proposals.

| Decision | Approved outcome | Requirement / section |
| --- | --- | --- |
| D01 | Mandatory goals, habits, experience/consistency, time and preferred frequency; optional deeper conversation | FR-02 |
| D02 | Initial limit of five habits; later expansion based on consistency | FR-03, FR-11 |
| D03 | Users can override the expansion recommendation after a warning | FR-11, §6.3 |
| D04 | Paper/digital journal preference, optional evidence or self-report; no AI reading in beta | FR-04, FR-20–21 |
| D05 | Discard evidence after acknowledgement; retain completion record only | FR-21 |
| D06 | Daily, specific days and flexible weekly scheduling | FR-09 |
| D07 | Ongoing AI plan with weekly targets and approved adjustments | FR-12–14, FR-24 |
| D08 | Completed, partial, skipped and not logged; optional explanations | FR-17–18 |
| D09 | Seven-day retrospective logging and correction | FR-19 |
| D10 | Strongly encouraged but optional weekly reflection | FR-22–24 |
| D11 | Simple progress view; personalised visual trackers deferred | FR-25, §3.1 |
| D12 | Established after at least 80% achievement for four consecutive weeks; continued accountability | FR-27, FR-29 |
| D13 | Needs attention after two consecutive weeks below 80%; preserve history, suggest review | FR-28 |
| D14 | Edit, pause, resume and archive habits; preserve history | FR-10 |
| D15 | One consolidated daily reminder and one weekly reflection reminder; configurable | FR-30–32 |
| D16 | AI limited to onboarding, planning/refinement and weekly reflection | FR-16 |
| D17 | Manual planning fallback, retry and no automatic overwrites | FR-15 |
| D18 | Multiple goals, multiple associated habits, standalone habits, editing and archiving goals | FR-05–07 |
| D19 | Private data, deletion, no model training, consented feedback/analytics and AI disclosure | FR-33–36 |
| D20 | AI safety, non-judgmental recommendations and user autonomy | FR-37, §8 |
| D21 | Approved beta success thresholds | MET-01–06 |
| D22 | One additional habit per qualifying two-week period at 80% overall completion; override permitted | FR-11, §6.3 |
| D23 | Proportional credit; exclude paused/unscheduled; no cross-target overachievement compensation | FR-26, §6.2 |
| D24 | Monday–Sunday, local timezone, exclude first incomplete week from qualification | §6.1, §6.3–6.4 |
| D25 | Manual edits allowed; explicit AI approval; next-day changes, preserved history and individual rejection | FR-13–14, FR-24 |
| D26 | Invited adult university students and middle-aged corporate working professionals, consent and free beta (amended in v1.1) | FR-01, FR-35, §2.1 |
| D27 | Completion-based, quantity-based and duration-based tracking | FR-08 |
| D28 | Approved non-functional requirements | NFR-01–08 |
| D29 | Baseline, optional in-beta and exit feedback including pressure and dependency | FR-38, §9.3 |
| D30 | Scope freeze and explicit post-MVP exclusions | §3.1 |

---

**End of PRD v1.1 — approved MVP baseline with expanded beta audience**
