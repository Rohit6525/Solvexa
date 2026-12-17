# Solvexa – Project Scope Document

## 1. Project Overview

Solvexa is an AI-powered question intelligence platform designed for Android and Windows. It detects questions from visual inputs, extracts their content, processes them using AI and provides structured answers with explanations.

## 2. Project Scope

The initial release will focus on reliable question detection, extraction, processing and answer presentation across both target platforms.

## 3. In-Scope Features – Initial Release

### 3.1 Android Application
- Live camera preview.
- Camera permission management.
- Continuous frame analysis while the application is active.
- OCR-based question extraction.
- Detection of new or changed questions.
- Display of answers and explanations.
- Pause and stop controls.

### 3.2 Windows Application
- Screen and window selection.
- Screen capture with user permission.
- Continuous or periodic screen analysis.
- OCR-based question extraction.
- Detection of new or changed questions.
- Floating answer panel.
- Pause and stop controls.

### 3.3 AI Question Processing
- Question classification.
- MCQ processing.
- True/False processing.
- Numerical problem-solving.
- LLM integration.
- Structured answer generation.
- Answer verification where applicable.
- Uncertainty and incomplete-question handling.

### 3.4 Shared Backend
- REST API development.
- AI processing orchestration.
- Request validation.
- Session management.
- Database integration.
- Error handling and logging.

### 3.5 Shared User Interface
- Question display.
- Answer display.
- Explanation display.
- Processing status.
- Error and uncertainty messages.
- Session history.

## 4. Out-of-Scope Features – Initial Release

- Public multi-user SaaS platform.
- Subscription and payment integration.
- Enterprise administration.
- Training foundation models from scratch.
- Offline processing of every question type.
- Advanced handwriting recognition.
- Complex diagram and chart interpretation.
- Support for every language.
- Browser extensions.

These features may be considered in future releases.

## 5. Target Users

Initial target user: The project developer for personal use.

## 6. Platform Boundaries

| Platform | Primary Input | Main Function |
|---|---|---|
| Android | Live camera | Visual question detection |
| Windows | Screen/window capture | Screen-based question detection |

Both platforms will use a shared backend and AI processing architecture.

## 7. Project Deliverables

1. Project documentation.
2. System architecture and design.
3. AI question-processing prototype.
4. OCR and extraction module.
5. Shared backend.
6. Windows desktop application.
7. Android application.
8. Integrated testing and evaluation.
9. Deployment packages and user documentation.

## 8. Scope Constraints

- Individual development resources.
- API usage costs and rate limits.
- Device compatibility.
- Operating-system permission restrictions.
- Processing latency.
- OCR and AI accuracy limitations.

## 9. Scope Change Management

Any new feature or major change must be evaluated for:
- Technical feasibility.
- Development effort.
- Dependencies.
- Cost.
- Impact on existing functionality.
- Testing requirements.

Approved changes will be added to the product backlog.

## 10. Definition of Initial Release Success

The initial release will be considered successful when:

- Android camera input works reliably.
- Windows screen input works reliably.
- Questions can be extracted and classified.
- Supported questions receive structured answers.
- Verification and uncertainty handling operate as designed.
- Both platforms communicate with the shared backend.
- Critical test cases pass.

## 11. Document Status

Initial scope baseline – Subject to refinement through requirements engineering and feasibility validation.
