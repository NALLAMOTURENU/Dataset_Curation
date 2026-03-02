# PRD: LongMemEval_s Chinese Localization

---

## 1. Objective

Translate the **"Short-term" (S) version** of the LongMemEval benchmark into high-quality Chinese to create a localized evaluation set for subsequent memory testing.

---

## 2. Key Requirements

| Requirement | Detail |
|---|---|
| **Source Data** | `LongMemEval_s` JSON/JSONL files from the `data/` directory |
| **Translation Engine** | MiLMMT-46 via vLLM (college GPU — L40S or A100) or Hugging Face Transformers |
| **Preservation** | Must keep "Key-Value" pairs and "Question-Answer" logic intact. IDs, timestamps, and all metadata must NOT be translated |
| **Format Integrity** | Output file structure must be identical to the original English version so existing evaluation code doesn't break |

---

## 3. Scope

### In Scope
- All **conversational content** fields (e.g., messages, questions, answers) inside `LongMemEval_s`
- Batch translation using MiLMMT-46 for GPU efficiency

### Out of Scope
- Metadata fields: IDs, timestamps, numeric values, file paths
- Any datasets other than the `_s` (Short-term) split
- Model fine-tuning or evaluation — this PRD covers **data preparation only**

---

## 4. Success Criteria

- [ ] All conversational text fields translated to fluent Chinese
- [ ] Zero schema-breaking changes — output JSON/JSONL is valid and structurally identical to input
- [ ] No metadata (IDs, timestamps) accidentally translated
- [ ] Blank or garbled outputs are detected and retried automatically
- [ ] Final file(s) saved alongside originals with a clear naming convention (e.g., `test_zh.json`)

---

## 5. Execution Plan

### Stage A — Environment & Model Setup

**Step 1: Verify GPU access and environment**
```bash
nvidia-smi
python -c "import torch; print(torch.cuda.is_available())"
```

**Step 2: Install dependencies**
```bash
pip install vllm transformers accelerate
```

**Step 3: Download MiLMMT-46 weights**
- Target directory: `/data/jiang/nallamru/models/`
- Use Hugging Face Hub or `snapshot_download`

**Step 4: Smoke-test the model**
- Send one short English sentence through MiLMMT-46
- Confirm Chinese output is returned before running full dataset

---

### Stage B — Data Inspection

**Step 5: Locate source files**
```
data/LongMemEval_s/
  └── test.json   (or .jsonl)
```

**Step 6: Inspect schema**
- Print top-level keys of a sample record
- Identify exactly which fields contain translatable text vs. metadata
- Document the field map (e.g., `messages[].content`, `question`, `answer`)

---

### Stage C — Translation Script

**Step 7: Build `translate.py`**

Core logic:
1. **Load JSON** — Read all English entries from source file
2. **Field filtering** — Extract only translatable text fields; leave metadata untouched
3. **Batch processing** — Group sentences (e.g., 16 at a time) for GPU throughput
4. **Prompt template** for MiLMMT-46:
   ```
   Translate the following dialogue into Chinese, preserving the tone and factual details: [English Text]
   ```
5. **Error handling** — If output is blank or garbled (length < threshold, non-Chinese chars), retry that entry up to 3 times
6. **Reconstruct** — Write translated text back into the original schema
7. **Save output** — Write to `test_zh.json` (or `test_zh.jsonl`)

**Step 8: Run translation**
```bash
python translate.py \
  --input data/LongMemEval_s/test.json \
  --output data/LongMemEval_s/test_zh.json \
  --model /data/jiang/nallamru/models/MiLMMT-46 \
  --batch_size 16
```

---

### Stage D — Validation

**Step 9: Schema validation**
- Load `test_zh.json` and confirm it parses without error
- Assert all original keys are present and metadata values are unchanged

**Step 10: Spot-check translation quality**
- Sample 20–30 random records
- Verify Chinese text is fluent and factually accurate
- Check that "Key-Value" and "Question-Answer" logic is preserved

**Step 11: Count completeness**
- Assert `len(output) == len(input)` — no records dropped

---

### Stage E — Delivery

**Step 12: Final file handoff**
- Output: `data/LongMemEval_s/test_zh.json`
- Provide a brief translation report (record count, retry rate, any skipped entries)

---

## 6. File & Directory Layout

```
DataTranslation/
├── PRD.md                          ← this file
├── translate.py                    ← main translation script
├── data/
│   └── LongMemEval_s/
│       ├── test.json               ← source (English)
│       └── test_zh.json            ← output (Chinese)
└── logs/
    └── translation_run.log         ← retry counts, errors
```

---

## 7. Risk & Mitigations

| Risk | Mitigation |
|---|---|
| Model produces garbled/empty output | Retry logic (up to 3x) with logging |
| Metadata accidentally translated | Whitelist-only approach — translate specific keys, not entire records |
| GPU OOM on large batches | Start with `batch_size=8`, increase if stable |
| Output JSON breaks downstream eval code | Schema validation step before finalizing |
| MiLMMT-46 not fluent on dialogue | Prompt engineering with tone/factual preservation instruction |

---

## 8. Timeline

| Day | Task |
|---|---|
| Day 1 | Stage A — Environment & model setup, smoke test |
| Day 2 | Stage B — Data inspection, field map documentation |
| Day 3–4 | Stage C — Write and run `translate.py` |
| Day 5 | Stage D — Validation, spot-check, fix any issues |
| Day 6 | Stage E — Delivery, translation report |
