# Changelog

## 2026-12-01 - README checked against Clear Prose

How it works says which file holds what, and that Steps have only a status. Editing from one session at a time is now a limitation of its own, with the reason. The README and its development notes were checked against the rules of Scoville Clear Prose, and the sentences that made a reader go back were rewritten.

## 2026-11-30 - Shorter description and clearer texts

The description is shorter, because Codex shows a model only about its first 246 characters. The cases it excluded now stand at the start of the Skill. Some sentences in the README and in recent entries are clearer.

## 2026-11-24 - The test result names both models

The README states the test result in one sentence for Claude Opus 5.5 and Sol.

## 2026-11-23 - A shorter README

I rewrote the README. It now says what the Skill does, how to call it, what it needs and where it stops, and leaves out how the suite is built. The Skill itself is unchanged. The requirements name `gpt-6.2-sol` instead of `gpt-6.1-sol`.

## 2026-11-23 - The duplicate-ID advice names the next free ID, a Goal of `[]` is rejected

After a duplicate Work Item ID the validator now names the next free ID itself and says that the marked line is the second occurrence in the file, not necessarily the newer item. The advice of the entry below left the calculation to the agent and could be read as pointing at the older item.

A Goal that holds only `[]` is rejected like an empty one. The earlier advice for an empty Goal had recommended that marker, and a Plan saved that way passed the check without a Goal.

The heading of the entry below said "The Goal rule names no examples". Only the sentence on working conditions lost its examples. I corrected the heading.

## 2026-11-23 - The sentence on working conditions names no examples, validator advice that can be followed

The sentence that keeps conditions on the working process out of Goal and Non-goals no longer names examples. The two it named, when work may start and what a session may touch, were the conditions of the test task, so the run after the change showed little. One run with `gpt-6.2-sol` on the sentence without examples created a first Plan from the same request: the result limit stands in Goal, the exclusion in Non-goals, "do not implement yet" appears nowhere, and the limit on what to access stands in the Instructions of both items. That is one run. It fits the sentence and does not prove it.

After a duplicate Work Item ID the validator advised running the next-ID helper, which stops on the same duplicate. It now says to take the ID one above the highest in the Plan. For an empty Goal one helper message advised `[]` while the validator says that Goal needs authored content. Both now say the latter. A Decision is deleted only when no kept Decision names it in `superseded_by`. Before, deleting it left the kept Decision without the link the validator requires.

The size checker names the process ID when a capture was interrupted and its cleanup is unconfirmed, as it already did after a timeout. The delivery reference now says what that ID is for: resolve the state of that process before a rerun.

## 2026-11-21 - Working conditions stay out of Goal and Non-goals

Goal and Non-goals describe the result. A condition on the working process, such as when work may start or what a session may touch, is neither. Where it binds later work it goes into the item's Instructions. In a test run a model had written "do not implement yet" and a limit on that session into Goal and Non-goals of a new Plan. One run with `gpt-6.2-sol` after the change created a first Plan from a request that named a result limit, an exclusion and the same two working conditions: the limit stands in Goal, the exclusion in Non-goals, and the working conditions appear nowhere in the Plan. The defect had appeared in one run, so one clean run fits the sentence and does not prove it.

The progress reference asked for the selector's position mode first when the recorded facts disagree. But that disagreement only shows after the direct read of the Work Item, and position mode was meant to come before that read. It now asks for position mode when the Work Item ID is unknown or a recorded return matters, and after the direct read when the facts disagree.

Two runs in Codex with `gpt-6.2-sol` covered everyday maintenance: adding a Work Item ahead of an existing one with a Decision, and creating the first Plan in a project without a profile. Both left a valid profile and touched no code.

## 2026-11-21 - The size checker works in a Windows sandbox

The size checker gives a complete file its final name by rename on Windows. Codex's Windows sandbox refuses hard links in the project and in a temporary folder a helper creates, so saving a complete output as a file failed there. On Windows, a rename fails when the target name already exists, just as creating the hard link does elsewhere. I checked it inside that sandbox: the file is saved, and a second file under the same name is refused.

## 2026-11-21 - Example annotation names the current default

The `[execute: ...]` example in the authoring reference names `gpt-6.2-sol`, the model Workflow's bundled pairs now use.

## 2026-11-21 - The Evidence limit stands where Evidence is written

The validator allows 200 characters for Evidence as plain text, or 200 per entry in a bracketed list. That limit stood only in the validator, and an Evidence edit alone needs no validation, so in a test a model wrote a longer entry and handed over an invalid profile. The progress reference now states the limit. In one later run per model the profile stayed valid, once as plain text and once as a list.

## 2026-11-20 - Lean Plan

Plan is the Skill I use most, and an everyday step loaded several thousand words to use a few hundred. I cut it down to what keeping a Plan needs: create it, resume after an interruption, finish a Step, record a Decision, validate.

- The Skill now consists of SKILL.md and four references: authoring (create Plans and Work Items), progress (start, resume, finish), decisions, and maintenance. Maintenance loads for changes to a started item beyond its progress fields and, on request, for repair, cleanup, cancellation, deletion and activating or switching a Plan.
- The references for reading, repair, the Plan lifecycle, granularity and the Decision format are merged into these files or removed.
- Retired formats are no longer described: the `Next action` field, Steps without status, the `Deferred` and `Prioritized` title prefixes and Decision transition batches. Plans in the old format still validate, but the Skill no longer explains how to read or convert them.
- The selector and validator explain their own output, options, exit codes and diagnostics. The instructions no longer repeat them.
- On ten everyday tasks with one run each, `gpt-6.2-sol` completed all ten with the shortened Skill against seven with the version before, and Claude Opus 5.5 nine against eight.

## 2026-11-20 - Python is required

The selector, the validator and the text-size checker now always need Python 3.11+. The manual references for selecting context, inspecting a Plan and checking sizes without Python are gone: without a suitable Python the affected operation stops and says so, as it already did after a helper error. I removed the manual routes because a host without Python is rare, an agent following a prose copy of a helper makes mistakes the program does not, and every copy was one more wording of the same rules to keep in step.

## 2026-11-20 - Clearer structure

The progress reference has separate sections for reading, recovery after an interruption, the continuation contract and safe writing. Rules for recovery and for the precedence of a newer direction sit where an agent loads them in that situation. Cleaning up Decisions has one list of what is kept, with authority and permissions both on it. Procedures that stood without a heading at the top of a reference have one.

## 2026-11-19 - One wording per rule

Rules that stood in two or more places (the entry point and a reference, two references, or the shared references) now stand in one, with a link where a reader needs it. No rule was dropped. Where two wordings differed in content, both stay until I decide which one holds.

## 2026-11-19 - New work and Decisions

The entry point groups the rules for routing new requests and for recording and linking Decisions. The authoring reference links directly to those rules.

## 2026-11-18 - Repeated completion and validation rules removed

- Each rule is stated once. The final check asks whether the work does what the Skill requires instead of listing the rules again. On ten everyday tasks with one run each, `gpt-6.2-sol` completed all ten with the shortened Skill against seven with the version before, and Claude Opus 5.5 nine against eight.

## 2026-11-15 - Rules that contradicted each other

- A Decision whose choice you have already made is recorded as accepted without a further question. A proposed Decision that turns out temporary or duplicate is rejected; an accepted one is deprecated.
- A done or cancelled Work Item needs Evidence; a cancellation without observed work records your direction and its date. `[]` remains valid on an open item.
- Cancelling a Work Item that is not the current one keeps `current_item`. Switching away from an active Plan removes its `current_item`, and a completed Plan requires every item to be terminal.
- Your model or reasoning choice for a Step is kept in the Step's execution annotation.
- The complete profile is validated after an update that adds or removes a Plan, Work Item, Decision or link; other record edits need no validator run.
- Helper output that may exceed the display limit is captured with `--publish-full`; `--max-output-tokens` is added only with a declared limit.
- Uncovered work that needs a record is authored in an existing complete profile; without one, the profile table decides.
- Shared rules: a reply uses the language of the request, while a record or file you edit keeps the language it is written in. Files saved with `--publish-full` are delivered output, so cleanup leaves them in place. A rule that holds only until something happens states that end in the rule.

## 2026-11-14 - Goodhart corrections

- Work that no Work Item covers, that you did not ask to plan and that finishes in the session is done directly, also during a running Work Item. A planning profile alone no longer makes work Plan work.
- A Step status or Evidence edit needs no validator run of its own; validate once after an update that changes status, records or links.
- Evidence names what was run or inspected and what it showed.
- A Decision records a choice between design or product alternatives; activating, cancelling or deleting lives in status fields. An open question becomes a proposal only when the dependent work stops before you answer.
- A Decision section with nothing to record holds `[]` instead of an invented consequence or trigger.
- Shared rules: a final report after a small change no longer loads the writing reference, a test runner's console summary is not machine data, and a complete copy of a reference in context counts as read.

## 2026-11-12 - Concrete instructions and release command

- State each rule as a trigger, an action and a result the agent can check itself, and remove statements that reach the same reader twice.
- Reword the shared writing, machine-data, shell and output-delivery rules the same way.

## 2026-11-11 - Size check for placed components and tested models

- Name the tested models and the minimum reasoning effort in the README.

## 2026-11-10 - Leaner instructions and Plan validator fixes

- Fix: a done or cancelled Work Item that depends on cancelled work no longer makes the profile invalid, so a Plan with cancelled dependent work can be closed.
- Fix: a profile without Decisions stays valid after a fresh clone, where Git drops the empty `docs/decisions` directory. Proposal inventory and next-ID lookup treat it as empty too.
- Link the shared writing, machine-data, shell, output-delivery and Python references directly from SKILL.md, each with its reading condition, instead of chained read-first rules.
- Shorten the shared rules: drop permission disclaimers that have no recorded incident and state scope and reason for the stop rules that remain.
- Reduce output delivery to when the checker is needed, its three calls and how to read a result. Every capture failure now names its next step in the helper's `instruction` field.
- Add contents lists to references over 100 lines.
- Record requested work that conflicts with Goal, Non-goals or a Decision as a todo item that states the stop, and link the open choice as a proposed Decision, instead of asking before writing.

## 2026-10-30 - Source reading and UTF-8 diagnostics

- Clarify direct source reading and producer-owned instruction-design loading while preserving report evaluation.
- Explain retained bytes, child status and unresolved text interpretation after invalid UTF-8.
- Remove redundant layout wording without changing activation or sibling requirements.

## 2026-10-30 - Capture and diagnostic follow-up

- Keep malformed Step diagnostics separate from legacy continuation and identify trailing whitespace and invalid batch dates.
- Support complete command capture without a numeric token limit and retain primary failure diagnostics.

## 2026-10-30 - Shared criteria and focused helper fixes

- Align selector and validator grammar, active selection, root boundaries and actionable source diagnostics.
- Keep recoverable full context, compact JSON and bounded nested-record warnings without promising a snapshot.
- Use host-neutral General guidance and describe the development cycle.

## 2026-10-29 - Consistent native records

- Share Plan section boundaries between selector and validator; preserve nested Goal headings and diagnose unowned text and actual parse failures.
- Keep malformed Markdown filenames visible during ID allocation and make selection diagnostics actionable.
- Align General fallbacks, activation and profile wording with the native contracts; preserve new Decision binding markers.
- Preserve failed capture bytes and bounded cleanup through the shared runtime helper.

## 2026-10-29 - Compatibility metadata

- Remove wording that could imply completed host tests from the compatibility declaration.

## 2026-10-29 - Follow-up corrections

- Restore early data and disputed-conclusion routes; link Goal constraints, protect non-terminal Plans and identify the owner of copied validator diagnostics.

## 2026-10-29

- Reuse known project lifetime and maintenance intent, and retain material clarifications in Goal or Non-goals for the next agent.
- Consolidate continuation and field guidance. Keep desired outcomes separate from observed evidence, and create no report merely to fit the Evidence field limit.
- Maintain only the relevant Decisions when creating a later Plan. Preserve live constraints and other active Plans; remove files only when their current contents are committed or deletion is explicitly approved. Broader cleanup remains an explicit maintenance task.
- Load machine-data, interpreter and output-delivery rules for their operations. Structural validation remains separate from permission, meaning and acceptance evidence.
- Align the Evidence repair diagnostic with its field rules, allow manual inspection of an explicitly named inactive Plan and clarify preservation of a Decision's necessary reasons.
- Targeted gpt-6.1-sol / low tests in Codex covered saved maintenance intent, material clarification and scoped Decision cleanup, including protected Decisions, untracked content and ordinary continuation. These fixture results do not establish broader lifecycle or other-host behavior.

## 2026-10-28 - Review corrections

- Describe execution and Plan ownership without legacy role names while preserving Step scope and continuation boundaries.

## 2026-10-28 - Instruction design

- Keep the context a fresh agent needs to resume Plan work in its existing fields, including completed effects, live authority and evidence limits.
- Clarify Decision maintenance and content changes with compact flows. Keep the same binding conditions, lifecycle and acceptance boundaries.
- Align manual dispatch context with the selector contract, shorten the activation description and derive initial Plan wording from authorized direction without a separate field questionnaire.
- Clarify that initial durable-profile authoring selects the first Plan and todo item without starting execution. An explicit draft or idle request takes precedence.

## 2026-10-28

- Keep Acceptance free of restated guarantees the work cannot plausibly break, and require a separate requirement before forbidding removal of an existing mechanism.

## 2026-10-20

- Keep required text complete when choosing how to read it. File size and metadata remain optional, and completed reads need no verification reread.

## 2026-10-19

- Write reports as compact lists of checked scope, results and relevant gaps. Group equivalent outcomes and refer to existing evidence instead of retelling the run.
- Apply one shared evidence rule in user and agent exchanges: defend supported conclusions, correct demonstrated errors, and respect user decisions without treating them as factual proof.

## 2026-10-18

- Reuse known results and request only the scope the next decision needs. Narrow direct tool requests before display when code preprocessing is unavailable.

## 2026-10-15

- Reuse applicable Decisions before adding new ones. Explicit maintenance can consolidate equivalent Decisions and retire proved temporary conditions and irrelevant links while preserving live constraints and historical review limits.
- Process complete reports in code, including saved captures and failures. Load the rules before data, preserve required original text, and keep parser errors from echoing stored state. Evaluate producer output before display, retain one-time results, and distinguish saved captures from missing output.

## 2026-10-14

- Compare nested report data in code and display only decisive results and necessary diagnostics, including structured state stored in text fields.
- Keep the original kind of work and full verification scope during Plan cleanup. Check all linked Decisions before marking their binding sections for compact delivery. Cleanup removes demonstrably irrelevant Decision links from unstarted items and adds none.


- Mark self-contained Decision sections for compact Workflow delivery; preserve binding conditions during explicit maintenance and link only applicable Decisions.
- Interpret actual report values through their documented meaning. Allow equivalent wording while preserving exact contracts and unresolved outcomes.
- Process machine reports through code before displaying results. Avoid redundant shared-rule reads and keep check reports focused on decisive evidence.
- Parse machine reports completely and display checked facts and all in-scope deviations. Reuse fully read shared rules across Skills without hiding required inputs.
- Recover a known Work Item directly; look up position when current records disagree or return directions matter.

## 2026-10-13

- Separate progress updates from authoring. Explicit maintenance can shorten old Goals and Decisions while preserving the choice, binding conditions and required checks.
- Load detailed command capture and full-file delivery only when needed. Keep complete output, failure diagnostics and role permissions.

- Keep saved oversized results out of Git status with `.scoville/temp/.gitignore`;
  existing ignore files and tracked files stay unchanged.
- Send oversized results as a file path only; recipients read the whole file
  without hash checks. Save composed text without a separate verification pass.
- Show selector commands directly and capture them only when an output limit
  applies. Clarify instruction order, Decision links on started items and Step
  completion rules during repair; remove duplicated succession sentences.

## 2026-10-12

- Return complete command output directly when it fits; save only oversized
  captures. Verify supplied artifacts once and compare saved native Finals
  directly, avoiding repeated hash checks for unchanged text.

- Follow required Workflow Step reviews when adding a missing implementation Step after closure findings.
- Write each Step's own completion condition and required checks. Preserve or
  make them explicit during authorized repair and cleanup without inventing requirements.

- Classify planning profiles before proposal inventory; preserve explicit
  initialization and bounded field reviews without bypassing helper errors.
- Remove obsolete preventive and ordered reading instructions from maintenance.

## 2026-10-11

- Make profile discovery and Work Item transition prerequisites explicit in decision tables.

- Read required files completely with an agent-chosen method. Remove the document-reading helper and multipart protocol; keep output capture and result delivery separate.
- Keep unsupported current-item statuses under their status diagnostic; reserve terminal-item selection guidance for done or cancelled work.
- Define one bounded original Step for Workflow execution. Remove grouped-Workflow claims from planning and state-reading references; keep selector ranges as inspection data.
- Allow one missing implementation Step for unchanged binding Acceptance after closure review, followed by normal execution, Step review and closure.

## 2026-10-10

- Load command capture and large-result delivery only when needed; preserve complete outputs and role permissions.
- Clarify task and owning-Plan language; unrelated questions do not translate records.

- Continue the same assigned group after host compaction; remove the obsolete automatic-rollover claim.
- Keep agent messages and internal commentary compact. Reference readable source text instead of copying it; preserve required facts and exact controls.
- Keep the full reading procedure in one reference and load host command details when needed. Preserve complete reads and existing permissions.

## v1.12.15 - 2026-10-10

- Reject direct Python script capture before execution with an actionable no-start diagnostic; preserve explicit interpreter calls and source reads.

## v1.12.14 - 2026-10-10

- Save temporary read captures only when the current role and phase permit that specific file. Keep takeover and complete-reading safeguards.

## v1.12.13 - 2026-10-09

- Use exact search paths and keep filename patterns in rg's -g filters. Existing files, directories and regular expressions remain available.

## v1.12.12 - 2026-10-09

- Keep the verified Python interpreter and all required arguments when capturing a helper command. Small direct calls remain available.

## v1.12.11 - 2026-10-09

- Clarify which path runs the reader and which document it reads, including source files from another Skill.

## v1.12.10 - 2026-10-09

- Keep the verified reader and launcher unchanged when continuing a document or opening one from another Skill. Change only the document or part arguments.

## v1.12.9 - 2026-10-09

- Use a complete reader command when continuing document reads, and an existing directory with a file filter when searching. Prefer direct shell commands for simple file inventories.

## v1.12.8 - 2026-10-09

- Recheck new IDs immediately before creation and reserve complete Work Item Acceptance for Work Item completion. Preserve full input and failure status when reading or transferring Plan context.

## v1.12.7 - 2026-10-08

- Make Plan selection, editing and paused continuation conditions explicit, so blockers are resolved before a dependent action.

## v1.12.6 - 2026-10-08

- Follow ordered preparation, writing and verification steps when editing Plan records.

## v1.12.5 - 2026-10-08

- Diagnose shortened output from the observed failing layer; a later shortened query does not prove that the original capture lost information.

## v1.12.4 - 2026-10-08

- Require Python 3.11+ consistently and distinguish the reader program from its document input.
- Preserve every binding Acceptance condition when remaining work changes owner. Keep field reviews read-only.
- Make manual selection and profile inspection use exact records, the current profile and strict UTF-8 decoding before display.

## v1.12.3 - 2026-10-08

- Read Markdown as documentation and use complete UTF-8 helper invocations. Capture selector diagnostics as well as successful context before display.
- Keep complete input available through bounded reads and preserve the manual route when Python is unavailable.

## v1.12.2 - 2026-10-07

- Define Acceptance through distinct necessary results and binding checks. Keep methods, test catalogs and history out of the field unless a method or check is itself required for acceptance.
- Allow explicitly requested Maintenance to shorten Outcome, Acceptance and Step wording, including started and completed items, without changing requirements or keeping another copy of the old text.

## v1.12.1 - 2026-10-07

- Keep Instructions limited to current conditions beyond the Steps. Retain concise results and required review occurrence in Evidence.
- Clean old and completed Plans through Maintenance without reconstructing history, archiving reviews or repeating completed checks.
- Show the real position fields when resuming work and provide directly usable selection commands. Check large inputs before reading them.

## v1.12.0 - 2026-10-07

- Query the next unused Work Item, Plan or Decision ID and a named item's structural start conditions without writing records or granting execution authority.
- Warn about likely text-decoding damage without treating intentional examples as invalid UTF-8 or repairing them automatically.
- Keep Plan updates focused on decisions and progress, preserve completed drafting notes as evidence, and reuse decisive checks for unchanged work.
- Preserve complete oversized context through compaction or a hashed temporary file, with clear diagnostics for invalid paths and arguments.
- Keep long Project and Plan history menus scrollable and their first and last entries selectable in Plan Viewer 1.4.3.

## v1.11.4 - 2026-10-03

- Report the required context size in budget errors and provide an invocation that returns the complete result.

## v1.11.3 - 2026-10-02

- Find all open Decision proposals, including unlinked choices and projects without an active Plan.
- Preserve fenced examples when selecting Plan context instead of reading their headings as part of the record.
- Explain invalid blocker, route and execution values with concrete correction guidance. Keep material human choices distinct from routine editing decisions.

## v1.11.2 - 2026-10-01

- Show Plan progress beneath the title in Plan Viewer 1.4.2. Collapse the Plan and current point independently, and keep long Step details out of the current-point header.
- Keep project, Plan and current-point labels compact with consistent type and spacing. The current point's description aligns with its heading.
- Distinguish a display-only scope mismatch from a real instruction conflict without changing the authorized work.

## v1.11.1 - 2026-10-01

- Record the active Work Item and actually started Steps before delegated execution. Read-only review preserves completed Step progress.
- Add Paused and Cancelled filters in Plan Viewer 1.4.1, covering every Plan point status.

## v1.11.0 - 2026-10-01

- Give each new Plan point at least one Step with explicit progress. Preserve older and mixed records, with unknown progress kept unknown.
- Replace Next action in new records with Steps and optional Instructions. Return active Step groups, paused context and linked open Decisions through the context helper.
- Repair proven Plan and Step progress from Evidence, original reports and actual results, without inventing completion or changing a read-only review.
- Ship Plan Viewer 1.4.0 with Step icons, written active groups, safe Next step selection, Instructions and linked open Decisions.

## v1.10.0 - 2026-09-29

- Continue explicitly requested Plan execution through eligible work while preserving recorded stops, priority conflicts and unresolved Decisions.
- Load the named manual procedures only when Python is unavailable in the general edition. Codex uses the packaged helpers without manual fallbacks.

## v1.9.4 - 2026-09-28

- Split unfinished work in a started Step into ordered Steps while preserving scope, acceptance criteria and completed evidence.
- Keep unresolved Decisions in a started item's next action until accepted, without changing its Decision links prematurely.

## v1.9.3 - 2026-09-27

- Report exact Evidence limits and invalid characters with concrete correction steps. Explain valid Decision scope spelling.
- Keep Plans and Decisions focused on execution-relevant facts, constraints and reasons.

## v1.9.2 - 2026-09-27

- Add accepted Decisions and make verified formal corrections to started Work Items without replacing them.
- Keep related test repairs in the existing scope and link concise evidence to retained reports.

## v1.9.1 - 2026-09-26

- Name an unresolved blocking decision before the concrete next action it prevents.
- Complete a final Work Item, Plan and active index together with retained evidence and full profile validation.

## v1.9.0 - 2026-09-25

- Select consecutive Step groups with the relevant Work Item and preserve explicit model choices.
- Simplify direct Plan editing while retaining validation, historical decisions and the general edition's manual route.
- Add plain-text Evidence and CRLF support in Plan Viewer 1.3.3. Older Viewers still need bracketed lists and LF.

## v1.8.0 - 2026-09-24

- Add independently configurable low, medium and high writing depth per plan point, with medium for unknown models.
- Preserve exact selected source text for Workflow dispatch and load unrelated proposal bodies only during a full audit.
- Keep manual selection outside the normal Python route. The new profile helper requires Python 3.11+.

## v1.7.7 - 2026-09-23

- Document the no-Python dispatch-unit selection procedure for exact Step
  ranges, dependency statuses, and complete referenced Decisions.
- Name the optional Decision-batch helper and its byte-exact SHA-256 alternative
  in compatibility requirements.

## v1.7.6 - 2026-09-22

- Use `scoville-workflow-for-codex` for optional Workflow dispatch integration.
  Workflow is available as a Codex-only Beta inside Scoville Suite.
- Keep the unchanged Plan Viewer v1.3.2 downloads available with this release.

## v1.7.5 - 2026-09-21

- Make Workflow-ready Steps describe the work and checks needed to execute them. Unknown complexity requires at least medium routing, with the final choice left to Workflow.

## v1.7.4 - 2026-09-21

- Let Workflow choose execution routing while Plan preserves supplied minimums and separates work with materially different risks. Keep model and reasoning choices distinct.

## v1.7.3 - 2026-09-20

- Bind validation to the complete records checked. Changed records need fresh structural validation, while authority, meaning and evidence still require judgment.

## v1.7.2 - 2026-09-20

- Give Plan sole ownership of native record wording and define language
  selection for existing and new Plans, Work Items, and Decisions.
- Clarify validation fallback, existing authorization, Goal normalization, and
  the family rule for independently activated Skills.

## v1.7.1 - 2026-09-20

- Show Plan point and Decision pagination above and below each long list. Both
  controls share the same page state, while only the lower status announces a
  page change to assistive technology.

## v1.7.0 - 2026-09-20

- Select an exact Step, adjacent range or whole Work Item for dispatch, keeping its Decisions while excluding unrelated Steps and later actions. Existing Plan files remain compatible.

## v1.6.0 - 2026-09-19

- Keep the Plan goal focused on current direction, with evidence and next actions beside their work.
- Record explicitly selected models or reasoning in Step annotations without confusing them with routing risk or rewriting started history.

## v1.5.0 - 2026-09-19

- Add a read-only context selector for the active Plan and relevant work. Malformed or oversized records receive a diagnostic instead of truncated context.
- Reject invalid structure and redirected paths, and report validator errors correctly on Windows.
- Allow explicitly approved adjacent Step groups with one scope and acceptance boundary.

## v1.4.4 - 2026-09-19

- Show each Work Item's ordered Steps in the companion viewer, so the Plan's
  subordinate actions remain visible without opening the source Markdown.

## v1.4.3 - 2026-09-19

- Check only the next item, current sources and relevant completed dependencies before starting work. Avoid rereading unrelated Plan history.

## v1.4.2 - 2026-09-19

- Verify the next item against current sources and completed work before execution, correcting stale assumptions. Keep Workflow integration optional.

## v1.4.1 - 2026-09-15

- Apply requests to add, remove, reorder, rewrite, or clean up Plan points
  directly. Only substantive future work becomes a Work Item. Maintaining the
  Plan never creates another Plan point.

## v1.4.0 - 2026-09-15

- Apply stops and corrections immediately, while queueing additional work without replacing the active task.
- Preserve requested return points, stable work order and dependencies. Write execution details where the responsible worker can find them.

## v1.3.9 - 2026-09-14

- Fix the release archive so the installable package has one `scoville-plan`
  root instead of a duplicated directory level.

## v1.3.8 - 2026-09-14

- Shape optional Steps for later Workflow assignments without activating Workflow. Separate materially different work and preserve related implementation and checks together.

## v1.3.5 - 2026-09-12

- Reuse available unchanged instructions, reload missing or changed references, and keep live record checks separate. Apply historical stops to their recorded subject and scope.

## v1.3.4 - 2026-09-11

- Report every proposed Decision without requiring a decision response to a status request. Ask for acceptance, rejection or revision when work depends on the proposal or the user requests decision handling.

## v1.3.1 - 2026-09-08

- Added compact writing rules and wording checks for native Plans, Work Items,
  and Decisions.
- Preserve facts, uncertainty, verification criteria, and immutable history
  when shortening records.

## v1.3.0 - 2026-09-07

- Added the responsive Scoville Plan Viewer for Windows, macOS, and Linux.
- Show active, completed, paused, blocked, and upcoming Plan points together
  with current and historical Decisions.
- Store the project registry in a portable XML file and fall back to the
  platform application-data directory when an installed app cannot write beside
  its executable.
- Refresh visible projects every four seconds and paginate after 100 Plan
  points or Decisions with keyboard focus restored after page changes.

## v1.2.14 - 2026-09-05

- Limit routine recovery and progress reads to the relevant complete blocks
  while preserving full-file change detection and complete validation.
- Keep completed records in their version-1 Plans. No archive format or
  automatic project conversion was introduced.

## v1.2.13 - 2026-09-05

- Fixed Decision batch inspection on Windows volumes where path and descriptor
  metadata report different creation times.

## v1.2.7 - 2026-08-11

- Made every Scoville Skill optional and independently usable. Discovering a
  sibling does not install or activate it.

## 2026-08-08 - Read-only native profile validator

- Added an optional read-only validator for complete native
  `format_version: 1` profiles with deterministic JSON or text diagnostics.
- Detect redirected paths, concurrent changes, graph defects, invalid Decision
  lifecycles, and incomplete reads without modifying project records.
- Keep manual inspection available when Python or the helper is unavailable.

## 2026-08-08 - Native Decisions and complete lifecycle

- Added native Decision records and complete lifecycle guidance without adding
  a CLI dependency.
- Added read-only recovery, profile initialization, Plan and Work Item changes,
  blockers, evidence, proposals, Decision lifecycle, and narrow repair through
  direct Markdown and YAML edits.
- Accept clear user choices and applicable project rules without asking for the
  same decision again.
- Store material inferred choices as proposals and require explicit acceptance,
  rejection, or revision before they become authoritative.

## 2026-08-08 - Initial release

- Added repository-native Plans and Work Items for durable planning, recovery,
  progress tracking, audits, and handoffs.
- Added conditional guidance for planning granularity and safe direct-file
  lifecycle changes under native `format_version: 1`.
