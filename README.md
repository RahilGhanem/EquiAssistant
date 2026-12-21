# EquiAssistant Dataset Repository

This repository contains **only the dataset and data documentation** for the research project “Tracing Evidence Utilization in an Arabic-English Horse-Care Assistant.” It organizes source documents, extracted passages, benchmark cases, evidence and human annotations, and official dataset splits. It contains no model, application, script, or experiment code.

This is a research dataset repository, not a production veterinary diagnosis system. No clinical validation or representativeness is asserted.

## Repository layout

- `data/documents/`: source-document register (`documents.csv`) and permitted raw source files (`raw/`).
- `data/knowledge_base/`: extracted passages (`passages.csv`) and independently identified evidence spans (`evidence_spans.csv`).
- `data/benchmark/`: benchmark cases (`cases.csv`) and human annotation tables (`safety.csv`, `controller.csv`, `clarification.csv`, `answer_rubrics.csv`).
- `data/splits/`: official case assignments (`split_manifest.csv`).

## Data status

At present, the CSV files are headers-only templates ready to be populated. See `DATASET_CARD.md` for full status and limitations.

## Data flow

```text
Original documents -> passages -> benchmark cases -> evidence & benchmark annotations -> official splits
```

`documents.csv` identifies source documents. `passages.csv` records extracted text; `cases.csv` is the central benchmark. Evidence, safety, controller, clarification, and rubric annotations relate to cases and passages/documents. `split_manifest.csv` is the only official location for train/dev/audit assignments.

## Fill order

1. Register source documents and preserve rights metadata.
2. Extract passages from frozen source text.
3. Import or create benchmark cases without changing the original 110-case benchmark or historical assignments.
4. Identify gold evidence independently of retrieval model output.
5. Add safety, controller, clarification, and answer-rubric annotations.
6. Add or preserve official splits in `split_manifest.csv`.
7. Review CSV headers, UTF-8 encoding, ID references, and split consistency against `DATA_DICTIONARY.md`.

## Adding a document

Add the source file to `data/documents/raw/` when redistribution rights permit; otherwise use `link_only` or the applicable rights status and do not copy restricted content. Register one row in `documents.csv` and preserve a stable `document_id`. Add passages only after the source text and extraction version are frozen.

## Adding a case

Create a realistic case and assign a stable `case_id` and `group_id` in `cases.csv`. Do not place split assignments in this file. Real owner messages require appropriate consent and anonymization. LLM-assisted drafts must be identified as such and must not be described as human-written.

## Annotating evidence

Annotators should inspect source passages directly and choose exact supporting or contradicting spans. Gold evidence must not be selected from retrieval model output. Record offsets against the frozen source text when available and verify `document_id`, `passage_id`, and text exactly.

## Encoding

All CSV files are UTF-8; UTF-8-SIG/BOM may be used where helpful for inspecting Arabic text in Excel.

## Documentation

- `DATASET_CARD.md`: intended use, composition, languages, limitations, privacy, and licensing notes.
- `DATA_DICTIONARY.md`: exact schemas, allowed values, and relationships for every CSV table.
- `ANNOTATION_GUIDELINES.md`: provenance definitions and annotation procedures.
