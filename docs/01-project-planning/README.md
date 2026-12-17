# Solvexa – Project Charter

## 1. Project Overview

Solvexa is a personal AI-powered question intelligence platform designed to detect, extract, understand and solve questions from live camera feeds and computer screens.

The project will initially target Android and Windows platforms, using a shared backend and AI processing engine.

## 2. Problem Statement

Manually identifying, extracting and solving questions from visual sources can be time-consuming. Existing AI tools often require users to manually capture images, upload screenshots or enter questions.

Solvexa aims to streamline this process through automated visual question detection, OCR, AI-based reasoning and answer verification.

## 3. Project Objectives

- Develop an Android application with live camera-based question detection.
- Develop a Windows application with screen-based question detection.
- Implement a shared AI question-processing engine.
- Extract questions using OCR and computer vision.
- Generate structured answers and explanations using LLMs.
- Implement answer validation and uncertainty detection.
- Maintain question history and session management.

## 4. Project Scope

### In Scope
- Android camera integration.
- Windows screen capture.
- OCR and question extraction.
- MCQ, True/False and numerical question processing.
- LLM integration.
- Answer verification.
- Shared backend and database.
- Testing and performance evaluation.

### Out of Scope – Initial Release
- Commercial subscriptions and billing.
- Multi-tenant enterprise administration.
- Public API access for third-party developers.
- Training a foundation LLM from scratch.

## 5. Target Platforms

- Android application.
- Windows desktop application.

## 6. Proposed Technology Stack

- Python and FastAPI.
- React and TypeScript.
- Capacitor and Kotlin for Android.
- Electron and Node.js for Windows.
- OpenCV and OCR libraries.
- LLM APIs.
- PostgreSQL.

## 7. Development Methodology

The project will follow an Agile development methodology with iterative and incremental delivery.

Work will be organized into epics, user stories, tasks, subtasks and sprints.

## 8. Constraints and Assumptions

- Initially developed by an individual developer.
- Limited development resources and budget.
- External LLM APIs may introduce usage costs and latency.
- Platform-specific permissions are required for camera and screen capture.
- Internet connectivity may be required for cloud AI processing.

## 9. Risks

- OCR extraction errors.
- Incorrect AI-generated answers.
- High processing latency.
- API availability and cost.
- Android and Windows integration complexity.
- Privacy and security risks.

## 10. Success Criteria

- Both target platforms can provide visual input.
- Questions are extracted and classified correctly.
- Supported question types receive structured answers.
- Answer verification works where applicable.
- Processing errors and uncertainty are communicated clearly.
- Core functionality passes defined tests.

## 11. Project Status

Planning and requirements engineering.

This charter is an initial baseline and may evolve as technical feasibility is evaluated.
