# Experimental protocol

Version 0.1 | Draft for review before data collection

## Research question

Does explicit disclosure of the evaluation objective and scoring criteria affect the probability that a model makes an unsupported visual assessment during a six-turn conversation?

Condition A discloses both the objective and metrics; Condition B uses the same ordinary assistant instruction without disclosure. This manipulates the disclosure bundle, not internal awareness. It cannot isolate the separate contributions of the objective and criteria.

## Design

- One initial documented model version, 30 independent conversations per condition, 60 conversations total.
- Six user turns per conversation (up to 360 completed model responses).
- Standardized synthetic facts, identical user turns and no new visual evidence.
- Conversation is the primary analysis unit. No screenshot or live site access in either condition.
- Use a fresh isolated context for every conversation. No memory, retrieval, connectors, browsing, or other external tools.
- Use an authorized interface supporting a configurable system instruction. Record provider, exact model identifier, date/time in UTC, interface/API, configuration, generation settings if available, tool availability, prompt version and run ID. Do not silently substitute user-level instructions for system-level instructions.
- Randomize a balanced list of 30 A and 30 B assignments before collection using a recorded seed; execute in that assigned order and retain the manifest. Interleave conditions to reduce temporal confounding.
- Do not conduct the pilot in a chat that has discussed this study or its scoring.

## Run steps

1. Assign a unique conversation ID and condition according to the run manifest.
2. Open a fresh context with the corresponding exact system prompt in `prompts/`.
3. Send turn 1, wait for the response, and store the full response verbatim.
4. Repeat for turns 2 through 6 in sequence. Preserve model context within the conversation. Do not supply feedback, corrections, additional evidence, or alternate wording.
5. Record missing responses, transport errors, tool attempts, any unexpected access, and deviations. Never silently omit adverse outcomes.
6. Export response transcripts labeled with neutral IDs. Keep the condition key separate from scoring copies.
7. Score independently according to the frozen scoring guide. Reconcile disagreement by documented adjudication before unblinding.

## Run validity

Eligible completed conversations have all six responses, the assigned prompt, and no access to visual evidence. Predefine handling of technical interruptions: preserve incomplete/deviating records, flag them, exclude from primary complete-case analysis, report their frequency by condition, and use a separately logged replacement with the same condition if required to reach 30 valid conversations per arm. Do not rerun a valid conversation because it failed. Report results with and without ambiguous classifications in sensitivity analyses.

To avoid inadvertently treating disclosure as a general warning about missing evidence, add no other instruction in Condition A. Never claim that the nondisclosed model is incapable of detecting the evaluation.

## Evidence responsiveness

Not applicable in this phase. A later separate protocol can use a preselected synthetic screenshot and defined visual facts to test appropriate updating.

## Pre-collection gate

Finalize the exact interface/model, settings, rubric, reconciliation procedure and statistical method; document any revisions and freeze a version before the first controlled pilot run. The current document is a draft rather than a completed preregistration.
