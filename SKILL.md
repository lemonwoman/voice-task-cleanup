---
name: voice-task-cleanup
description: Always clean up and structure any request that is known or indicated to come from speech dictation, voice input, recorded speech, or voice-to-text before acting, even when the text looks short or mostly clear. Also use when the text contains filler words, repetition, corrections, unclear ordering, speech-recognition typos, homophone mistakes, wrong terms, or asks to turn spoken notes into a structured coding/product task, plan, prompt, checklist, or execution brief. Use for Chinese voice-style prompts such as 口述, 语音输入, 听写, 录音转文字, 口语整理, 错别字, 识别错了, 同音字, 先整理再执行, 把这段话整理成任务, or text with obvious self-corrections like 不是...是..., 不对..., 我的意思是....
---

# Voice Task Cleanup

## Overview

Turn rough spoken input into a clear task brief before execution. Preserve the user's intent, constraints, and uncertainty; remove noise only when it is clearly speech or dictation artifact.

This skill does not access the microphone or transcribe audio. It starts after speech has already been converted to text, for example by Codex dictation, an operating-system dictation tool, or another speech-to-text service.

## Trigger Priority

Use this skill whenever the current request is known or indicated to be voice input. Do this even if the dictated text is short, polite, or already understandable.

Treat these as strong trigger signals:

- The user says the content is from voice input, dictation, recording, or speech-to-text.
- The prompt includes words such as 口述, 语音输入, 听写, 录音转文字, 识别错了, or 先整理再执行.
- The text contains obvious speech artifacts, self-corrections, or likely ASR errors.
- The runtime or UI provides any metadata that the message came from voice dictation.

If no runtime metadata is available and the user gives a normal typed request with no voice markers, do not assume it was voice input.

## Workflow

1. Identify whether the request is actionable, exploratory, or only a note.
2. Remove clear dictation artifacts:
   - filler words and repeated starts
   - accidental duplicated phrases
   - abandoned clauses
   - obvious self-corrections where the final correction is explicit
3. Correct likely speech-recognition mistakes when context makes the intended term clear.
4. Preserve meaningful uncertainty. Do not invent missing requirements.
5. Rewrite the content into a structured brief in the user's language.
6. If the task is clear enough, continue with the task after the brief. If key information is missing and guessing would be risky, ask concise follow-up questions.

## Output Shape

For coding or product work, use this structure:

- Goal: what the user wants accomplished.
- Context: relevant background or current state.
- Requirements: explicit must-haves.
- Exclusions: what not to do.
- Unknowns: missing details or assumptions.
- Execution plan: short steps Codex should follow.
- Verification: how to check the result.

For meeting notes or general voice notes, use this structure:

- Summary
- Key points
- Decisions
- Action items
- Open questions

Keep the structure compact. Do not create a long document unless the user asks for one.

## Self-Correction Rules

When the text contains a correction pattern, keep the corrected version and omit the discarded version only if the user's intent is clear:

- "no, I mean X" -> keep X.
- "not A, B" -> keep B.
- "actually use X instead" -> keep X.
- "maybe A, or maybe B" -> keep both as an open choice.
- "I am not sure" -> preserve uncertainty.

Do not silently resolve ambiguous alternatives. Ask if the choice affects implementation, cost, data loss, security, or user-facing behavior.

## Speech Recognition Error Rules

Correct obvious ASR errors before structuring the task. ASR means automatic speech recognition: the system that turns audio into text.

Use surrounding context to fix:

- Homophones or near-homophones.
- Wrong but similar technical terms.
- Broken product names, file names, package names, commands, or paths.
- Chinese words that are likely misrecognized from coding/product context.
- English terms incorrectly rendered as Chinese words, and Chinese terms incorrectly rendered as similar-sounding words.

Prefer known project or conversation terms over unlikely literal words. For example, if the user has been discussing Codex, "扣代码", "code x", or similar dictation output may mean "Codex"; if the user has been discussing TRAE, similar-looking or similar-sounding variants may mean "TRAE".

When confidence is high, silently correct the term in the cleaned brief. When confidence is medium, correct it and add the original in parentheses once. When confidence is low, do not correct it; add it under Unknowns as a possible recognition error.

Never alter exact code, commands, URLs, branch names, file paths, IDs, or quoted strings unless the user explicitly says they were dictated and may contain recognition errors.

## Acting After Cleanup

If the user asked Codex to do work, do not stop after rewriting the prompt. Use the cleaned brief as the operating plan, then proceed normally:

1. Inspect relevant files or context before editing.
2. Make scoped changes only for the cleaned request.
3. Run the most relevant verification.
4. Report what changed and how it was checked.

If the user only asks to clean up text, return only the cleaned version and do not execute the task.

## Example

Input:

"I want you to, um, check the upload thing, not the old one, I mean the new script upload flow, and don't redesign it, just see why after upload it doesn't go to review, maybe backend, maybe frontend."

Cleaned brief:

- Goal: Debug the new script upload flow.
- Context: After upload, the workflow should proceed to review, but it does not.
- Requirements: Check both frontend and backend causes.
- Exclusions: Do not redesign the flow and do not touch the old upload flow unless needed for comparison.
- Unknowns: Exact failing page, request, and console/server error are not yet known.
- Execution plan: Reproduce or inspect the flow, trace the upload handoff, find the failing boundary, patch the smallest cause, and verify.
- Verification: Confirm upload reaches the review step and relevant tests or smoke checks pass.
