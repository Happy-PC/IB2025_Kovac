# IB2025_Kovac

# 🧠 HackMeBank Risk Classifier — Automated AI-based Risk Identification

## 📘 Project Overview

This project aims to **automate the process of risk identification and classification** in the fictional financial institution **HackMeBank** using **Large Language Models (LLMs)** such as ChatGPT or Copilot.

The application simulates and replaces manual analyst tasks by reading organizational documentation, interpreting it through selected **security risk methodologies**, and generating a structured, machine-readable output containing both **inherent** and **residual risk descriptions** with concise reasoning.

---

## 🎯 Objectives

- Automate **risk identification** based on provided company documentation (e.g., policies, procedures, API documentation, audit logs).
- Use public and standardized **methodologies** for classification:
  - [ENISA Risk Management Framework](https://www.enisa.europa.eu/topics/threat-risk-management)
  - [OWASP Risk Rating & Top 10 / ASVS](https://owasp.org/)
  - [ISO/IEC 27001:2022 & Annex A Controls](https://www.iso.org/standard/27001)
  - [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- Generate **structured risk outputs** including reasoning (justification).
- Export final data to **Excel** following the pre-defined academic template (columns such as `INHERENT_RISK_DESC`, `RESIDUAL_RISK_DESC`, `REASONING`).

---

## ⚙️ Processing Workflow

The following steps describe the automated workflow:

1. **Load Documents**
   - Read HackMeBank documentation from local disk in **PDF format**.
   - Read selected **methodology documents** (ENISA, OWASP, ISO 27001, NIST) from disk in **PDF format**.

2. **Extract and Preprocess Text**
   - Parse PDF files using Python libraries such as `pdfplumber` or `PyPDF2`.
   - Clean and normalize the text (remove headers, line breaks, special characters).
   - Tokenize and optionally lemmatize words for further processing.

3. **Chunking**
   - Split long texts into **chunks** of 500–1000 words.
   - Each chunk will be analyzed separately to stay within LLM token limits.

4. **Prompt Generation and Dispatch**
   - Prepare a **static set of prompt templates** per methodology (ENISA / OWASP / ISO27001 / NIST).
   - Insert document-specific variables:
     - `DOC_TYPE`, `FILE_NAME`, `PAGE_RANGE`, `CHUNK_ID`
     - `RISK_MATRIX` (likelihood × impact definitions)
     - `BUSINESS_IMPACT`, `THREAT_ACTORS`, `ASSUMPTIONS`
   - Append a mandatory **reasoning requirement** in the prompt (model must justify each risk conclusion briefly).
   - Send each prompt to the selected **public LLM API** (e.g., ChatGPT, Copilot).

5. **Collect and Store Outputs**
   - Receive structured responses in **JSON** format per prompt.
   - Parse output and extract relevant fields:
     - `INHERENT_RISK_DESC`
     - `RESIDUAL_RISK_DESC`
     - `REASONING`
   - Append results into a unified **Excel workbook** for further evaluation.

6. **Optional Evaluation**
   - Compare AI-generated risks with manually classified results.
   - Score consistency, accuracy, and reasoning quality.

---

## 🧩 Expected Output Structure

Each LLM response must be returned in **strict JSON** format (no markdown, no free text).  
The output schema is standardized as follows:

```json
{
  "context": {
    "file": "string",
    "pages": "string",
    "chunk_id": "string",
    "methodology": "ENISA|OWASP|ISO27001|NIST",
    "references": ["page_or_section_refs"]
  },
  "risk_item": {
    "title": "string",
    "asset": "string",
    "threat": "string",
    "vulnerability": "string",
    "inherent_likelihood": "Very Low|Low|Medium|High|Very High|insufficient_evidence",
    "inherent_impact": "Very Low|Low|Medium|High|Very High|insufficient_evidence",
    "inherent_rating": "Very Low|Low|Medium|High|Very High|insufficient_evidence",
    "existing_controls": ["strings"],
    "residual_likelihood": "Very Low|Low|Medium|High|Very High|insufficient_evidence",
    "residual_impact": "Very Low|Low|Medium|High|Very High|insufficient_evidence",
    "residual_rating": "Very Low|Low|Medium|High|Very High|insufficient_evidence"
  },
  "methodology_mapping": {
    "ENISA": { "assets": ["..."], "threat_taxonomy": ["..."], "treatment_options": ["avoid|transfer|mitigate|accept"] },
    "OWASP": { "category": "e.g., A01:2021", "asvs_sections": ["e.g., V2.1"], "recommended_controls": ["..."] },
    "ISO27001": { "annexA_controls": ["A.5.x", "A.8.x"], "gaps": ["..."] },
    "NIST": { "csf_functions": ["ID","PR","DE","RS","RC"], "sp80053_families": ["AC","AU","CM","SI", "..."] }
  },
  "recommendations": {
    "actions": ["actionable, testable mitigations"],
    "owner": "role (e.g., Head of IT Security)",
    "priority": "P1|P2|P3",
    "due": "YYYY-MM-DD"
  },
  "justification": "2–5 sentence concise rationale citing evidence (without chain-of-thought)."
}
