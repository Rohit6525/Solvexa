# Solvexa – Non-Functional Requirements Specification

## 1. Purpose

This document defines the quality attributes and operational constraints that Solvexa must satisfy across Android and Windows.

## 2. Performance Requirements

- NFR-PER-001: The system shall minimize unnecessary frame analysis through adaptive detection.
- NFR-PER-002: The system shall avoid duplicate AI requests for unchanged questions.
- NFR-PER-003: The system shall measure end-to-end processing latency.
- NFR-PER-004: The system shall support asynchronous processing without blocking the user interface.
- NFR-PER-005: The system shall monitor CPU, memory, battery and network consumption where applicable.

## 3. Accuracy Requirements

- NFR-ACC-001: OCR performance shall be evaluated using a labelled test dataset.
- NFR-ACC-002: Question extraction shall preserve question statements and answer options.
- NFR-ACC-003: AI answer accuracy shall be evaluated separately for each supported question type.
- NFR-ACC-004: Verification status shall distinguish verified, partially verified and unverified answers.
- NFR-ACC-005: The system shall communicate uncertainty when input quality is insufficient.

## 4. Reliability Requirements

- NFR-REL-001: The system shall handle network failures gracefully.
- NFR-REL-002: External AI service failures shall not crash the client application.
- NFR-REL-003: Invalid OCR results shall be handled without unintended processing.
- NFR-REL-004: Monitoring shall stop safely when the user requests it.
- NFR-REL-005: The system shall recover from recoverable processing failures.

## 5. Security Requirements

- NFR-SEC-001: API keys and credentials shall not be hardcoded into source code.
- NFR-SEC-002: Client-server communication shall use HTTPS in deployed environments.
- NFR-SEC-003: API requests shall be validated before processing.
- NFR-SEC-004: Sensitive data shall be protected against unauthorized access.
- NFR-SEC-005: Windows desktop IPC communication shall use validated and restricted interfaces.
- NFR-SEC-006: Monitoring shall require explicit user authorization.

## 6. Privacy Requirements

- NFR-PRI-001: Camera and screen capture shall operate only with appropriate permissions.
- NFR-PRI-002: Monitoring status shall remain visible to the user.
- NFR-PRI-003: Raw visual data shall not be retained unnecessarily.
- NFR-PRI-004: Users shall be able to stop monitoring at any time.
- NFR-PRI-005: Stored session information shall be subject to a defined deletion policy.

## 7. Usability Requirements

- NFR-USA-001: The interface shall clearly communicate monitoring status.
- NFR-USA-002: Pause and stop controls shall be easily accessible.
- NFR-USA-003: Answers and explanations shall be presented in a readable format.
- NFR-USA-004: Errors shall include understandable messages.
- NFR-USA-005: The Android and Windows applications shall maintain consistent interaction patterns where practical.

## 8. Maintainability Requirements

- NFR-MAI-001: The application shall follow a modular architecture.
- NFR-MAI-002: Shared AI processing logic shall be separated from platform-specific functionality.
- NFR-MAI-003: APIs shall use documented request and response schemas.
- NFR-MAI-004: Automated tests shall cover critical processing components.
- NFR-MAI-005: Dependencies and configuration shall be documented.

## 9. Compatibility Requirements

- NFR-COM-001: The Android application shall support its declared minimum Android version.
- NFR-COM-002: The Windows application shall support its declared Windows version.
- NFR-COM-003: The backend shall expose platform-independent interfaces.
- NFR-COM-004: Platform-specific functionality shall be isolated from shared processing components.

## 10. Scalability Requirements

Although the initial release is intended for personal use, the architecture should permit:
- Additional AI model providers.
- Additional OCR engines.
- Additional question categories.
- Future document and image processing capabilities.

## 11. Evaluation Metrics

The following metrics shall be measured during testing:

- OCR Character Error Rate (CER).
- OCR Word Error Rate (WER).
- Question extraction accuracy.
- Question classification accuracy.
- Answer accuracy.
- Verification effectiveness.
- Median and 95th-percentile processing latency.
- CPU and memory consumption.
- Network and API usage.

Target thresholds will be established using prototype results and benchmark datasets.

## 12. Document Status

Initial non-functional requirements baseline. Quantitative performance, accuracy and compatibility thresholds remain subject to validation.
