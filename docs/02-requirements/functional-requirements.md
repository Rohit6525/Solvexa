# Solvexa – Functional Requirements Specification

**Document Version:** 1.0  
**Status:** Initial Draft

## 1. Purpose

This document defines the detailed functional requirements of Solvexa, including expected system behaviour, inputs, outputs, priorities and acceptance criteria.

## 2. Requirement Priority

- **P0 – Critical:** Essential for the initial working release.
- **P1 – High:** Important for a complete initial release.
- **P2 – Medium:** Useful enhancement.
- **P3 – Future:** Planned for later versions.

## 3. Android Application Requirements

### FR-AND-001: Camera Permission
Priority: P0

The application shall request camera permission before accessing the device camera.

Acceptance Criteria:
- Camera access shall not begin without permission.
- Permission denial shall be handled gracefully.
- The user shall be able to retry after granting permission.

### FR-AND-002: Live Camera Preview
Priority: P0

The application shall display a live camera preview while monitoring is active.

Acceptance Criteria:
- The camera preview shall display correctly.
- The user shall be able to start and stop monitoring.
- Camera access shall stop when monitoring is stopped.

### FR-AND-003: Frame Analysis
Priority: P0

The application shall analyze selected camera frames for potential question content.

Acceptance Criteria:
- Frames shall be processed according to a configurable sampling strategy.
- Unnecessary repeated frame processing shall be minimized.
- Frame processing shall not block the user interface.

### FR-AND-004: Camera Monitoring Controls
Priority: P0

The application shall provide monitoring, pause and stop controls.

Acceptance Criteria:
- Pausing shall suspend frame analysis.
- Resuming shall restart analysis.
- Stopping shall terminate the monitoring session.

## 4. Windows Application Requirements

### FR-WIN-001: Screen Selection
Priority: P0

The application shall allow the user to select an available display or application window for monitoring.

Acceptance Criteria:
- Available capture sources shall be presented to the user.
- The selected source shall be clearly indicated.
- Invalid or unavailable sources shall generate an appropriate error.

### FR-WIN-002: Screen Capture
Priority: P0

The application shall capture screen content after obtaining the required user authorization.

Acceptance Criteria:
- The selected source shall be captured correctly.
- Capture failures shall be reported.
- The user shall be able to stop capture.

### FR-WIN-003: Screen Change Detection
Priority: P0

The application shall identify meaningful visual changes before submitting content for OCR processing.

Acceptance Criteria:
- Unchanged content shall not be unnecessarily reprocessed.
- New or changed question content shall trigger analysis.
- Duplicate detection shall reduce repeated submissions.

### FR-WIN-004: Floating Answer Panel
Priority: P1

The Windows application shall provide an optional floating panel for displaying extracted questions and generated answers.

Acceptance Criteria:
- The panel shall display the latest processed result.
- The panel shall remain visible according to its configured window behaviour.
- The user shall be able to hide or close it.

## 5. OCR and Question Extraction Requirements

### FR-OCR-001: Text Extraction
Priority: P0

The system shall extract readable text from supported visual inputs.

Acceptance Criteria:
- Extracted text shall be returned in a structured format.
- OCR errors shall be identified where possible.
- Empty or unreadable results shall not be submitted as complete questions.

### FR-OCR-002: Question Identification
Priority: P0

The system shall distinguish potential questions from unrelated screen content.

Acceptance Criteria:
- Question statements shall be identified.
- Answer options shall be extracted when present.
- Uncertain extraction shall be flagged.

### FR-OCR-003: Duplicate Detection
Priority: P0

The system shall identify previously processed questions.

Acceptance Criteria:
- Repeated content shall be compared against recent processing history.
- Duplicate submissions shall be suppressed where appropriate.
- Changed question content shall be eligible for reprocessing.

### FR-OCR-004: Incomplete Question Detection
Priority: P0

The system shall identify incomplete or cropped questions.

Acceptance Criteria:
- Missing question text shall be flagged.
- Missing answer options shall be identified when detectable.
- Ambiguous content shall be marked for clarification rather than silently treated as complete.

## 6. AI Question Processing Requirements

### FR-AI-001: Question Classification
Priority: P0

The AI processing engine shall classify extracted questions into supported categories.

Initial categories:
- Multiple Choice Questions.
- True/False Questions.
- Numerical Problems.

Acceptance Criteria:
- A category shall be assigned where classification is sufficiently reliable.
- Unsupported questions shall be identified.
- Classification uncertainty shall be communicated.

### FR-AI-002: Question Solving
Priority: P0

The system shall process supported questions using appropriate AI or deterministic solving methods.

Acceptance Criteria:
- Question text shall be passed to the selected solver.
- Available answer options shall be included.
- The output shall follow a predefined response schema.

### FR-AI-003: Answer Explanation
Priority: P1

The system shall provide a relevant explanation alongside generated answers.

Acceptance Criteria:
- Explanations shall relate to the original question.
- Numerical solutions shall include relevant calculation steps where applicable.

### FR-AI-004: Answer Verification
Priority: P0

The system shall verify generated answers using suitable independent methods where available.

Acceptance Criteria:
- Numerical answers shall be checked using deterministic calculations where applicable.
- MCQ answers shall be checked for consistency with the question and options.
- Verification status shall be represented explicitly.
- Unverified answers shall not be presented as independently verified.

### FR-AI-005: Uncertainty Handling
Priority: P0

The system shall communicate uncertainty when questions are ambiguous, incomplete or unsupported.

Acceptance Criteria:
- The system shall distinguish uncertain results from verified results.
- Missing information shall be identified.
- The system shall avoid inventing missing question content.

## 7. Backend Requirements

### FR-BE-001: API Request Handling
Priority: P0

The backend shall accept and validate requests from Android and Windows clients.

### FR-BE-002: Processing Orchestration
Priority: P0

The backend shall coordinate OCR results, question classification, AI solving and answer verification.

### FR-BE-003: Error Handling
Priority: P0

The backend shall return structured errors for invalid requests, processing failures and external service failures.

### FR-BE-004: Session Management
Priority: P1

The backend shall support session-based organization of processed questions.

## 8. User Interface Requirements

### FR-UI-001: Result Presentation
Priority: P0

The interface shall display:
- Extracted question.
- Answer options, when available.
- Generated answer.
- Explanation.
- Verification status.
- Uncertainty information.
- Processing status.

### FR-UI-002: Session History
Priority: P1

The application shall allow users to review previously processed questions.

### FR-UI-003: Monitoring Status
Priority: P0

The interface shall clearly indicate whether monitoring is active, paused or stopped.

## 9. Data Management Requirements

### FR-DATA-001: Question Storage
Priority: P1

The system shall store question history according to the configured data-retention policy.

### FR-DATA-002: Session Deletion
Priority: P1

The user shall be able to delete stored sessions and associated question history.

### FR-DATA-003: Data Minimization
Priority: P0

The system shall avoid retaining raw camera frames and screen captures unless explicitly required and authorized.

## 10. Requirement Dependencies

| Requirement Group | Dependencies |
|---|---|
| Android | Camera permission and camera integration |
| Windows | Screen capture and desktop integration |
| OCR | Image/frame input |
| AI Engine | Extracted and structured question |
| Verification | Generated answer and verification method |
| Backend | API contracts and processing modules |
| UI | Backend response schema |

## 11. Completion Criteria

A functional requirement shall be considered complete only when:
1. Its implementation is available.
2. Its acceptance criteria have been tested.
3. Relevant test results have been recorded.
4. Associated defects have been resolved or formally accepted.
5. Documentation has been updated.

## 12. Document Status

Initial functional requirements baseline. Detailed interface contracts, measurable performance thresholds and test cases will be developed in subsequent engineering stages.
