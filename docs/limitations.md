# Implementation notes and limitations

This repository packages an existing Colab prototype. The portfolio preparation does not rerun the LLM or change prompts, generation settings, quantization, extraction, assertion assignment, or span matching.

## Output handling

The notebook declares Pydantic models and enums as schema definitions. The actual inference path uses ordinary Transformers `model.generate`, JSON repair, label normalization, and allow-list filtering. It does not invoke Pydantic validation or constrained JSON decoding. The installed `outlines` package is not used by the inference path.

## Known limitations

- Span matching returns the first exact or case-insensitive occurrence. Repeated mentions are not resolved independently.
- Assertions are keyed by entity text, so identical strings in different contexts can share an assertion incorrectly.
- Unmatched strings are discarded. Candidate recall may therefore decrease during assembly.
- Broad exception handlers can turn parsing failures into empty output. Empty output is not proof that no entity exists.
- Non-empty JSON checkpoints are skipped without checking the model or prompt version. Empty successful results may be processed again.
- Fixed generation budgets can truncate responses. They do not guarantee full coverage.
- The prompt encourages broad candidate extraction, which may reduce precision.
- Model, tokenizer revisions and historical dependency versions were not recorded. Exact reproducibility is not established.
- No labeled evaluation, baseline comparison, assertion benchmark, or measured VRAM benchmark is supplied.

## Historical evidence

Saved batch-2 output in the source notebook records processing documents 51–100 in 5,937.2 seconds. This is one historical wall-time observation, not a controlled benchmark. The original final summary records 877 candidates; its relationship to all batch logs has not been verified against the underlying prediction files. It must not be interpreted as extraction quality or a verified full-dataset count.

No F1, precision, recall, leaderboard rank, training, or fine-tuning result is claimed.

## Future work

Mention-level identifiers and span handling, explicit validation and failure states, dependency locking, and evaluation on a separately labeled set are future work. These are not implemented features of this release.
