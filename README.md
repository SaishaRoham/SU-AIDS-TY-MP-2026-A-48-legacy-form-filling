# legacy-form-filling-agent
An AI-powered computer-use agent that automates legacy web form filling using OCR, vision-language models, browser automation and verification-based safe abort mechanisms.


# 🤖 Computer-Use Agent for Legacy Form Filling

### Vision-Grounded Process Automation with Verification-Based Abort for Legacy Web Interfaces

**Project ID:** MP-01.5

## 📌 About the Project

An AI-powered computer-use agent designed to automate structured data entry in browser-based legacy web applications where APIs are unavailable.

The system extracts information from source documents, identifies corresponding fields on web interfaces, automatically enters data and verifies every entry against the original source.

If a mismatch or low-confidence result is detected, the agent safely aborts the operation and generates an error report.

## 🎯 Problem Statement

Organizations spend significant time manually transferring information from documents into legacy web applications.

This project aims to automate that process using AI, OCR, computer vision and browser automation while prioritizing accuracy, verification and safe execution.

## 🏷️ Domain

- Agentic AI
- Artificial Intelligence & Machine Learning
- Computer Vision
- Robotic Process Automation (RPA)
- Intelligent Document Processing

## 🛠️ Tech Stack

- **Language:** Python
- **Browser Automation:** Playwright
- **AI:** LLM, Vision-Language Model
- **OCR:** PaddleOCR / docTR
- **Web Development:** Flask, HTML, CSS, JavaScript
- **Web Understanding:** DOM, Accessibility Tree
- **Testing:** Pytest
- **Version Control:** Git and GitHub

## ⚙️ Key Features

- PDF and scanned document information extraction.
- Intelligent form-field identification.
- Automated browser-based data entry.
- AI-based field mapping.
- Field-level verification.
- Confidence-based decision making.
- Safe-abort mechanism.
- Error and execution report generation.

## 🔄 Workflow

1. Upload source document.
2. Extract information using OCR.
3. Process and structure extracted data.
4. Identify target web form fields.
5. Map document information to form fields.
6. Fill the form using Playwright.
7. Verify entered values against the source.
8. Abort safely if mismatches are detected.
9. Generate execution report.

## 📊 Evaluation Metrics

- Field-Level Accuracy
- Task Completion Rate
- Silent Wrong-Entry Rate
- Verification Accuracy
- Safe-Abort Rate

## 🌍 Applications

- Government portals
- Banking
- Healthcare administration
- Insurance
- Enterprise back-office operations

## 🚧 Project Status

Under Development

---

**Building intelligent automation with accuracy, reliability and safety.**
