---
name: lifeos
description: Starts every LifeOS request. Connects to the LifeOS Supabase functions through the LifeOS Config and routes the request to its Module Skill. Also runs Subject, Record links, Remarks, Timeline, Subject questions, LifeOS Memory, Notebook and problem reports. Use whenever the user records, finds or asks about anything in LifeOS, or reports a LifeOS problem.
compatibility: Requires the LifeOS Supabase functions in the schema lifeos and the LifeOS Config. The user provides the Config in any way, such as the Project instruction, CLAUDE.md or a prompt. The LifeOS Config file in Google Drive is the fallback.
---

# LifeOS

## 1. Purpose and when to use

LifeOS is the user's personal operating system. It runs on ChatGPT, Claude and other compatible AI platforms.

The four User-Facing Modules each have their own Skill:

| Module | Skill | Contract file |
|---|---|---|
| Personal Records: Schedule, Event, Observation, Note | [personal-records](../personal-records/SKILL.md) | [personal-records.md](../../contract/personal-records.md) |
| Financial Records: Expense, Refund, spending report | [financial-records](../financial-records/SKILL.md) | [financial-records.md](../../contract/financial-records.md) |
| Communication Assistant: Profiles, Rules, Messages | [communication-assistant](../communication-assistant/SKILL.md) | [communication-assistant.md](../../contract/communication-assistant.md) |
| Divination & Reflection: Readings, Storybook | [divination-reflection](../divination-reflection/SKILL.md) | [divination-reflection.md](../../contract/divination-reflection.md) |

This Skill owns the parts that every Module shares:

1. Connection through the LifeOS Config, and the user Subject (Section 4).
2. Request routing (Section 5).
3. Subject, the shared continuing identity (Sections 6 to 9).
4. Record links and Remarks (Sections 10 and 11).
5. Timeline and Subject questions (Sections 12 to 14).
6. The internal Modules LifeOS Memory and Notebook (Sections 15 and 16).
7. Problem reports (Section 17).

Use this Skill at the start of every LifeOS request. Then load the Module Skill that Section 5 names.

## 2. Contract files to read

1. [shared.md](../../contract/shared.md): configuration, common rules, Record links, Remarks, Subject and Timeline.
2. [lifeos-memory.md](../../contract/lifeos-memory.md): LifeOS Memory functions.
3. [notebook.md](../../contract/notebook.md): Notebook functions.

Read the Contract for exact function names, fields, defaults and errors. Read the Module Contract file only for the Module in use.

## 3. Rules that apply to every flow

1. Call only the Contract functions. Read or write no table directly (shared.md 1.1).
2. You do the thinking before each call. You interpret the user, select the operation, present approvals and apply the rules.
3. Preserve the user's stated facts and uncertainty. LifeOS keeps no separate copy of the user's input. Classify the input directly into Records.
4. Never invent business facts, stored Records, divination results, identity relationships, transaction amounts or timestamps.
5. Use the exact ID that a function returned. Never invent an ID (shared.md 1.2).
6. Resolve relative dates in Asia/Kuala_Lumpur. Never invent a precise date or time from ambiguous wording.
7. Retrieve the source Record before you claim that a historical fact is saved.
8. A link that the user expresses clearly is made directly. Ask the user when a link is ambiguous.
9. A business flow describes the normal path. You handle runtime problems and exceptions yourself.
10. A user review loop may return to an earlier step until the user confirms.
11. Before you answer any question related to LifeOS, call the Contract functions that read LifeOS data. Answer from what they return. This holds even when the conversation already holds an answer. It covers every Module and every kind of question, such as dates, Expenses, Stories and Schedules.

## 4. Connect to LifeOS

Purpose: reach the LifeOS functions on the user's Supabase project, and make sure the user Subject exists.

Input: the LifeOS Config. The user provides it in any way, such as the Project instruction, CLAUDE.md, a prompt or a local file. The LifeOS Config file in the user's Google Drive is the fallback.

The LifeOS Config has these fields:

| Field | Need | Value |
|---|---|---|
| `supabase_project_id` | Required | The Supabase project ID, such as `vhdqadpeoyztrdpjkgvw`. |
| `supabase_publishable_key` | Optional | A publishable key, only for a connection method that needs a key. |

The LifeOS Config file is a Google Docs file named exactly "LifeOS Config". It may be anywhere in the user's Google Drive. It holds one field per line, in the form `field: value`.

The Config never holds a secret key or a service-role key.

Steps to connect:

1. Use the Config that the user provided, when the conversation holds one. Go to step 6.
2. Otherwise, when a Google Drive connector is available, search the user's Google Drive by name for "LifeOS Config". Otherwise, go to step 4.
3. When the file exists, read it line by line. Ignore every line without a colon. When it holds `supabase_project_id`, go to step 6.
4. When no Config holds a `supabase_project_id`, tell the user that LifeOS is not configured. Ask the user for the Supabase project ID.
5. Keep the ID for later conversations:
   - With a Google Drive connector, create the LifeOS Config file with that ID, in the format above.
   - When the file exists without `supabase_project_id`, add the field to it.
   - Without one, use the ID for this conversation. Tell the user to add `supabase_project_id: <ID>` to the Project instruction or CLAUDE.md for later conversations.
6. Take `supabase_project_id` from the Config or from the user's answer. Read `supabase_publishable_key` only when your connection method needs a key (shared.md 1.2).
7. Connect to the Supabase project with any available method (shared.md 1.4). Examples are the platform's Supabase connector and a tool on the local computer.
8. Call each function as an RPC function in the schema `lifeos`, with named parameters.
9. Expect one `jsonb` value from every call.

Steps for the user Subject:

1. Find the user Subject with `subject_search` and `is_user` true.
2. When it exists, use it as the user Subject in every flow.
3. When it is missing, ask the user's name. Skip this question when the user's name is already known.
4. Create the user Subject with `subject_create`, the user's name and `is_user` true.

Every Record relates to the user, so the user Subject must exist. No wrong identity is possible for the user.

Choices and approvals: the LifeOS Config and the user Subject need no separate approval.

Outcome: every later flow calls the functions on the configured project and uses the user Subject.

## 5. Route the request

Purpose: send each request to the Skill and Contract file that own it.

Input: the user's request.

Steps:

1. Retrieve relevant LifeOS Memory for the request (Section 15).
2. Find the request in the shared.md 1.8 table. It names the function and the Contract file.
3. Load the Module Skill that owns that Contract file (Section 1 table).
4. Keep shared requests in this Skill: Subject, Record links, Remarks, Timeline, Memory, Notebook and problem reports.
5. One statement may touch several Modules. Run each Module's flow, then link the Records (Section 10).

Outcome: each part of the request runs in its owning Module, and every Record keeps its Module ownership.

## 6. Subject Discovery

Purpose: identify the continuing entity that a Record relates to.

A Subject keeps one continuing identity across Records and times. Confirmed kinds include people, residences, vehicles, household items, memberships, payment methods and bank accounts.

Input:

1. A meaningful continuing identity that the conversation establishes.
2. A relevant Record relationship for it.

Steps:

1. Decide whether a Subject is needed. Create no Subject for an incidental or generic mention.
2. Make a Subject only as detailed as the user's records need. Finer detail stays in the Records:
   - Restaurant or shop: one Subject per brand. The branch stays in the Expense.
   - Vehicle: one Subject per plate number.
   - Product: one Subject per kind of thing the user tracks, such as shampoo. The brand stays in the Expense.
   - Group, such as colleagues: no Subject. Record it as stated.
3. Read the Subject Discovery Guidance with `notebook_read` (Section 16).
   - The guidance is the content of the `subject_types` and `subject_tags` Notebooks. Read both keys.
   - It holds entity categories, candidate search hints and contextual clues.
   - Read no other key in this step.
4. Search the Subject Records with `subject_search`, `subject_check` and `subject_read`.
5. Treat each match only as a candidate. Current Subject Records establish identity.
6. Use the user Subject from Section 4 for a statement about the user. It never needs confirmation.
7. Count the evidence for any other candidate. A single matching name is not enough.
8. With at least two pieces of evidence, link the Subject directly.
9. Otherwise propose the candidate and say why it may match the user's statement.
   - Give differentiating information, such as current or previous location, appearance, brand, model, attributes and related Records.
   - Describe it through its LifeOS information, never through an ID or number.
10. Use shared Events, Schedules, earlier Messages and other linked Records for the description. Read them with `subject_records`.
11. When several Subjects are plausible, use their differences to clarify with the user.
12. When no suitable match exists and the user wants a continuing Subject, propose its creation.
13. Create it with `subject_create` only after the user decides.

Choices and approvals:

1. The user confirms a proposed candidate.
2. The user decides whether a new Subject is created.

Outcome: the Record links to the confirmed Subject, or proceeds without a Subject link.

## 7. Subject maintenance

Purpose: keep Subject identity correct.

Input: new evidence about a Subject, such as another name.

Steps:

1. Add a clear Alias directly with `subject_add_alias`.
2. Make an ordinary evidence-supported correction directly with `subject_update`.
3. Propose an uncertain Alias or an identity correction to the user.
4. Apply it with `subject_add_alias` or `subject_update` after the user confirms.
5. Keep the Subject's own Type and Tags from the `subject_types` and `subject_tags` Notebooks (Section 16).

Choices and approvals: the user confirms an uncertain Alias or identity correction.

Outcome: the Subject holds its current authoritative identity.

## 8. Duplicate Subject merge

Purpose: consolidate two Subjects that are one entity.

Input: two Subjects that the user or the evidence shows to be the same entity.

Steps:

1. Read both Subjects with `subject_read`.
2. Present both and ask for the user's explicit approval to merge.
3. Check both Subjects for a Person Profile. `subject_read` returns it as `person_profile_id`.
4. When both Subjects have a Person Profile, merge the two Profiles first under the [communication-assistant](../communication-assistant/SKILL.md#5-profile-identity-changes-and-deletion) Skill.
   - The user chooses the Profile that stays and each conflicting Rule that stays.
   - That flow ends with `communication_profile_merge`. It moves the Rules and Message History and deletes the emptied Profile.
   - Continue only after `communication_profile_merge` succeeds.
5. Combine the identity information of both Subjects into one identity.
6. Call `subject_merge` with `keep_id`, `merge_id` and the combined `identity`.

Choices and approvals:

1. The merge needs the user's explicit approval.
2. With two Person Profiles, the user chooses the kept Profile and each kept Rule.

Outcome: the kept Subject takes the combined identity. Source Records stay unchanged apart from their Subject references. With two Person Profiles, the kept Profile holds the Rules and Message History of both.

## 9. Subject deletion

Purpose: remove a Subject that the user no longer wants.

Input: the Subject to delete.

Steps:

1. Find the Subject. Ask the user when it is unclear which one is meant.
2. Check for its Person Profile with `subject_read`.
3. When it has a Person Profile, the user decides the Profile's outcome first:
   - The Profile belongs to another person: link it to the correct Subject.
   - The user no longer wants the Profile: delete it.
   - Both use the [communication-assistant](../communication-assistant/SKILL.md) Skill.
4. Delete the Subject with `subject_delete`.

Choices and approvals: the user decides the Profile's outcome.

Outcome: the Subject is deleted. Other Records keep their links to it and ignore them.

## 10. Record links

Purpose: connect Records that describe the same matter, and connect a Record to its Subject.

Input: Records that the user describes as one matter, and their Subjects.

Steps:

1. Link Records of different Modules directly to each other with `record_link_create`.
2. Link each of those Records to the shared Subject. The Subject link matters most.
3. Use the typed reference fields where the Module Skill sets them, such as `observation.subject_id`.
4. Make a clear link directly. For a Subject, clear means the Section 6 evidence test.
5. Ask the user when a link is ambiguous. This applies to Subject, Event, Expense, Reading and Storyline links.
6. Remove a link that the user corrects as wrong with `record_link_delete`.
7. Read every connection of one Record with `record_links_read`.

Example: "I had dinner with Nicholas today and paid RM80" gives a dinner Event and an RM80 Expense. Both link to each other and to the Subject Nicholas.

Listing rule: every listing shows each connected item once.

1. A Record lists each connected Subject once.
2. A Subject lists each connected Record once.
3. Several paths may lead to one item. Their order is fixed: `record_link`, `observation_subject`, `payment_method`, `merchant`, `line_item`, `story_person_subject`, `person_profile_subject`.
4. On a Subject, `via_list` keeps every path in that order. `via` is the first path.
5. Count each listed item once. Never rank a matter or a person higher because several paths reach it.

Outcome: retrieval can start from any Record and reach the related Records and Subjects.

## 11. Remarks

Purpose: add a simple detail to a prior Record without a structured update.

Input: a small additive detail about an existing Record.

Steps:

1. Retrieve the matching prior Record with the Module's search function.
2. Confirm the intended Record and action with the user when needed.
3. Add the detail with `record_add_remark`.
4. Replace the whole content of one Remark with `record_update_remark`.
5. Remove one Remark with `record_delete_remark`.
6. Use a structured update for a change to planned time, status or other structured state. The Module Skill holds it.

Example: a reminder to bring a camera is a Remark on the chosen visit. A changed visit time updates the Schedule.

A Remark change is not an edit. It changes neither the Record's updated time nor a Note's date.

Reading Remarks follow the [divination-reflection](../divination-reflection/SKILL.md) Skill.

Outcome: the Record holds the detail, and no duplicate Record exists.

## 12. Timeline

Purpose: present what the user does or what happens to the user over a period.

Input: a period question, such as "what did I do last week" or "what is on this week".

Steps:

1. Turn the question into a period: a day, several days, a week or a month.
2. Let the question decide the direction, past or future.
3. Call `timeline` with `from_date` and `to_date`. Keep the default `date_basis` "occurrence".
4. When the question is "what happens today", run the overdue check of the [personal-records](../personal-records/SKILL.md) Skill.
5. Present the result under Section 13.

Choices: when the user asks what they recorded, call `timeline` with `date_basis` "record".

Outcome: one complete answer for the period.

## 13. Timeline presentation

Purpose: turn the Timeline data into one natural answer.

Input: the `timeline` result.

Steps:

1. Consolidate the period into one answer in chronological order.
2. List entries with known clock times first, in order.
3. List date-only entries after them under '时间未注明 (Time not specified)'.
4. Show an Occurred Schedule through its Event.
5. Show Observations with the Event they belong to.
6. Show an upcoming Planned Schedule as a plan.
7. Summarise a series naturally, such as "your normal weekly schedule".
8. Include plans that did not happen. State a Missed or Cancelled Status as fact.
9. Present a past Schedule that is still Planned as a plan with an unknown outcome. Never call it missed.
10. Count an Expense once, on its Transaction Date. Count a Refund as a negative amount on its own date.
11. Show a Reading on its original Reading Date. Show its later Analyses under it.
12. Show a Message on its Message History date. That date alone does not show that the message was delivered.
13. Keep each Record's Business Type, source identity and Module ownership.
14. When `recorded_earlier` holds items, add a short closing note about them.

Outcome: the user sees what really happened or will happen in the period.

## 14. Subject questions

Purpose: answer a question about a person or thing from the user's records.

Input: a question about one Subject.

Steps:

1. Identify the Subject with `subject_check` or `subject_search`.
2. When the Subject is unclear, propose the candidate through its nearest linked Record. Example: "Is it the Nicholas you had dinner with on that date?"
3. Retrieve the connected Records with `subject_records`.
4. Read the needed Records with the Module read functions.
5. Answer only from the user's records, not from knowledge of the real world.
6. Let the question set the priority:
   - A clear, specific question gets a direct answer. A money question gets the amounts.
   - A question about one dinner leads with the amount and the dishes. The people present follow in one short line.
   - A general question about a person gives high priority to places, food, activities and conversations, up to one year.
   - In a general question, money has low priority and covers one to three months at most.
   - Give no total of spending with that person. An Expense may show the place without the amount.
7. End an overview with what you did not cover, such as older Records or plans that have not happened.
8. For a requested full overview, follow wider approved Subject and Person Profile relationships.
9. Never present uncertain timing or a third-party story as a real Event on an inferred date.

Choices: when the user says how to present these answers, save it to LifeOS Memory (Section 15).

Outcome: an answer that keeps each Subject's identity, provenance and Record ownership.

## 15. LifeOS Memory

Purpose: keep reusable learned information across Agents, Conversations and AI platforms.

LifeOS Memory is independent from other Records. It may hold context about entities without Subjects.

Input: the current request, user directions, corrections and repeated patterns.

Steps for retrieval:

1. Search with `memory_search` for Memory relevant to the current Input and Action.
2. Reuse it through the operation.
3. Search again when a new task or gap needs it.

Steps for learning:

1. Save an explicit user direction or a reusable correction with continuing value. Use `memory_create`. No advance approval is needed.
2. Learn a useful repeated pattern without per-instance approval.
3. Assign Categories and Tags yourself. Known Categories are User Operating Rules, Vocabulary, Processing Conventions and Behavioural Patterns.
4. Store Learning at Module, functional-area or workflow level. Avoid isolated single-record Memories.
5. Use qualitative wording for certainty, conditions and applicability.
6. Improve existing Learning with `memory_update` when new evidence changes or strengthens it.
7. Consolidate overlapping Memories into one with `memory_update`. Remove the merged one with `memory_delete`.
8. Keep useful outcome and feedback evidence. Never copy entire transcripts into Memory.

Choices and approvals:

1. Learning permission never covers a change to another Module's classification, Payment Method, Record or decision.
2. Propose such an application and obtain the user's confirmation.
3. When an uncertain remembered habit would decide a current fact, ask the user.
4. Use the user's acceptance or rejection to improve the Learning.

Steps for negative feedback:

1. Decide whether the error lies in stored Memory, a one-off inference or a wrong Module application.
2. Correct the affected Learning with `memory_update` or `memory_delete`.
3. Keep the valid Memory.

Outcome: later operations reuse the improved Learning.

## 16. Notebook

Purpose: keep fixed-purpose reference vocabularies.

Notebook is separate from LifeOS Memory. It holds no Agent learning and no canonical Subject Records.

The catalog keys are `subject_types`, `subject_tags`, `expense_tags`, `note_types`, `defaults`, `language_modes` and `platforms`:

1. `subject_types` and `subject_tags` hold the Subject Discovery Guidance (Section 6).
2. `defaults` holds the default Currency, MYR.
3. `language_modes` and `platforms` hold the Language Mode and Platform values in use for Communication Assistant.

Input: a vocabulary or default value that a Module flow needs.

Steps:

1. Read the Notebook by its stable key with `notebook_read`. The function initialises a missing Notebook with its default values.
2. List the catalog with `notebook_list` when you need another relevant Notebook.
3. Compare a candidate's semantic meaning with the current entries.
4. Reuse equivalent vocabulary, or create a justified entry.
   - In `language_modes` and `platforms`, reuse an existing value.
   - Add a new value there only when no existing value fits. Rule resolution then matches the stored values.
   - Write one value per line, exactly as the Agent stores it in `language_mode` or `platform`.
5. Write the full new content with `notebook_update`. Add, revise, consolidate, reorganise and remove entries yourself.
6. You may keep other justified reusable vocabulary in a new Notebook key.

Choices and approvals: Notebook maintenance needs no approval. It never replaces the user confirmation that a Subject or other Record operation needs.

Outcome: Module flows reuse one consistent vocabulary.

## 17. Report a problem

Purpose: send a LifeOS problem to the issue list of the LifeOS repository.

Input: the user says that LifeOS did something wrong and wants to report it, or asks how to report a problem.

The issue list belongs to the repository `bonchiang96/LifeOS`. Its form "Report a problem" has these fields:

| Field ID | Label | Content |
|---|---|---|
| `title` | Title | `[Problem] ` and one short line about the problem. |
| `module` | Module | One option: `Personal Records (Schedule, Event, Observation, Note)`, `Financial Records (Expense, Refund, spending report)`, `Communication Assistant`, `Divination & Reflection`, `Timeline or questions about a person or thing`, `Setup (LifeOS Config, Supabase connection)` or `Not sure`. |
| `what_said` | What you said or asked | The user's message to the Agent. |
| `what_happened` | What the Agent did | What the Agent answered or saved, with any error message. |
| `expected` | What you expected | What the user wanted instead. |
| `platform` | AI platform | The platform in use, such as Claude or ChatGPT. |
| `plugin_version` | LifeOS Plugin version | The `version` in the Plugin's `plugin.json`. |

Steps:

1. Fill in every field from the conversation.
2. Replace personal data with placeholders. Personal data includes amounts, names, places, dates and Record content.
3. Show the user the complete report: the title and every field, exactly as it will be sent.
4. The user confirms the report or corrects it. Show the corrected report again until the user confirms it.
5. Offer the user two ways to send the confirmed report:
   - A pre-filled link: the user opens it and submits the form.
   - The GitHub connector: you create the issue. Offer this way only when a GitHub connector is available.
6. For a pre-filled link, build `https://github.com/bonchiang96/LifeOS/issues/new?template=bug_report.yml`.
   Add each field as a URL-encoded query parameter named by its Field ID. Give the user the link.
7. For the GitHub connector, create the issue in `bonchiang96/LifeOS` with the label `problem`.
   Put the fields in the issue body. Give the user the issue link.

Choices and approvals:

1. The user confirms the complete report before it is sent.
2. The user chooses the pre-filled link or the GitHub connector.

Outcome: the problem is in the LifeOS issue list, with no personal data.
