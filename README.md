# Vietnamese Medical Entity Extraction

**Qwen2.5-7B-Instruct · 4-bit NF4 · Vietnamese NLP · Google Colab**

A three-stage LLM inference prototype that converts Vietnamese medical text into entity candidates, contextual assertions, and character-aligned JSON records.

[Explore the notebook](notebooks/medical_entity_extraction.ipynb) · [Open in Colab](https://colab.research.google.com/github/HoangLich125/vietnamese-medical-entity-extraction/blob/main/notebooks/medical_entity_extraction.ipynb) · [Historical run](docs/historical-run.md) · [Implementation notes](docs/limitations.md)

## At a glance

| Component | Implementation |
| --- | --- |
| Model | Qwen/Qwen2.5-7B-Instruct; pretrained inference, no fine-tuning |
| Quantization | bitsandbytes 4-bit NF4, double quantization, float16 compute |
| Extraction | Few-shot prompting for five medical entity categories |
| Context | Negation, patient history, and family context |
| Output processing | JSON repair, label normalization, allowed-label filtering |
| Alignment | First exact or case-insensitive occurrence; Python character offsets |
| Execution | Sequential document processing with file-based checkpoints |

## Task

Medical entity extraction requires both the mention and its context: “không sốt” should not be interpreted in the same way as an affirmative mention of fever. This prototype separates candidate extraction from contextual assertion detection, then aligns extracted strings to the source text.

| Entity label | Meaning |
| --- | --- |
| `TRIỆU_CHỨNG` | Symptom |
| `CHẨN_ĐOÁN` | Diagnosis |
| `THUỐC` | Medication |
| `TÊN_XÉT_NGHIỆM` | Test or procedure name |
| `KẾT_QUẢ_XÉT_NGHIỆM` | Test result |

Assertions: `isNegated`, `isHistorical`, and `isFamily`. An empty assertion list indicates that none was assigned, which can also occur after a parsing failure.

## Approach

```mermaid
flowchart TD
    A["Vietnamese medical text"] --> B["1. Extract entity candidates"]
    B --> C["2. Detect contextual assertions"]
    C --> D["3. Align spans and assemble JSON"]
    D --> E["Per-document JSON files"]
```

The first two stages use Qwen inference. Stage three uses string matching and deterministic assembly. JSON repair and filtering handle generated text; the Pydantic definitions describe the intended schema but do not enforce constrained decoding or runtime validation.

## Example output contract

**Synthetic input:** `Bệnh nhân không sốt. Tiền sử hen suyễn.`

```json
[
  {
    "text": "sốt",
    "type": "TRIỆU_CHỨNG",
    "position": [16, 19],
    "assertions": ["isNegated"],
    "candidates": []
  }
]
```

This is a manually authored illustration, not a model prediction. See [the complete synthetic example](examples/). Positions use zero-based character indices with an exclusive end. `candidates` is an empty compatibility field, not an entity-linking feature.

## Read without running

Open the [notebook](notebooks/medical_entity_extraction.ipynb) to inspect the code and [archived logs](docs/historical-run.md) to inspect historical execution evidence. Neither requires loading the model.

The portfolio edition retains the original inference behavior and has **not been rerun**. The code was reconstructed from the visible source Colab cells; see [packaging changes and validation](docs/changes.md).

## Run in Colab

1. Open the notebook using the Colab link above and save a working copy.
2. Select a GPU runtime. The original notebook was configured for an NVIDIA T4 with float16 computation.
3. Prepare authorized UTF-8 `.txt` inputs with numeric filenames such as `1.txt` and `2.txt`.
4. Place them in `/content/drive/MyDrive/ViettelRace/test/input`, or edit `BASE_DIR` in both batch cells.
5. Execute the installation, model, schema, prompt, and inference-definition cells in order.
6. Execute batch 1 and then batch 2 in the same runtime. The first processes up to 50 files; the second processes all remaining files.
7. Run the summary/export cell to package the generated JSON files.

The model downloads at runtime. `requirements.txt` mirrors the original unpinned installation; PyTorch and `google.colab` are supplied by Colab. Historical package versions were not recorded, so the file is not a verified environment lock. A fresh full execution has not been validated during this packaging pass.

Outputs are written to `qwen_7b_high_recall_candidates` under `BASE_DIR`. Non-empty existing JSON files are skipped. This behavior does not verify model or prompt versions; use a separate output directory when changing them.

## Evidence and scope

The saved batch-2 log records processing documents 51–100 in **5,937.2 seconds**. This is a historical wall-time observation, not a controlled performance benchmark. The underlying patient texts and prediction files are not distributed here.

The original final summary reports 877 candidates; it has not been reconciled with the batch logs against source prediction files. Candidate counts are not accuracy metrics. No precision, recall, F1, measured VRAM, or baseline improvement is claimed. “High recall” in original variable names and prompts refers to the design objective.

## Known limitations

- Repeated identical mentions are not aligned independently; string matching selects the first occurrence.
- Assertions are keyed by entity text, which can merge different contexts.
- Parse failures can become empty output; unmatched mentions are dropped.
- Generation budgets can truncate output, and broad extraction can increase false positives.
- Pydantic validation, constrained decoding, entity linking, and deployment are not implemented.

See [implementation notes](docs/limitations.md) for details and future work. This is an experimental information-extraction project, not a clinical decision system.

## Repository guide

| Path | Purpose |
| --- | --- |
| `notebooks/medical_entity_extraction.ipynb` | Main Colab implementation |
| `examples/` | Authored input/output format illustration |
| `docs/historical-run.md` | Transcribed historical execution logs |
| `docs/limitations.md` | Design tradeoffs and known limitations |
| `docs/changes.md` | Publication edits and validation scope |
| `docs/source-manifest.json` | Hashes identifying retained source cells |
| `docs/cv-notes.md` | Suggested project description |
| `requirements.txt` | Original dependency list, unpinned |

## Model and source attribution

- Base model: [Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct), developed by the Qwen team. Model weights are not included; consult its model card and license separately.
- Source implementation: the supplied Colab notebook titled `Qwen2.5_7B_High_Recall_Extraction-batch2.ipynb`, whose header identifies a Viettel AI Race experiment. This repository does not claim an official affiliation, competition rank, or award.
- Competition data and patient records are excluded. Only a synthetic example is provided.
- No additional redistribution license is granted by this packaging release; third-party components retain their own terms.
