# Solvexa – OCR Engine Evaluation

## 1. Objective

Evaluate OCR technologies for extracting question statements and answer options from Android camera frames and Windows screenshots.

## 2. Candidate Technologies

### 2.1 PaddleOCR
- Deep-learning-based OCR framework.
- Supports text detection and recognition.
- Suitable for backend image processing.
- Requires benchmarking for deployment size and inference speed.

### 2.2 Google ML Kit
- Provides on-device text recognition capabilities.
- Suitable for Android integration.
- Reduces dependence on sending every image to a remote OCR service.
- Platform and language support must be checked against the selected API.

### 2.3 Tesseract OCR
- Open-source OCR engine.
- Supports multiple trained language models.
- Can be deployed locally.
- Requires image preprocessing for challenging visual inputs.

## 3. Evaluation Criteria

| Criterion | Evaluation Method |
|---|---|
| Text accuracy | CER and WER |
| Question extraction | Correct question and option recovery |
| Processing speed | Average and p95 latency |
| Resource usage | CPU and memory |
| Image quality tolerance | Test different resolutions and lighting |
| Language support | Evaluate selected language datasets |
| Deployment | Integration complexity |
| Licensing | Review applicable licences |

## 4. Proposed Testing Dataset

Prepare a labelled dataset containing:
- Clear printed questions.
- Questions with multiple answer options.
- Low-resolution screenshots.
- Blurred camera images.
- Different font sizes.
- Multi-column question layouts.
- Images with distracting background content.

Each image should have manually verified ground-truth text.

## 5. Evaluation Metrics

### Character Error Rate

CER measures character-level transcription errors.

CER = (Substitutions + Deletions + Insertions) / Total Ground-Truth Characters

### Word Error Rate

WER measures word-level transcription errors.

WER = (Substitutions + Deletions + Insertions) / Total Ground-Truth Words

### Question Extraction Accuracy

Measure the proportion of test questions for which the question statement and relevant answer options are correctly extracted.

### Latency

Record:
- Average processing time.
- Median processing time.
- 95th-percentile processing time.

## 6. Preliminary Selection Strategy

- Evaluate ML Kit for Android on-device recognition.
- Evaluate PaddleOCR for backend processing.
- Include Tesseract as a comparison baseline.
- Evaluate whether one shared OCR engine is sufficient across both platforms.

## 7. Final Selection

The final OCR engine will be selected only after benchmarking on the same labelled dataset under comparable conditions.

## 8. Decision Status

Research and evaluation planned. No final OCR engine selected.
