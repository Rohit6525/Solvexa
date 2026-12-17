# Solvexa – Use Case Specification

## 1. Introduction

This document describes the interactions between the user and Solvexa across Android and Windows platforms.

## 2. Actors

| Actor | Description |
|---|---|
| User | Operates Solvexa and views answers |
| AI Service | Processes questions and generates answers |
| OCR Engine | Extracts text from visual input |
| Backend | Coordinates processing and data management |
| Database | Stores permitted session and question data |

## 3. Android Use Cases

### UC-AND-001: Start Camera Monitoring

**Primary Actor:** User

**Preconditions:**
- Solvexa is installed.
- Camera permission is available.

**Main Flow:**
1. User opens Solvexa.
2. User selects camera monitoring.
3. System checks camera permission.
4. System starts the camera preview.
5. User starts monitoring.
6. System begins adaptive frame analysis.

**Alternative Flow:**
- If permission is denied, the system explains that camera access is required.
- If camera initialization fails, the system displays an error.

**Postconditions:**
- Camera monitoring is active.
- Monitoring status is visible.

### UC-AND-002: Detect and Solve a Question

**Primary Actor:** User

**Preconditions:**
- Camera monitoring is active.

**Main Flow:**
1. System analyzes selected frames.
2. System detects meaningful visual changes.
3. OCR extracts text.
4. Question extraction identifies the question and available options.
5. The AI engine classifies the question.
6. The solver generates an answer.
7. Verification checks the answer where applicable.
8. Solvexa displays the question, answer and explanation.

**Alternative Flow:**
- If OCR fails, the system reports unreadable content.
- If the question is incomplete, the system indicates uncertainty.
- If AI processing fails, the system displays an error.
- If the question is repeated, unnecessary duplicate processing is suppressed.

**Postconditions:**
- A processing result is displayed or a meaningful failure status is provided.

### UC-AND-003: Pause and Resume Monitoring

**Primary Actor:** User

**Main Flow:**
1. User selects Pause.
2. System suspends frame analysis.
3. User selects Resume.
4. System restarts frame analysis.

**Postconditions:**
- Monitoring status reflects the current state.

## 4. Windows Use Cases

### UC-WIN-001: Select Screen or Window

**Primary Actor:** User

**Preconditions:**
- Solvexa is installed and running.
- Required screen-capture permissions are available.

**Main Flow:**
1. User opens Solvexa.
2. User selects screen monitoring.
3. System displays available capture sources.
4. User selects a display or application window.
5. System confirms the selection.

**Alternative Flow:**
- If no capture source is available, the system reports the problem.
- If capture permission is unavailable, the system requests the necessary authorization.

### UC-WIN-002: Monitor Screen and Solve Questions

**Primary Actor:** User

**Preconditions:**
- A screen or window has been selected.
- Monitoring is active.

**Main Flow:**
1. System captures selected screen content.
2. Adaptive detection identifies meaningful changes.
3. OCR extracts text.
4. Question extraction identifies potential questions.
5. The AI engine processes supported questions.
6. The answer is verified where applicable.
7. The result is displayed in the Windows interface.

**Alternative Flow:**
- Unchanged content is not unnecessarily reprocessed.
- Incomplete questions are flagged.
- Failed processing produces an appropriate error message.

### UC-WIN-003: Display Floating Answer Panel

**Primary Actor:** User

**Main Flow:**
1. User enables the floating panel.
2. System displays the panel.
3. System updates the panel when a new result is available.
4. User may hide or close the panel.

**Postconditions:**
- The user can view results without repeatedly opening the main application window.

## 5. Shared Use Cases

### UC-SH-001: View Question History

**Primary Actor:** User

1. User opens session history.
2. System retrieves permitted stored records.
3. System displays previously processed questions.
4. User selects a record to view its details.

### UC-SH-002: Delete Session History

**Primary Actor:** User

1. User opens session management.
2. User selects a session.
3. System requests confirmation.
4. User confirms deletion.
5. System deletes the selected session and associated records according to the retention policy.

## 6. General Exception Handling

The system shall handle:
- Network interruptions.
- OCR processing failures.
- AI provider errors.
- Invalid question extraction.
- Unsupported question formats.
- Permission denial.
- Camera or screen-capture failures.
- Database errors.

## 7. Use Case Completion Criteria

A use case shall be considered implemented when:
- Its main flow works.
- Relevant alternative flows are handled.
- Preconditions and postconditions are respected.
- Associated acceptance tests pass.

## 8. Document Status

Initial use case specification. Detailed sequence diagrams and interaction contracts will be developed during system design.
