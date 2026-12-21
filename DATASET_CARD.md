# Dataset Card

## Intended research use

This repository contains the dataset for multilingual, evidence-grounded horse-care assistance, covering source documents, extracted passages, benchmark cases, evidence spans, safety, controller, clarification, answer-rubric annotations, and official splits. It is strictly a data repository (no model, script, or experiment code) and is not a diagnostic or treatment system.

## Dataset composition

The repository separates source documents, extracted passages, benchmark cases, gold evidence and annotation tables, and official splits. At present, the CSV files are headers-only templates. No source documents, cases, passages, evidence, annotations, or split assignments should be inferred from this structure.

## Languages

The schema supports Arabic, English, French, Darija, and mixed-language cases and passages. `language_variant` supports MSA, Algerian_Darija, English, French, code_switched, and unknown. The repository does not claim balanced coverage.

## Source types

The document register supports books, research papers, veterinary guides, institutional guides, datasets, websites, and other sources, across horse-care, veterinary, nutrition, behavior, welfare, reproduction, training, and other domains.

## Annotation process

Evidence must be identified from source material independently of model retrieval. Safety and urgency require veterinary review when clinical judgment is needed. Controller labels must be assigned from sufficient context and evidence rather than retrieval-model performance. A second reviewer should check a portion of annotations and disagreements should be retained.

## Known limitations

No completeness, balance, representativeness, clinical validity, or experimental validity can be claimed until real records and evidence exist and have been reviewed. Single-source or incomplete material may lead to uncertain annotations. Coverage is constrained by language, source access, and rights.

## Potential biases

Possible biases include document availability and accessibility, language and dialect coverage, annotator interpretation, source quality, and uneven horse-care topics. Split construction must prevent leakage across source/scenario groups.

## Privacy and consent

Real owner messages require appropriate consent, anonymization, and secure handling. Remove direct identifiers and sensitive owner or horse details unless explicit consent and a justified research need exist. Record provenance without exposing unnecessary personal data.

## Copyright and redistribution

Only redistribute source text where rights permit. Preserve rights metadata and use `open_access`, `permission_required`, `link_only`, or `unknown` consistently. Passage text should not be used to bypass source restrictions.

## Version and maintenance

Use stable IDs and a new split version when official assignments change. Changes to source texts or passage versions require explicit provenance. No benchmark or historical assignment should be changed without explicit approval. A maintainer should document schema versions, annotation rounds, and unresolved disputes.
