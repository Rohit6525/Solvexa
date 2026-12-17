# Solvexa – OCR Engine Evaluation and Benchmark Plan

## 1. Objective

Evaluate OCR engines for English question extraction from Windows screenshots and Android camera frames.

## 2. Language Scope

Initial release: English only.

## 3. Candidate Engines

- PaddleOCR – Backend and Windows candidate.
- Google ML Kit – Android on-device candidate.
- Tesseract OCR – Open-source baseline.

## 4. Benchmark Dataset

Prepare 150 labelled images.

| Category | Dataset Size |
|---|---:|
| Windows screenshots | 50 |
| Android camera images | 50 |
| Difficult visual inputs | 50 |
| Total | 150 |

Each image must have manually verified ground-truth text.

## 5. Benchmark Conditions

All candidate engines must process the same applicable images.

Record:
- Engine and model version.
- Input image resolution.
- Preprocessing configuration.
- Hardware and operating environment.
- Processing time.
- Extracted text.
- Bounding boxes, where available.
- Memory consumption.

## 6. Evaluation Metrics

### Character Error Rate

CER = (S + D + I) / N

### Word Error Rate

WER = (S + D + I) / N

Where:
- S = Substitutions.
- D = Deletions.
- I = Insertions.
- N = Number of characters or words in ground truth.

### Additional Metrics

- Question extraction accuracy.
- Answer-option extraction accuracy.
- Numerical and mathematical symbol accuracy.
- Median processing latency.
- 95th-percentile processing latency.
- CPU and memory consumption.

## 7. Benchmark Result Template

| Engine | Dataset | CER | WER | Extraction Accuracy | Median Latency | p95 Latency |
|---|---|---|---|---|---|---|
| PaddleOCR | Windows | Pending | Pending | Pending | Pending | Pending |
| PaddleOCR | Android | Pending | Pending | Pending | Pending | Pending |
| ML Kit | Android | Pending | Pending | Pending | Pending | Pending |
| Tesseract | Windows | Pending | Pending | Pending | Pending | Pending |
| Tesseract | Android | Pending | Pending | Pending | Pending | Pending |

Not all engines need to be tested on every platform. Platform-incompatible combinations should be marked N/A.

## 8. Selection Criteria

The selected engine should:
1. Extract question statements accurately.
2. Preserve answer options and their ordering.
3. Recognize numbers and mathematical symbols reliably.
4. Operate within acceptable latency.
5. Avoid excessive CPU and memory consumption.
6. Support the intended platform and deployment model.

## 9. Proposed Architecture

Use an OCR adapter interface so that different engines can be integrated without changing the downstream question-processing pipeline.

Normalize results into a common schema containing:
- Extracted text.
- Text blocks and bounding boxes.
- Recognition confidence, where available.
- Processing metadata.
- Error information.

## 10. Final Selection

No OCR engine is finalized until benchmark results have been collected and reviewed.

## 11. Document Status

Benchmark methodology defined. Dataset preparation and prototype implementation pending.
