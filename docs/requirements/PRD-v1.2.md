# Reverse Social — Product Requirements Document

| Field | Value |
| --- | --- |
| Version | 1.2 — product clarifications resolved |
| Status | Product requirements approved; CL-01–09 and consent/recruitment policies resolved; technical release gates remain |
| Owner | Product & Requirements |
| Last updated | 2026-12-25 |
| Intended repository path | `docs/requirements/PRD-v1.md` |
| Audience | Product, System Architecture, AI, Backend, Frontend and Testing |

**Revision 1.1:** D26 amended to include middle-aged corporate professionals alongside university students in beta validation.

**Revision 1.2:** CL-01–08 resolved under delegated Product authority; CL-09, AI consent withdrawal and recruitment criteria explicitly approved by the product owner. The MVP core loop, participant count, duration, success thresholds and non-functional targets remain unchanged. Local file selection replaces journal upload; no new paid services are authorised.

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

The initial beta is restricted to invited university students aged 18 or above and corporate working professionals aged 40–60 inclusive. Eligibility is self-declared; no identity, age-verification or employment documents are required. Initial participation requires explicit beta and AI-processing consent. Access is free and voluntary. A participant who later withdraws AI consent may continue in manual-only mode while beta participation consent remains active (Section 8).

Validation will involve 5–10 participants in total across both groups over 2–4 weeks. Recruit approximately equal representation (as close to an even split as practical); there is no minimum existing habit consistency. This is a formative pilot, not a statistically powered efficacy study. Inclusion of working professionals in beta does not imply additional corporate or enterprise features or a final decision about the long-term target market.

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
| Optional evidence | Required capability; user participation optional. Local journal-file selection for acknowledgement only; no upload, content reading, transmission or retention |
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
3. For journaling, the user self-reports completion or optionally selects a local file for acknowledgement; no file is uploaded.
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
| FR-01 | Restrict initial beta access to eligible invited participants. | An invited university student aged 18+ or corporate professional aged 40–60 who provides initial required consent can participate free of charge; eligibility is self-declared. Initial entry without required consent is denied. Existing participants withdrawing AI consent may continue manually with active beta consent, under FR-35. |
| FR-02 | Provide concise, conversational onboarding with optional depth. | Before personalised plan generation, collect the user's goals or aspirations, desired habits, current experience and consistency, available time and preferred frequency. Deeper questions concerning motivations, personality and lifestyle are optional; declining them does not prevent plan generation. |
| FR-03 | Support up to five initial habits. | The user can select no more than five habits during onboarding. Additional habit eligibility and overrides apply after onboarding, as specified in Section 6.3. |
| FR-04 | Collect relevant habit tracking preferences. | Habit setup captures the selected tracking type, target, schedule and relevant accountability preference. Journal setup asks paper versus digital and how completion should be acknowledged. |

### 5.2 Goal management

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-05 | Allow multiple personal goals. | A user can express multiple desired outcomes and edit or archive goals as aspirations evolve. |
| FR-06 | Support goal-linked and standalone habits. | Multiple habits can contribute to a goal; each habit links to at most one active goal or remains standalone. Archiving a goal detaches active associations without pausing, archiving or deleting linked habits; historical associations and progress remain intact. |
| FR-07 | Separate goals from recurring actions. | The product distinguishes desired outcomes from measurable habits and presents their relationship clearly. |

### 5.3 Habits and scheduling

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-08 | Provide a generic habit engine supporting completion, quantity and duration tracking. | Users can create a Yes/No habit, a measurable quantity target and a duration target without requiring a separate engine for each subject. Targets are interpretable in the relevant units. |
| FR-09 | Support three scheduling modes. | A user can choose daily actions, specific days of the week or flexible weekly targets. Unscheduled and paused days are excluded. A measurable flexible weekly target is prorated using approved active daily shares, then assessed once at week end (Section 6.2). |
| FR-10 | Allow editing, pausing, resuming and archiving habits. | Users can edit targets or frequency, suspend tracking during pauses, resume tracking and archive a habit without losing history. Changes apply prospectively. Incompatible tracking type or measurement-unit changes require a replacement habit; past completion records and historical target versions remain intact. |
| FR-11 | Enforce initial capacity and support subsequent growth. | Only active habits count against recommended capacity. After onboarding, one additional slot is earned for each qualifying non-overlapping two-week period. Adding or resuming above the recommendation requires acknowledging a supportive warning; overrides do not create permanent capacity or revoke earned slots. |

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
| FR-15 | Preserve core functionality when AI is unavailable or consent is withdrawn. | A user with active AI consent can retry a failed request or manually create/edit habits. Existing plans, manual tracking and progress remain usable after AI failure or AI consent withdrawal; AI retries are blocked without active consent. |
| FR-16 | Restrict AI interactions to approved workflows. | With active AI consent, AI is used for personalised onboarding, initial planning, refinement and weekly reflection/adjustments. No general-purpose coach is provided. Human-assisted AI planning follows the same consent, approval and privacy rules. |

### 5.5 Daily check-ins and accountability

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-17 | Provide applicable check-in states by tracking type. | Binary habits support Completed, Skipped and Not logged, never Partial. Quantity and duration habits additionally support Partially completed with measured effort. Intentional skips and unlogged targets remain distinct. |
| FR-18 | Capture optional explanations. | A user can submit a reason or note about missed or partial progress, but an explanation is not required to complete a check-in. Relevant responses can inform weekly reflection. |
| FR-19 | Support retrospective logging and corrections. | Users can log or correct completion for the previous seven days. Corrections update the original target and recalculate affected progress and current consistency status without duplicate credit or revocation of earned capacity; original target definitions and historical status-transition records are preserved. |
| FR-20 | Offer journal-specific acknowledgement preferences. | For paper or digital journaling, users may choose self-reported Yes/No completion or optional local entry-file selection. Users can always self-report, including after cancellation or validation failure. |
| FR-21 | Acknowledge optional journal-file selection without uploading or reading content. | A local file selection accepts PDF, JPEG, PNG or TXT up to 10 MB (10,000,000 bytes) using local metadata validation only. File bytes, names and other file metadata are not transmitted, read for content, retained or included in analytics, logs, backups or AI input. Only the normal completion record persists. Acknowledgement does not verify content quality or prove completion. |

### 5.6 Weekly reflection

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-22 | Provide a short AI-guided weekly reflection. | With active AI consent, the flow covers successes, barriers, target manageability and desired changes, considering relevant check-ins and user responses. Without AI consent, the AI-guided workflow is disabled; manual habit management and tracking continue. |
| FR-23 | Encourage reflection without making it a prerequisite. | A user may skip reflection and continue the existing plan. No punishment, locked functionality or automatic plan change results from skipping. |
| FR-24 | Present recommended changes for user review. | The user can approve, modify or reject individual recommendations. Approved changes follow FR-14; declined changes leave existing targets unchanged. |

### 5.7 Progress and habit establishment

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-25 | Provide a simple progress view. | The user can see completion rate, actual effort versus planned weekly targets, consistency trends across weeks and habit establishment status. No streaks, gamified rewards or competitive rankings are shown. |
| FR-26 | Calculate progress deterministically. | Apply Section 6.2: binary 0/1 credit, measurable proportional credit, prorated flexible weekly targets and one eligible assessment for each such target. Exclude paused and unscheduled targets; never transfer excess effort to other missed targets. |
| FR-27 | Identify and re-establish habits. | A habit meeting at least 80% target achievement in each of four consecutive eligible weeks receives a green Established indication with a text label. Empty weeks pause qualification; Needs attention habits re-establish using the same four-week rule. |
| FR-28 | Identify declining consistency in established habits. | If an established habit falls below 80% for two consecutive eligible weeks, show Needs attention and suggest reviewing its targets. Empty weeks neither count nor reset the sequence; prior achievements are retained. |
| FR-29 | Continue accountability for established habits. | Establishment does not automatically archive a habit or remove its check-ins, tracking or applicable reminders. The user can continue monitoring it. |

### 5.8 Reminders

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-30 | Provide a consolidated daily check-in email reminder. | If enabled, send at most one generic daily email at the selected local time when habits remain pending; suppress if none are pending. No per-habit emails or sensitive habit details. |
| FR-31 | Provide one weekly reflection email reminder. | If enabled and AI-guided reflection is available, send at most one generic email on the selected local weekday and time; suppress if the reflection for that week has already been submitted or skipped. Reflection remains optional. |
| FR-32 | Provide reminder controls and supportive language. | Daily and weekly email reminders are disabled until enabled and configured; users can independently disable or reschedule them. Use generic supportive copy, avoid sensitive goal or journal details, and prevent duplicate occurrences. See Section 6.5. |

### 5.9 Privacy, safety and beta feedback

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-33 | Keep personal information private and isolated. | Other participants cannot access a user's goals, habits, check-ins, reflections, plans or progress. No public sharing or social functionality is provided. |
| FR-34 | Provide permanent account and personal-data deletion. | On confirmed request, immediately revoke access and stop processing; remove personal data from active systems within seven days and ensure encrypted backup copies expire within 30 days of the request. Restoration cannot resurrect deleted personal data. Verify deletion across applicable processors before beta release (Section 8). |
| FR-35 | Obtain, disclose and allow withdrawal of consent. | Initial beta and AI-processing consent are explicit. Users can withdraw AI consent at any time; subsequent AI processing stops, pending responses are discarded, and existing plans/manual habit tracking/progress remain available with active beta consent. Re-enabling AI requires renewed explicit consent. Evaluation consent is separately optional and withdrawable; no further evaluation data collection after withdrawal. |
| FR-36 | Prohibit use of personal data for AI model training. | Neither the product nor selected AI processing arrangements may use participants' personal data to train AI models. Journal evidence is excluded from AI processing entirely. |
| FR-37 | Enforce AI safety and respect autonomy. | Recommendations avoid medical diagnosis, treatment instructions, extreme fitness targets, unhealthy productivity expectations and shaming. They are not presented as professional advice; serious physical or mental health concerns prompt appropriate encouragement to seek professional support. |
| FR-38 | Support the approved beta evaluation process. | The team can collect consented baseline, optional in-beta and exit feedback and evaluate the success metrics in Section 9 without collecting journal content. |

## 6. Business rules

### 6.1 Time, plans and history

- Weeks run from Monday through Sunday and use the user's local timezone.
- Scheduling, check-ins and reminders use that local timezone. A timezone change takes effect prospectively at the start of the next local day in the previously configured timezone; future scheduling uses the new timezone. Historical date/week assignments and already-issued occurrences are not rewritten. Do not duplicate target or reminder occurrences or manufacture missed targets solely because the timezone changed.
- A user's first incomplete week contributes to progress reporting but is excluded from habit establishment and additional habit eligibility.
- AI-proposed plan changes require explicit approval; manual or approved plan changes take effect from the next local day.
- Historical scheduled targets and completion records must not be retrospectively rewritten by a plan change. The approved seven-day completion correction feature is the exception for correcting recorded effort, not historical target definitions.
- A paused habit is excluded from completion calculations while paused. An archived habit preserves its history. Starting, pausing, resuming, archiving and schedule/target changes are reflected in future target eligibility from the applicable next-local-day boundary; preserve historical version snapshots and actual effort.
- A flexible weekly target is finalised for performance assessment at the end of the week using the active-day rules in Section 6.2. During the week, show accumulated actual effort and the projected adjusted target; current-week qualification is not final.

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

For completion-based Yes/No habits, Completed has credit 1, Skipped and Not logged have credit 0, and Partial is unavailable. For measurable habits, Partial requires positive actual effort below the applicable target; meeting or exceeding the target is Completed.

For a set of eligible targets with a nonzero count:

```text
completion_rate (%) = 100 × sum(achievement_credits) / count(eligible_targets)
```

This is the direct operational expression of the approved proportional-credit and exclusion rules. Do not cap or erase the actual effort displayed when a user exceeds a target; cap only the achievement credit used for completion-rate calculations.

Example: a user completes a target of 3 DSA problems, completes 15 of 30 planned exercise minutes, skips one scheduled journal entry, and has one paused habit. The rate is (1 + 0.5 + 0) / 3 × 100 = 50%. The paused target is excluded.

A flexible weekly goal of 15 problems with 12 recorded by Sunday receives 80% achievement credit for that weekly target. A weekly goal of 15 problems with 18 recorded receives 100% credit; actual effort remains 18.

#### Flexible weekly targets (CL-02)

- For a measurable flexible weekly habit, each eligible active day contributes its approved weekly target amount divided by seven to the adjusted weekly target. Sum these shares across the local Monday–Sunday week; do not round individual shares or invent commitments on paused, archived, not-yet-active or non-flexible days.
- Sum actual effort logged against the eligible flexible-week commitment, including valid retrospective corrections. Assess the adjusted target as one eligible target for the week and cap its credit at 1. A week with no eligible flexible days has no weekly assessment.
- Example: a weekly target of 14 problems applies Monday–Wednesday and a new weekly target of 21 applies Thursday–Sunday. The adjusted weekly target is 3 × (14/7) + 4 × (21/7) = 18 problems. If Saturday and Sunday are paused, it becomes 12. Keep historic approved versions and recorded effort.
- A binary flexible weekly habit is one Yes/No commitment if it has any eligible active days that week; no fractional binary credit. Multiple daily observations cannot create multiple weekly credits.
- A compatible frequency change is prospective: daily/specific-day commitments retain their own credit; flexible-week days aggregate under the one weekly commitment. Never count an observation against both. Incompatible tracking type or measurement unit changes require a replacement habit, with separate history rather than combining incompatible units.
- Use the adjusted weekly target when determining Completed or Partial at week end. No completed future commitments or unlogged future dates are included in final eligibility calculations.

Do not assign an artificial 0% or 100% rate to a period containing no eligible targets. Display no eligible targets; pause the relevant consecutive-week sequence (Section 6.4).

### 6.3 Additional habit capacity

- During onboarding, the maximum is five habits.
- After onboarding, the recommended capacity grows by one additional habit for each qualifying period of two consecutive weeks with at least 80% overall target completion.
- Each subsequent automatic unlock requires another qualifying two-week period; the same qualifying period must not be credited twice.
- The first incomplete week cannot contribute to eligibility.
- A user who wants to exceed the recommended capacity may proceed after acknowledging a non-judgmental warning. The warning must communicate that adding commitments prematurely may make consistency harder, not prevent the user's choice.
- No fixed lifetime maximum was approved.
- Recommended capacity = 5 + earned automatic unlocks. Only currently active habits occupy slots; paused and archived habits do not. Adding or resuming a habit above the recommendation after onboarding requires the same non-blocking warning. An override is permission for the requested action, not a permanent extra slot.
- A qualifying period uses two eligible weeks at or above 80% overall target completion; a nonqualifying nonempty week resets the pending qualification sequence. Empty weeks pause it. Each qualifying pair is consumed once and cannot overlap another award.
- Retrospective corrections recompute affected completion and current consistency. Previously awarded unlocks remain earned even if corrected performance falls below the threshold. A correction may qualify previously unused eligible weeks, but already consumed weeks cannot earn another slot. Preserve original award history.

### 6.4 Establishment and regression

| Status | Approved rule |
| --- | --- |
| Not yet established | Habit has not satisfied the establishment condition. |
| Established | At least 80% habit target achievement for four consecutive qualifying weeks; represented by a green visual indication. This same condition re-establishes a habit after Needs attention. |
| Needs attention | Established habit has fallen below 80% for two consecutive weeks; suggest review in weekly reflection. |

The threshold must be met in each qualifying week. Weeks with no eligible targets pause, rather than advance or reset, establishment, regression and capacity qualification sequences. A nonempty week that fails the relevant threshold resets that pending sequence. The first incomplete onboarding week is excluded from establishment and capacity qualification as before.

Retrospective corrections recompute affected historical rates and current status from the applicable sequence; retain recorded transition history rather than deleting prior achievements. Corrections do not rewrite historical target definitions or revoke earned slots.

Establishment is a product indicator of observed consistency, not a claim that the habit has become automatic or that the service is clinically effective. No status transition may remove historical achievements or penalise the user.

### 6.5 Reminder behaviour (CL-07)

- Email is the sole beta reminder channel. Daily and weekly reminders are separately optional and disabled until enabled and configured.
- Daily: selected local time, only when there are pending habits. Weekly: selected local weekday and time, only if AI-guided reflection is available and has not been submitted or intentionally skipped that week.
- Send at most one occurrence of each kind per applicable day/week. If a scheduled send is temporarily delayed, allow catch-up within two hours of its due time and only in the same local period, after rechecking preferences and eligibility; otherwise skip. Do not send backlogs or duplicates.
- Keep email content generic and supportive; no goal titles, journal content, personal progress details or sensitive reasons in messages. No additional paid reminder service is authorised.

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

- Collect necessary personal information to support the approved workflows; deeper personal disclosure and local journal-file selection are never required.
- Inform users about AI processing and obtain required consent before processing their information. Beta participation, AI processing and optional evaluation consent are distinct.
- Keep personal data isolated; no social sharing or peer visibility.
- Do not use personal data for AI model training. AI provider or human-assisted processing arrangements must be evaluated against this requirement before use.
- Journal acknowledgement is local file selection only: no server upload, content reading, transmission, persistence, metadata logging, backups or AI processing. Persist only the normal completion record; self-report is always available.
- Beta feedback and product analytics require separate explicit opt-in; non-consented analytics are not part of validation data.
- Users retain control of goals, habit targets and approved plan changes. AI output must not bypass product validation, privacy or capacity rules.
- Do not present the product as a medical, mental health or professional advisory service. Do not recommend dangerous exercise or unhealthy behaviour and do not use shame or guilt to motivate users.
- Do not optimise for session duration, compulsive usage or dependency.

### 8.1 AI consent withdrawal

- Provide a clear withdrawal control. At withdrawal, block new AI requests and retries, cancel pending work where possible, discard unapproved in-flight results and prevent further AI access to personal information. Already approved plans remain unchanged.
- A participant with active beta consent can continue manual plan editing, check-ins, progress and applicable daily reminders. AI onboarding, recommendations and AI-guided reflection are disabled until explicit consent is renewed. No automatic AI re-enablement.
- Withdrawal is not account deletion; explain the distinction and provide separate account-deletion and evaluation-consent controls. Stop optional evaluation collection when evaluation consent is withdrawn; exclude identifiable withdrawn evaluation records from ongoing analysis and remove them from the evaluation dataset. Irreversibly anonymous aggregate outputs already produced cannot be attributed back to a participant.
- Verify provider retention/deletion arrangements and handling of requests already transmitted. No real participant data may be sent to a processor that cannot satisfy the approved privacy requirements. Do not imply instantaneous deletion of previously transmitted provider data.

### 8.2 Account deletion and release conditions (CL-09)

- After a confirmed deletion request, immediately revoke account access, halt processing and scheduled notifications, and initiate removal from active application, authentication, evaluation, operational and applicable processor stores. Complete active-system deletion within seven days.
- Encrypted backups containing personal data must expire within 30 days of the request. Any restoration within that window must reconcile deletion requests before making restored data accessible, preventing resurrection. Use only minimal, protected deletion-reconciliation information needed for this purpose and expire it once the recovery window closes.
- Journal files never enter server storage, logs or backups. Acknowledgement data follows the normal completion-record lifecycle.
- Architecture and Testing must verify actual provider retention, deletion timelines, backup expiry and restoration reconciliation before live beta. The specified timelines are product requirements, not claims about current infrastructure. Do not use real participant data if they cannot be met. Any additional expenditure or material change to privacy/recovery policy requires owner approval.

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

These thresholds are preliminary validation targets, not efficacy claims. Use the following operational definitions for consented evaluation observations only:

| Metric | Numerator / denominator |
| --- | --- |
| MET-01 | Participants completing initial setup / eligible consented invited participants who started onboarding; report invited vs started separately. |
| MET-02 | Participants confirming an initial AI-reviewed or manual plan / consented participants reaching plan review or manual setup. |
| MET-03 | Eligible scheduled targets with a valid log (Completed, Partial where applicable, or Skipped) / eligible targets due during observed consented active time. Count a flexible weekly commitment once, not every observation; exclude paused, unscheduled and not-yet-due targets. |
| MET-04 | Submitted weekly reflections / eligible weekly reflection opportunities during observed consented active time; skipping is not submission. Exclude periods in which AI consent is withdrawn and reflection is unavailable. |
| MET-05 | Participants with a higher exit goal-clarity rating / consented participants with paired baseline and exit goal-clarity ratings. |
| MET-06 | Participants with a higher exit consistency rating / consented participants with paired baseline and exit consistency ratings. |

Show counts, denominator, missing observations and dropout counts alongside percentages. Report an undefined rate as not applicable if the denominator is zero. Do not treat missing survey answers as improvement or silently impute them. Report only descriptive findings; avoid identifiable cohort breakdowns and statistical efficacy claims from this small sample.

### 9.3 Validation process

| Stage | Activities |
| --- | --- |
| Before beta | Recruit eligible invited participants from both groups, obtain consent and assess baseline goal clarity and existing habit consistency. |
| During beta (2–4 weeks) | Measure consented core-loop participation; invite optional feedback about usability, recommendations, barriers and manageable targets. |
| After beta | Collect an exit survey and short participant interview. Compare self-reported clarity and consistency with baseline and evaluate whether users felt overwhelmed, pressured or dependent on the product. |

Use the same optional 1–5 agreement items at baseline and exit (1 = strongly disagree, 5 = strongly agree):

- “I am clear about the goals I want to work towards.”
- “I can follow through on the habits I intend to practice.”

At exit, ask optional questions about target manageability, accountability usefulness, pressure/overwhelm and dependence, followed by an optional short interview. Collect only consented data within the observation period; record attrition and missingness without treating non-response as a failed or improved survey response. No mandatory analytics, journal content or raw diary export. Existing core data may inform evaluation only with separate opt-in consent and appropriate purpose limitation. Evaluate withdrawal as specified in Section 8.1.

### 9.4 Evaluation and release acceptance

Before inviting participants, test all in-scope functional acceptance criteria, non-functional targets, privacy requirements and AI safety constraints. In particular, demonstrate that:

- An eligible participant from either beta group can complete the core loop from onboarding through weekly reflection using any approved tracking or scheduling type.
- Users can always self-report; optional journal selection validates local metadata only and never sends or stores file content or metadata.
- AI failures and rejected recommendations cannot corrupt existing plans or tracking.
- Scheduling, corrections and progress respect the business rules in Section 6.
- Access is private; verify immediate access revocation, seven-day active-data deletion, 30-day encrypted backup expiry and safe restoration before real participant data is accepted.
- Reminders and reflection respect user preferences and autonomy.
- Verify distinct initial beta, AI and evaluation consent; AI withdrawal blocks subsequent calls and discards pending results without disabling manual participation. Renewed explicit consent is needed to re-enable AI. Verify evaluation opt-out and withdrawal.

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

## 12. Resolved clarification and policy register

The 30 original product decisions remain approved as amended. CL-01–08 were resolved under delegated Product authority; CL-09 and the additional policies below were explicitly approved by the product owner. All Product clarification items are closed. Technical release verification and separately gated cost/privacy/UX approvals remain with the relevant workstreams.

| ID | Final resolution | Requirement / section |
| --- | --- | --- |
| CL-01 | No binary partial credit; proportional credit for measurable habits. | FR-08, FR-17, FR-26, §6.2 |
| CL-02 | Active-day weekly target proration, immutable history, prospective changes; incompatible tracking type/unit requires replacement; binary weekly commitment assessed once. | FR-09–10, FR-14, FR-26, §6.2 |
| CL-03 | Empty weeks pause qualification/regression; re-establish after four qualifying weeks. | FR-11, FR-27–28, §6.3–6.4 |
| CL-04 | Active habits occupy recommended capacity; add/resume override warning; no permanent override slots. | FR-10–11, §6.3 |
| CL-05 | Corrections recalculate progress/status but preserve earned slots and historical target versions; timezone changes prospective, no duplicate occurrences. | FR-11, FR-19, FR-27–28, §6.1–6.4 |
| CL-06 | At most one active goal per habit; goal archive detaches without affecting habit/history. | FR-05–06 |
| CL-07 | Optional consolidated daily and weekly email; user-selected local timing, suppress and deduplicate. | FR-30–32, §6.5 |
| CL-08 | Consent-based operational denominators, paired surveys, descriptive results and missingness. | FR-35, FR-38, §9 |
| CL-09 | Local file selection only (PDF/JPEG/PNG/TXT, ≤10 MB); self-report fallback; immediate revoke, active deletion within 7 days, encrypted backup expiry within 30 days. | FR-20–21, FR-34, FR-36, §8.2 |
| P-01 | Withdraw AI consent and continue manual-only beta if participation consent remains active; explicit renewed AI consent required; evaluation consent separate. | FR-15–16, FR-22, FR-35, §8.1 |
| P-02 | Invite 5–10 total, approximately equal cohort representation; university students 18+ and corporate working professionals 40–60, self-declared eligibility and no minimum habit consistency. | FR-01, §2.1, §9 |

No additional paid service, processor arrangement, infrastructure provisioning or new feature is authorised by these product resolutions. System Architecture must align the approved technical designs and verify release gates; the original pre-consolidation PRD text was unavailable, so this revision is based on the approved v1.1 document and decision history.

## 13. Approved decision traceability

Every decision approved in the Product & Requirements discussion is mapped below. Descriptions are consolidated, not new proposals.

| Decision | Approved outcome | Requirement / section |
| --- | --- | --- |
| D01 | Mandatory goals, habits, experience/consistency, time and preferred frequency; optional deeper conversation | FR-02 |
| D02 | Initial limit of five habits; later expansion based on consistency | FR-03, FR-11 |
| D03 | Users can override the expansion recommendation after a warning | FR-11, §6.3 |
| D04 | Paper/digital journal preference, optional local file selection or self-report; no content reading or AI processing (amended by CL-09) | FR-04, FR-20–21 |
| D05 | No journal-file transmission or retention; retain completion record only (amended by CL-09) | FR-21 |
| D06 | Daily, specific days and flexible weekly scheduling | FR-09 |
| D07 | Ongoing AI plan with weekly targets and approved adjustments | FR-12–14, FR-24 |
| D08 | Completed, skipped and not logged; partial only for measurable habits; optional explanations (CL-01) | FR-17–18 |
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
| D19 | Private data, deletion, no model training, separate consented evaluation and AI disclosure; withdrawal and deletion timelines (CL-09, P-01) | FR-33–36, §8 |
| D20 | AI safety, non-judgmental recommendations and user autonomy | FR-37, §8 |
| D21 | Approved beta success thresholds | MET-01–06 |
| D22 | One additional habit per qualifying two-week period at 80% overall completion; override permitted | FR-11, §6.3 |
| D23 | Proportional credit; exclude paused/unscheduled; no cross-target overachievement compensation | FR-26, §6.2 |
| D24 | Monday–Sunday, local timezone, exclude first incomplete week from qualification | §6.1, §6.3–6.4 |
| D25 | Manual edits allowed; explicit AI approval; next-day changes, preserved history and individual rejection | FR-13–14, FR-24 |
| D26 | Invited adult university students and corporate working professionals aged 40–60; initial consent and free beta; approximately balanced recruitment (amended v1.1–1.2) | FR-01, FR-35, §2.1 |
| D27 | Completion-based, quantity-based and duration-based tracking | FR-08 |
| D28 | Approved non-functional requirements | NFR-01–08 |
| D29 | Baseline, optional in-beta and exit feedback including pressure and dependency | FR-38, §9.3 |
| D30 | Scope freeze and explicit post-MVP exclusions | §3.1 |

---

**End of PRD v1.2 — approved Product requirements baseline**
