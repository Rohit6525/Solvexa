# Solvexa – Requirements Traceability Matrix (RTM)

**Document Version:** 1.0  
**Status:** Initial Draft

## 1. Purpose

The Requirements Traceability Matrix establishes relationships between Solvexa's functional requirements, user stories and test cases.

It ensures that every requirement is accounted for during implementation and validation.

## 2. Traceability Matrix

| Requirement ID | Requirement Description | User Story | Test Case ID | Priority |
|---|---|---|---|---|
| FR-AND-001 | Camera permission | US-AND-001 | TC-AND-001 | P0 |
| FR-AND-002 | Live camera preview | US-AND-002 | TC-AND-002 | P0 |
| FR-AND-003 | Camera frame analysis | US-AND-003 | TC-AND-003 | P0 |
| FR-WIN-001 | Screen selection | US-WIN-001 | TC-WIN-001 | P0 |
| FR-WIN-003 | Screen change detection | US-WIN-002 | TC-WIN-002 | P0 |
| FR-WIN-004 | Floating answer panel | US-WIN-003 | TC-WIN-003 | P1 |
| FR-AI-001 | Question classification | US-AI-001 | TC-AI-001 | P0 |
| FR-AI-002 | Question solving | US-AI-002 | TC-AI-002 | P0 |
| FR-AI-003 | Answer explanation | US-AI-004 | TC-AI-003 | P1 |
| FR-AI-004 | Answer verification | US-AI-003 | TC-AI-004 | P0 |
| FR-BE-001 | API request handling | US-BE-001 | TC-BE-001 | P0 |
| FR-BE-002 | Processing orchestration | US-BE-002 | TC-BE-002 | P0 |
| FR-UI-001 | Structured result display | US-UI-001 | TC-UI-001 | P0 |
| FR-UI-002 | Question history | US-UI-002 | TC-UI-002 | P1 |
| FR-DATA-002 | Session deletion | US-UI-002 | TC-DATA-001 | P1 |

## 3. Non-Functional Requirement Traceability

| NFR ID | Quality Attribute | Verification Method |
|---|---|---|
| NFR-PER-001 | Adaptive frame processing | Performance testing |
| NFR-PER-002 | Duplicate request suppression | Integration testing |
| NFR-PER-003 | Processing latency | Performance benchmarking |
| NFR-ACC-001 | OCR accuracy | OCR benchmark dataset |
| NFR-ACC-003 | Answer accuracy | Verified question dataset |
| NFR-REL-001 | Network failure handling | Failure testing |
| NFR-SEC-001 | Credential protection | Security review |
| NFR-PRI-001 | Camera and screen permissions | Platform testing |
| NFR-USA-001 | Monitoring status visibility | Usability testing |
| NFR-MAI-001 | Modular architecture | Architecture review |

## 4. Test Case Identification

Test cases will use the following naming convention:

- TC-AND: Android test cases.
- TC-WIN: Windows test cases.
- TC-AI: AI engine test cases.
- TC-BE: Backend test cases.
- TC-UI: User interface test cases.
- TC-DATA: Data management test cases.

Detailed test procedures, test data, expected results and execution status will be maintained in the testing documentation.

## 5. Traceability Rules

1. Every functional requirement should map to at least one test case.
2. Every P0 requirement must have a corresponding implementation and validation plan.
3. Each user story must reference its associated requirement.
4. Changes to requirements must be reflected in the RTM.
5. Test results must be recorded after execution.
6. Removed requirements must retain a documented reason for removal.

## 6. Traceability Status

| Status | Meaning |
|---|---|
| Planned | Requirement documented |
| In Development | Implementation underway |
| Implemented | Code completed |
| Testing | Validation underway |
| Passed | Acceptance tests passed |
| Failed | Validation unsuccessful |
| Deferred | Intentionally postponed |

## 7. Coverage Metrics

The following metrics will be maintained:

- Requirements coverage = Requirements linked to test cases / Total requirements × 100.
- Implementation coverage = Implemented requirements / Total approved requirements × 100.
- Test pass rate = Passed test cases / Executed test cases × 100.

These metrics will be calculated using actual project data once implementation and testing begin.

## 8. Document Status

Initial traceability baseline. Test case IDs are planned identifiers; detailed test cases and execution evidence will be created during the testing phase.
