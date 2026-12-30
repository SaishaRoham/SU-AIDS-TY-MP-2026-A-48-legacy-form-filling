# 🤖 Computer-Use Agent for Legacy Form Filling

<h3 align="center">Vision-Grounded Process Automation with Verification-Based Abort for Legacy Web Interfaces</h3>

<p align="center">
  <img src="docs/assets/project-banner.png" alt="Computer-Use Agent Project Banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-MP--01.5-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Domain-Agentic%20AI-purple?style=for-the-badge">
  <img src="https://img.shields.io/badge/Level-L3-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Under%20Development-orange?style=for-the-badge">
</p>

<p align="center">
  <b>Automating legacy web forms with intelligence, accuracy and safety.</b>
</p>

---

## 📌 1. Project Information

| Details | Description |
|---|---|
| Project ID | MP-01.5 |
| Project Title | Computer-Use Agent for Legacy Form Filling |
| Formal Title | Vision-Grounded Process Automation with Verification-Based Abort for Legacy Web Interfaces |
| University | Sanjivani University |
| Department | Artificial Intelligence & Data Science |
| Academic Year | 2026–2027 |
| Division | A |
| Team Number | 48 |
| Development Level | L3 – Production |

## 🎯 2. Problem Statement

Organizations spend significant time manually transferring information from documents into browser-based legacy applications where APIs are unavailable.

This project aims to develop an intelligent computer-use agent that reads source documents, identifies the correct web form fields, automatically enters information and verifies every entry against the original source.

When a mismatch or low-confidence result is detected, the agent safely aborts the operation and generates an execution report instead of allowing potentially incorrect data submission.

## 💡 3. Proposed Solution

We propose an AI-powered computer-use agent that combines:

- Intelligent Document Processing.
- Optical Character Recognition (OCR).
- Large Language Models (LLMs).
- Vision-Language Models (VLMs).
- Browser automation.
- DOM and Accessibility Tree extraction.
- Verification-based safe-abort mechanisms.

The system prioritizes accuracy and reliability over blindly completing form submissions.

## 🏗️ 4. System Architecture

```mermaid
flowchart TD
    A["📄 Source Document<br/>PDF / Scanned Form"] --> B["OCR Engine"]
    B --> C["Information Extraction"]
    C --> D["AI Field Mapping"]
    E["Legacy Web Application"] --> F["DOM & Accessibility Tree"]
    E --> G["Visual Understanding"]
    F --> H["Computer-Use Agent"]
    G --> H
    D --> H
    H --> I["Playwright Automation"]
    I --> J["Form Filling"]
    J --> K["Verification Engine"]
    K --> L{"Values Match?"}
    L -->|Yes| M["Validated Completion"]
    L -->|No / Low Confidence| N["Safe Abort"]
    M --> O["Execution Report"]
    N --> O
```

## 🔄 5. Project Workflow

1. Upload a source document.
2. Extract information using OCR.
3. Convert extracted information into structured data.
4. Open the legacy web application.
5. Identify form fields using DOM and accessibility information.
6. Use visual grounding when web structure is unavailable.
7. Map document values to the appropriate fields.
8. Fill the form using Playwright.
9. Read back the entered information.
10. Compare entered values with the original source.
11. Complete the task or safely abort.
12. Generate a detailed execution report.

## 🛠️ 6. Technology Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,flask,html,css,js,git,github,vscode" alt="Technology Stack">
</p>

| Category | Technology |
|---|---|
| Programming Language | Python |
| Browser Automation | Playwright |
| OCR | PaddleOCR / docTR |
| AI Reasoning | Large Language Models |
| Visual Understanding | Vision-Language Models |
| Web Understanding | DOM and Accessibility Tree |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript |
| Document Processing | PDF Processing |
| Testing | Pytest |
| Version Control | Git and GitHub |

## ⭐ 7. Key Features

- 📄 Automated PDF and scanned document processing.
- 🔍 Intelligent information extraction.
- 🧠 AI-powered field identification and mapping.
- 🌐 Browser-based legacy form automation.
- 👁️ Vision-based element grounding.
- ✅ Field-level verification.
- 🛑 Confidence-based safe-abort mechanism.
- 📊 Execution monitoring and error reporting.
- 🧪 Automated regression testing.

## 📊 8. Evaluation Metrics

| Metric | Purpose |
|---|---|
| Field-Level Accuracy | Measures correctly entered fields |
| Task Completion Rate | Measures successfully completed tasks |
| Silent Wrong-Entry Rate | Measures incorrect entries that go undetected |
| Verification Accuracy | Measures the ability to detect mismatches |
| Safe-Abort Rate | Measures safe stopping under uncertainty |

### Baseline vs Proposed System

| Evaluation Metric | Baseline | Proposed System |
|---|---:|---:|
| Field-Level Accuracy | TBD | TBD |
| Task Completion Rate | TBD | TBD |
| Silent Wrong-Entry Rate | TBD | TBD |
| Verification Accuracy | TBD | TBD |

*Actual experimental results will be added after implementation and evaluation.*

## 🖥️ 9. Application Screenshots

### Main Dashboard

![Application Dashboard](docs/assets/dashboard.png)

### System Architecture

![System Architecture](docs/assets/architecture.png)

### Project Demonstration

![Project Demonstration](docs/assets/demo.png)

*Screenshots will be updated as the application modules are developed.*

## 📁 10. Repository Structure

```text
SU-AIDS-TY-MP-2026-A-48-legacy-form-filling/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── configs/
│   └── config.yaml
│
├── data/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   └── DATA_CARD.md
│
├── src/
│   └── legacy
