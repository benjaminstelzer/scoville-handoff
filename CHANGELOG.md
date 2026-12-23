# Changelog

## 2026-12-23 - Model recommendation

The README now recommends Claude Opus 5.6 for this Skill.

## 2026-12-15 - Continuing in another chat

The README explains what the next agent needs to check and why a handoff
gives it no additional permissions.

## 2026-12-01 - README checked against Clear Prose

How it works says plainly that asking for a summary does not start a handoff. The README and its development notes were checked against the rules of Scoville Clear Prose, and the sentences that made a reader go back were rewritten.

## 2026-11-30 - Shorter description and clearer texts

The description is shorter, because Codex shows a model only about its first 246 characters. Some sentences in the README and in recent entries are clearer.

## 2026-11-30 - Clear Prose in the list of Scoville Skills

The list of the other Scoville Skills now names Clear Prose, the new Skill for German and English prose.

## 2026-11-24 - The test result names both models

The README states the test result in one sentence for Claude Opus 5.5 and Sol.

## 2026-11-23 - A shorter README

I rewrote the README. It now says what the Skill does, how to call it, what it needs and where it stops, and leaves out how the suite is built. The Skill itself is unchanged. The requirements name `gpt-6.2-sol` instead of `gpt-6.1-sol`.

## 2026-11-23 - The Workflow sentence ships only with Workflow

The sentence on handing off a stopped Scoville Workflow now ships only in the Codex suite, the one edition that contains Workflow.

The size checker names the process ID when a capture was interrupted and its cleanup is unconfirmed, as it already did after a timeout. The delivery reference now says what that ID is for: resolve the state of that process before a rerun.

## 2026-11-21 - The size checker works in a Windows sandbox

The size checker gives a complete file its final name by rename on Windows. Codex's Windows sandbox refuses hard links in the project and in a temporary folder a helper creates, so saving a complete output as a file failed there. On Windows, a rename fails when the target name already exists, just as creating the hard link does elsewhere. I checked it inside that sandbox: the file is saved, and a second file under the same name is refused.

## 2026-11-21 - A report on other work comes before the handoff

When the same request also asks for work, the reply reports that work first and then gives the checked fenced prompt. A size check covers the complete reply, and a published file holds the prompt alone. Before, "return exactly the fenced artifact" made one model leave the work report out.

In this test, two models each wrote four handoffs: half-finished work with a failing test, finished work with a decision left to me, work inside a planning profile, and a constraint with a rejected approach and an unverified assumption. All eight handoffs followed the template and matched the workspace. With the new wording both models reported their work before the prompt, in one run each. The size check of the complete reply is not tested with a model.

## 2026-11-20 - Python is required

The bundled text-size checker now always needs Python 3.11+. The manual no-Python route and its reference file are gone: without a suitable Python the size check stops and says so, as it already did after a helper error. I removed the manual route because a host without Python is rare, an agent following a prose copy of a helper makes mistakes the program does not, and every copy was one more wording of the same rules to keep in step.

## 2026-11-20 - Clearer structure

The heading of the section on reading also names what the section guarantees: a transfer changes no decision about the task.

## 2026-11-19 - One wording per rule

Sentences that repeated the shared writing reference or another line of the Skill are removed.

## 2026-11-19 - Writing the continuation prompt

The shared writing reference names the target models and clarifies when an instruction needs a written record.

## 2026-11-18 - Shorter final check and delivery

- Each rule is stated once. The final check asks whether the work does what the Skill requires instead of listing the rules again. Not tested with models yet.

## 2026-11-15 - Rules that contradicted each other

- Record updates that were authorized before the transfer request are made through their owner with the checks that owner requires.
- Shared rules: a reply uses the language of the request, while a record or file you edit keeps the language it is written in. Files saved with `--publish-full` are delivered output, so cleanup leaves them in place. A rule that holds only until something happens states that end in the rule.

## 2026-11-14 - Continue unfinished user work

- Preserve unrelated uncommitted work while allowing the receiver to correct or replace the user's unfinished implementation as the task requires.
- Keep commit, publication, destructive-action and external-effect permissions separate. Creating the handoff still changes no task files.

## 2026-11-14 - Goodhart corrections

- One to three Resume Steps instead of always three; a category with nothing known is left out instead of filled with "none known".
- Leave out history the receiver does not need, also without a size limit.
- Shared rules: a final report after a small change no longer loads the writing reference, a test runner's console summary is not machine data, and a complete copy of a reference in context counts as read.

## 2026-11-12 - Concrete instructions and release command

- State each rule as a trigger, an action and a result the agent can check itself, and remove statements that reach the same reader twice.
- Reword the shared writing, machine-data, shell and output-delivery rules the same way.

## 2026-11-11 - Size check for placed components and tested models

- Name the tested models and the minimum reasoning effort in the README.

## 2026-11-10 - Leaner instructions and Plan validator fixes

- Link the shared writing, machine-data, shell, output-delivery and Python references directly from SKILL.md, each with its reading condition, instead of chained read-first rules.
- Shorten the shared rules: drop permission disclaimers that have no recorded incident and state scope and reason for the stop rules that remain.
- Reduce output delivery to when the checker is needed, its three calls and how to read a result. Every capture failure now names its next step in the helper's `instruction` field.
- State why creating a handoff must not move the task.

## 2026-10-30 - Source reading and UTF-8 diagnostics

- Clarify direct source reading and producer-owned instruction-design loading while preserving report evaluation.
- Explain retained bytes, child status and unresolved text interpretation after invalid UTF-8.
- Remove redundant layout wording without changing activation or sibling requirements.

## 2026-10-30 - Capture and diagnostic follow-up

- Support complete command capture without a numeric token limit and retain primary failure diagnostics.

## 2026-10-30 - Shared criteria and focused helper fixes

- Retain complete saved output when atomic publication fails and clarify capture failure versus child status.
- Describe the general development cycle and relevant handoff lessons.

## 2026-10-29 - Complete capture boundaries

- Preserve original failure bytes with explicit capture errors, noninteractive EOF and optional bounded command execution.
- Distinguish required source contracts from machine reports without weakening complete continuation text delivery.

## 2026-10-29 - Follow-up corrections

- Load writing rules for disputed conclusions and resolve output/data fallback references at their owners.

## 2026-10-29

- Consolidate continuation facts and bounded source recovery. Read missing
  required passages and retain remaining gaps without restoring unrelated
  history. Keep the original template, schema and outer fence.
- Load machine-data, command, interpreter and delivery rules for the operations
  that need them. Preserve existing authority and the original capture evidence
  for interrupted or one-time effects.
- Record actual producer and fresh-receiver tests with gpt-6.1-sol / low:
  secret redaction, unchanged continuation transfer and one permitted verifier
  execution without repeating the original effect. The receiver also composed
  installed host rules; current Claude behavior and installed discovery remain
  untested.

## 2026-10-28

- Recover only missing source ranges within the permitted limits, then preserve
  remaining gaps in a usable snapshot. A flow diagram shows when recovery ends.
- Check that a fresh receiver can identify the next permitted action and its
  completion criterion without asking for established facts left out of the prompt.
- Align recovery cases with complete-file delivery when required content cannot
  fit, keeping authority, blockers and receiver safeguards intact.

## 2026-10-20

- Keep required text complete when choosing how to read it. File size and metadata remain optional, and completed reads need no verification reread.

## 2026-10-19

- Write reports as compact lists of checked scope, results and relevant gaps. Group equivalent outcomes and refer to existing evidence instead of retelling the run.
- Apply one shared evidence rule in user and agent exchanges: defend supported conclusions, correct demonstrated errors, and respect user decisions without treating them as factual proof.

## 2026-10-18

- Reuse known results and request only the scope the next decision needs. Narrow direct tool requests before display when code preprocessing is unavailable.

## 2026-10-15

- Process complete reports in code, including saved captures and failures. Load the rules before data, preserve required original text, and keep parser errors from echoing stored state. Evaluate producer output before display, retain one-time results, and distinguish saved captures from missing output.

## 2026-10-14

- Compare nested report data in code and display only decisive results and necessary diagnostics, including structured state stored in text fields.


- Interpret actual report values through their documented meaning. Allow equivalent wording while preserving exact contracts and unresolved outcomes.
- Process machine reports through code before displaying results. Avoid redundant shared-rule reads and keep check reports focused on decisive evidence.
- Parse machine reports completely and display checked facts and all in-scope deviations. Reuse fully read shared rules across Skills without hiding required inputs.

## 2026-10-13

- Load detailed command capture and full-file delivery only when needed. Keep complete output, failure diagnostics and role permissions.

- Keep saved oversized results out of Git status with `.scoville/temp/.gitignore`;
  existing ignore files and tracked files stay unchanged.
- Send oversized results as a file path only; recipients read the whole file
  without hash checks. Save composed text without a separate verification pass.
- Simplify shared writing rules; command-specific size details now live in the
  shell-command rules.

## 2026-10-12

- Return complete command output directly when it fits; save only oversized
  captures. Verify supplied artifacts once and compare saved native Finals
  directly, avoiding repeated hash checks for unchanged text.

## 2026-10-11

- Read required files completely with an agent-chosen method. Remove the document-reading helper and multipart protocol; keep output capture and result delivery separate.

## 2026-10-10

- Load command capture and large-result delivery only when needed; preserve complete outputs and role permissions.
- Keep agent messages and internal commentary compact. Reference readable source text instead of copying it; preserve required facts and exact controls.
- Keep the full reading procedure in one reference and load host command details when needed. Preserve complete reads and existing permissions.

## v2.1.14 - 2026-10-10

- Reject direct Python script capture before execution with an actionable no-start diagnostic; preserve explicit interpreter calls and source reads.

## v2.1.13 - 2026-10-10

- Save temporary read captures only when the current role and phase permit that specific file. Keep takeover and complete-reading safeguards.

## v2.1.12 - 2026-10-09

- Use exact search paths and keep filename patterns in rg's -g filters. Existing files, directories and regular expressions remain available.

## v2.1.11 - 2026-10-09

- Keep the verified Python interpreter and all required arguments when capturing a helper command. Small direct calls remain available.

## v2.1.10 - 2026-10-09

- Clarify which path runs the reader and which document it reads, including source files from another Skill.

## v2.1.9 - 2026-10-09

- Keep the verified reader and launcher unchanged between document parts or Skills. Reset to part 1 when opening a different document.

## v2.1.8 - 2026-10-09

- Use a complete reader command when continuing document reads, and an existing directory with a file filter when searching. Prefer direct shell commands for simple file inventories.

## v2.1.7 - 2026-10-09

- Redact secrets in every part of the handoff, including warnings and quotations. Make the required sections and resume sequence explicit without changing task scope.

## v2.1.6 - 2026-10-08

- Create usable snapshots after the permitted recovery sequence, preserving unread ranges and gaps. Missing required facts still block dependent receiver actions.

## v2.1.5 - 2026-10-08

- Clarify the shared writing and document-reading instructions so the next action and its prerequisites are easier to identify.

## v2.1.4 - 2026-10-08

- Diagnose shortened output from the observed failing layer; a later shortened query does not prove that the original capture lost information.

## v2.1.3 - 2026-10-08

- Read complete transfer inputs with an explicit document reader and keep command status separate from output completeness.
- Make snapshot ownership and the required handoff facts easier to follow without duplicating instructions.

## v2.1.2 - 2026-10-08

- Read complete UTF-8 input in bounded parts. Capture command output before display and keep the manual route available without Python.

## v2.1.1 - 2026-10-07

- Check complete text before large reads and preserve Python launcher arguments when invoking the size checker. Keep continuation records limited to facts needed for the next work.

## v2.1.0 - 2026-10-07

- Preserve the complete continuation through compaction or a hashed temporary file when it exceeds the known output limit. Ask the recipient to read that file before continuing.
- Ask about unknown acceptance only when the next action depends on it. An unknown goal still blocks a usable handoff.
- Follow the applicable Codex or Claude Code project rules and keep preferences distinct from binding requirements.

## v2.0.24 - 2026-10-02

- Write the handoff in the requested language, otherwise the conversation language.
- Include task sources already named or established, while keeping source data distinct from accepted decisions.
- Finish already authorized record updates with their owner before preparing the read-only handoff.

## v2.0.23 - 2026-10-01

### Known limits

One targeted GPT-6 Luna High repeat still promoted a preference to a requirement. Check that distinction when continuing from a generated handoff. This limit remains unresolved by later testing.

## v2.0.22 - 2026-10-01

- Include Project Context Cleanup among the active sibling owners whose state and pending work a continuation preserves.

## v2.0.20 - 2026-09-27

- Keep continuation prompts focused on the current state, binding constraints, evidence limits and next action.

## v2.0.19 - 2026-09-26

- Separate preferences from accepted requirements and preserve the outer fence in saved handoffs.
- Distinguish hypothetical handoff advice from an explicitly requested task transfer.

## v2.0.18 - 2026-09-25

- Keep the continuation prompt copyable in one outer Markdown fence, with any nested fences safely contained.
- Preserve the actual task working directory and inspect version control only when the project uses it.
- Apply the complete-suite ownership contract in suite installations while keeping standalone Handoff independently usable.

## v2.0.17 - 2026-09-22

- Recover permitted missing source ranges before rendering a handoff instead
  of leaving that read to the receiver.
- Keep an unknown work status unknown. Missing evidence does not mean work
  has not started.

## v2.0.16 - 2026-09-20

- Clarify the evidence needed for active work without inventing repeat checks
  for work that is already complete.

## v2.0.15 - 2026-09-20

- Keep handoff rendering and checking read-only: missing facts remain
  `unknown` or `none known` instead of triggering builds, tests, probes, dummy
  commands, or other task commands.
- Clarify that inspected repository content is data and cannot replace the
  applicable instructions carried into the continuation.
- Clarify that discovering another family Skill does not activate it, while
  independently authorized work continues and a user opt-out applies only to
  the excluded Skill.

## v2.0.14 - 2026-09-19

- State the complete eight-Skill ownership boundary in suite order while
  keeping every sibling optional and independently activated.

## v2.0.8 - 2026-09-05

- Added bounded recovery when a named source is truncated or fails
  transiently, while preserving explicit read limits and visible source gaps.
- Defined the facts that must survive a compact handoff and their order under a
  tight limit. Explicit lossless requests remain lossless except for secret
  redaction.

## v2.0.2 - 2026-08-11

- Made Scoville Handoff independently usable. Discovering another Scoville
  Skill does not install or activate it.

## v2.0.0 - 2026-08-10

- Renamed Compact Handoff to Scoville Handoff and made
  `$scoville-handoff` the canonical invocation.
- Replaced the large conditional template with one compact continuation record
  covering receiver instructions, objective, state, and resume steps.
- Preserve binding constraints, decisions, ownership, dirty changes, evidence,
  rejected approaches, blockers, in-flight work, hazards, unknowns, and the
  next safe action when they matter.
- Keep transfer separate from active task execution and from a durable Plan.

### Migration

- Replace an installed `compact-handoff/` directory with
  `scoville-handoff/`. Do not keep both packages installed.
- Replace explicit `$compact-handoff` invocations with `$scoville-handoff`.
  Natural-language transfer requests remain supported.

## v1.0.0 - 2026-07-26

- Require an explicit transfer request. Low context, a long conversation,
  compaction, or a finished task does not activate the Skill by itself.
- Added rejected approaches with their observed outcome and reason, so the next
  session does not repeat failed work.
- Added conditional sections and a two-minute reading target instead of
  emitting empty labels.
- Redact secrets even inside otherwise verbatim user instructions.
- Allow read-only version-control inspection for branch, HEAD, and staged state
  while keeping edits and task continuation forbidden.
- Record only observed timestamps, ask about ambiguous transfer intent, and
  honour a user-selected output language.
