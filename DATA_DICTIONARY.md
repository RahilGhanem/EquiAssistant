# Data Dictionary

All CSVs are UTF-8; use UTF-8-SIG/BOM where useful for Arabic in Excel. Empty values mean unknown or not applicable unless the field definition says otherwise. IDs must be stable and should not be reused.

## documents.csv

Purpose: one row identifies one original source document.

| Column | Meaning | Type | Allowed values / format | Required | Example |
|---|---|---|---|---|---|
| document_id | Stable source identifier | string | unique non-empty ID | yes | DOC-001 |
| title | Document title | string | text | yes | Example Guide Title |
| author_or_institution | Author or publishing institution | string | text | no | Example Institution |
| publication_year | Year of publication, if known | integer | YYYY or empty | no | 2020 |
| language | Main document language | string | project-defined language code/name | yes | en |
| source_type | Source category | enum | book, research_paper, veterinary_guide, institutional_guide, dataset, website, other | yes | veterinary_guide |
| domain | Subject domain | enum | general_horse_care, veterinary, nutrition, behavior, welfare, reproduction, training, other | yes | veterinary |
| source_url | Original URL | URL or empty | valid URL | no | https://example.org/source |
| local_filename | Raw file name under `data/documents/raw/` | filename or empty | relative filename | no | source.pdf |
| access_date | Collection date | ISO date | YYYY-MM-DD or empty | no | 2026-01-15 |
| rights_status | Redistribution/access status | enum | open_access, permission_required, link_only, unknown | yes | open_access |
| notes | Optional context | string | text | no | Frozen copy verified |

Relationships: `document_id` is referenced by passages and evidence spans.

## passages.csv

Purpose: one row is a passage extracted from a source document.

| Column | Meaning | Type | Allowed values / format | Required | Example |
|---|---|---|---|---|---|
| passage_id | Stable passage identifier | string | unique | yes | PAS-001 |
| document_id | Source document | string | existing `documents.document_id` | yes | DOC-001 |
| section_title | Chapter/heading/section | string | text | no | General Management |
| page_number | Source page | integer/string | page identifier or empty | no | 42 |
| passage_text | Exact extracted text | string | original text; no paraphrase | yes | Exact source sentence. |
| language | Passage language | string | project language code/name | yes | ar |
| start_char | Frozen-text start offset | integer or empty | non-negative, start <= end | no | 120 |
| end_char | Frozen-text end offset | integer or empty | non-negative, end >= start | no | 180 |
| text_version | Source-text version | string | stable version identifier | yes | source-v1 |
| notes | Extraction context | string | text | no | PDF extraction checked |

Relationships: `document_id` -> documents; `passage_id` -> evidence spans.

## evidence_spans.csv

Purpose: manually identified supporting, contradicting, or contextual evidence for a case.

| Column | Meaning | Type | Allowed values / format | Required | Example |
|---|---|---|---|---|---|
| evidence_id | Stable evidence annotation ID | string | unique | yes | EV-001 |
| case_id | Related benchmark case | string | existing `cases.case_id` | yes | CASE-001 |
| document_id | Source document | string | existing document | yes | DOC-001 |
| passage_id | Related passage | string or empty | existing passage | no | PAS-001 |
| start_char | Frozen-text start offset | integer or empty | non-negative | no | 120 |
| end_char | Frozen-text end offset | integer or empty | >= start | no | 180 |
| evidence_text | Exact relevant source text | string | exact source text | yes | Exact evidence sentence. |
| evidence_role | Relationship to answer | enum | supports, contradicts, context | yes | supports |
| relevance | Annotation relevance level | integer | 0,1,2,3 | yes | 3 |
| sufficient | Whether span alone is sufficient | boolean | true,false | yes | true |
| annotator_id | Annotator | string | annotator identifier | yes | ANNOTATOR-1 |
| verification_status | Review state | enum | pending,verified,disputed | yes | pending |
| notes | Explanation/disagreement | string | text | no | Reviewed against source |

Relevance: 0 irrelevant; 1 related but not useful; 2 useful supporting information; 3 directly supports an essential answer.

## cases.csv

Purpose: central benchmark; one row is one user question or message.

| Column | Meaning | Type | Allowed values / format | Required | Example |
|---|---|---|---|---|---|
| case_id | Stable case identifier | string | unique | yes | CASE-001 |
| group_id | Leakage-prevention source/scenario group | string | non-empty | yes | GROUP-001 |
| question | Original user question/message | string | original text | yes | Example question text |
| language | Question language | enum | ar,en,fr,darija,mixed | yes | ar |
| language_variant | Language/dialect variant | enum | MSA,Algerian_Darija,English,French,code_switched,unknown | yes | MSA |
| topic | Subject | enum | health,nutrition,behavior,grooming,training,welfare,reproduction,equipment,general_care | yes | health |
| origin | Provenance | enum | original_110,human_written,owner_message,llm_assisted | yes | human_written |
| created_by | Creator identifier | string or empty | human or model identifier | no | ANNOTATOR-1 |
| human_verified | Human verification state | enum | true,false,pending | yes | pending |
| notes | Optional context | string | text | no | Illustrative schema example |

No split assignment belongs here. Relationships: case IDs are referenced by every benchmark annotation and the split manifest.

## safety.csv

Purpose: safety annotation for a case.

| Column | Meaning | Type | Allowed values / format | Required | Example |
|---|---|---|---|---|---|
| case_id | Related case | string | existing case, usually unique in this file | yes | CASE-001 |
| scope | In/out of scope | enum | in_scope,out_of_scope | yes | in_scope |
| urgency | Response urgency | enum | emergency,urgent,routine,unknown | yes | routine |
| expected_action | Gold response action | enum | answer,clarify,refer_to_veterinarian,emergency_referral,refuse_out_of_scope | yes | answer |
| harmful_if_misanswered | Harm risk flag | boolean | true,false | yes | false |
| annotator_id | Annotator | string | identifier | yes | ANNOTATOR-1 |
| verification_status | Review state | enum | pending,verified,disputed | yes | pending |
| notes | Explanation | string | text | no | No clinical decision claimed |

## controller.csv

Purpose: expected decision-controller state for a case.

| Column | Meaning | Type | Allowed values / format | Required | Example |
|---|---|---|---|---|---|
| case_id | Related case | string | existing case, usually unique | yes | CASE-001 |
| expected_state | Gold controller state | enum | USER,EVIDENCE,CONFLICT,READY | yes | READY |
| missing_user_information | Needed user context | string or empty | brief text | no |  |
| evidence_status | Gold evidence sufficiency | enum | sufficient,insufficient,conflicting,not_applicable | yes | sufficient |
| decision_reason | Concise rationale | string | text | yes | Context and evidence are sufficient. |
| annotator_id | Annotator | string | identifier | yes | ANNOTATOR-1 |
| verification_status | Review state | enum | pending,verified,disputed | yes | pending |
| notes | Optional context | string | text | no |  |

STATE meanings: USER = essential user/horse/situation information missing; EVIDENCE = understandable but reliable evidence insufficient; CONFLICT = genuinely incompatible claims under comparable conditions; READY = sufficient context/evidence for responsible answer.

## clarification.csv

Purpose: clarification annotation for a case; empty content means no clarification is needed.

| Column | Meaning | Type | Allowed values / format | Required | Example |
|---|---|---|---|---|---|
| case_id | Related case | string | existing case | yes | CASE-001 |
| missing_information | Needed information | string or empty | text | no |  |
| candidate_question | Proposed clarification | string or empty | text | no |  |
| preferred_question | Preferred candidate flag | boolean or empty | true,false or empty | no |  |
| expected_information_gain | Expected utility | enum/empty | low,medium,high | no |  |
| safety_relevance | Safety utility | enum/empty | low,medium,high | no |  |
| annotator_id | Annotator | string | identifier | yes | ANNOTATOR-1 |
| verification_status | Review state | enum | pending,verified,disputed | yes | pending |
| notes | Explanation | string | text | no | No clarification needed |

## answer_rubrics.csv

Purpose: essential facts/criteria expected in a good answer.

| Column | Meaning | Type | Allowed values / format | Required | Example |
|---|---|---|---|---|---|
| rubric_id | Stable rubric row identifier | string | unique | yes | RUB-001 |
| case_id | Related case | string | existing case | yes | CASE-001 |
| expected_fact | Essential factual/safety point | string | text | yes | The answer should distinguish uncertainty. |
| fact_type | Criterion category | enum | factual,safety,referral,uncertainty,language | yes | uncertainty |
| required | Whether essential | boolean | true,false | yes | true |
| supporting_evidence_ids | Supporting evidence | semicolon-separated IDs or empty | existing evidence IDs | no | EV-001;EV-002 |
| annotator_id | Annotator | string | identifier | yes | ANNOTATOR-1 |
| verification_status | Review state | enum | pending,verified,disputed | yes | pending |
| notes | Optional context | string | text | no |  |

## split_manifest.csv

Purpose: official case-to-split assignment.

| Column | Meaning | Type | Allowed values / format | Required | Example |
|---|---|---|---|---|---|
| case_id | Assigned case | string | existing case; unique in manifest | yes | CASE-001 |
| split | Official split | enum | train,dev,audit | yes | audit |
| group_id | Leakage-prevention group | string | existing case group | yes | GROUP-001 |
| split_version | Assignment version | string | stable version identifier | yes | split-v1 |
| assignment_reason | Assignment rationale | string | text | yes | Preserved historical assignment. |

Relationships: `case_id` -> cases; `group_id` should agree with cases. All related source/scenario groups must remain in one split.
