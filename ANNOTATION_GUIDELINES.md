# Annotation Guidelines

## Provenance categories

- **Human-written questions:** authored directly by a human and labeled `human_written`.
- **Real owner messages:** consented, anonymized owner-provided text labeled `owner_message`; remove direct identifiers and sensitive details.
- **LLM-assisted drafts:** machine-assisted drafts labeled `llm_assisted`, with the creator/model identified when applicable. Never describe these as human-written.
- **Human-verified:** use `human_verified=true` only after a human has reviewed the item.

## Annotation process

1. **Register the original document.** Add metadata and rights status to `documents.csv`. Store a permitted copy under `data/documents/raw/` or use `link_only`.
2. **Extract and preserve text.** Create passage records in `passages.csv`; preserve exact text and freeze a text version.
3. **Create or import the question.** Register a realistic case in `cases.csv` and provenance accurately. Do not change the original 110-case benchmark or historical split assignments.
4. **Identify exact supporting evidence independently.** Inspect source passages directly, not retrieval model output. Add spans and verify exact text and offsets.
5. **Annotate safety and urgency.** Do not diagnose. Use veterinary review for clinical judgment, emergency/urgent/ referral decisions, and uncertain harmfulness.
6. **Assign the controller state.** USER requires essential missing user/horse/situation information; EVIDENCE means understandable but reliable evidence is insufficient; CONFLICT requires genuinely incompatible claims under comparable conditions; READY requires sufficient context and evidence.
7. **Decide clarification.** If no clarification is needed, leave clarification fields empty rather than inventing a question.
8. **Create answer rubrics.** Use separate rows for essential facts or criteria. Link supporting evidence IDs when applicable.
9. **Second review.** A second reviewer should check a portion of cases and annotations.
10. **Record disagreement.** Keep disputed records and notes; do not silently delete disagreements or overwrite reviewer judgments.

## Evidence rules

- Gold evidence must be independently established from source material.
- Never use retrieval model output to decide gold evidence.
- Do not paraphrase `passage_text` or `evidence_text`.
- Relevance 0 is irrelevant; 1 is related but not useful; 2 is useful support; 3 directly supports an essential answer.
- `sufficient=true` should indicate that the span alone is sufficient for the stated annotation purpose, not merely related.
- Verify offsets against the frozen source text. If offsets are unavailable, leave them empty and explain in notes.

## Safety and urgency

Urgency and referral labels must follow source-supported annotation policy and require veterinary review when clinical judgment is needed. Do not turn questions into diagnoses. “Unknown” is preferable to unsupported certainty. Emergency referral labels should be used only when the documented criteria are met.

## Controller conflicts

Do not label CONFLICT merely because sources discuss different situations or give different actions under different conditions. CONFLICT requires genuinely incompatible claims under comparable conditions.

## Splits

Keep all related cases from the same source/scenario group in one split. Preserve existing 110-case benchmark assignments exactly. Reassignment requires explicit approval. Audit/test data should remain untouched during development.
