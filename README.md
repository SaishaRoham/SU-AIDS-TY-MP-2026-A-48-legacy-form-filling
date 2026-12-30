# legacy-form-filling-agent
An AI-powered computer-use agent that automates legacy web form filling using OCR, vision-language models, browser automation and verification-based safe abort mechanisms.


# MP-01.5: Computer-Use Agent for Legacy Form Filling

**Formal Title:** Vision-Grounded Process Automation with Verification-Based Abort for Legacy Web Interfaces

**Domain:** Agentic AI | Computer Vision | LLM | Forward Deployed Engineering

## 1. Problem Statement

Build an intelligent computer-use agent that automates structured data entry in browser-based legacy web applications where APIs are unavailable.

The agent reads source documents, identifies appropriate form fields, enters information and verifies the entered values against the original source.

When confidence is low or a mismatch occurs, the agent safely aborts the operation and generates an error report.

## 2. Objectives

- Automate legacy web form filling.
- Extract information from PDFs and scanned documents.
- Identify form fields using DOM, accessibility trees and visual grounding.
- Verify entered information.
- Detect incorrect entries and safely abort.
- Measure field-level accuracy and silent wrong-entry rate.

## 3. Technology Stack

| Category | Technology |
|---|---|
| Programming | Python |
| Automation | Playwright |
| OCR | PaddleOCR / docTR |
| AI | Vision-Language Model, LLM |
| Web understanding | DOM, Accessibility Tree |
| Web application | Flask |
| Testing | Pytest |

## 4. Dataset

- FUNSD
- RVL-CDIP
- Locally hosted simulated legacy government form.

Dataset access, licence and actual dataset statistics will be documented in DATA_CARD.md.

## 5. System Workflow

Document Input → OCR → Information Extraction → Field Mapping → Browser Automation → Verification → Safe Abort / Completion Report.

## 6. Evaluation Results

| Metric | Baseline | Proposed System |
|---|---|---|
| Field-level accuracy | TBD | TBD |
| Task completion rate | TBD | TBD |
| Silent wrong-entry rate | TBD | TBD |

*Results will be updated after actual experiments.*

## 7. Installation and Execution

Installation and execution instructions will be updated as the implementation progresses.

## 8. Repository Structure

Refer to the project directory structure for source code, data, configurations, experiments, tests and documentation.

## 9. Known Limitations

To be documented after system testing and failure analysis.

## 10. Team Members & Team Number

Saisha Ganesh Roham

1048

## 11. Project Guide

Dr. Satynarayan

## 12. Project Status

Under Development 🚧
