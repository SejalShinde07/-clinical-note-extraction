# MP-06.3: Clinical Note Structuring with Verifiable Extraction

Project ID: MP-06.3  
Project Domain: NLP | LLM | Trustworthy AI | Data Science  
Project Level: L2–L3  
Student: Sejal Dinesh Shinde  
PRN: 2124UDSM1029
Dept: TY AIDS A 

## 1. Problem Statement

Hospitals generate large amounts of unstructured clinical information through discharge summaries, prescriptions and doctor consultation notes. Extracting important medical information manually is time-consuming and can lead to errors.

This project proposes an AI-powered system that extracts structured information from free-text clinical documents, including diagnoses, medications, dosage, frequency, procedures and follow-up instructions.

Every extracted value must be traceable to its original text in the document. The system will identify and reject or flag extracted information that does not have supporting evidence, helping reduce AI hallucinations.

## 2. Objectives

1. Develop an AI-based system to extract important medical information from unstructured clinical documents.
2. Identify diagnoses, medications, dosage, frequency, procedures and follow-up instructions.
3. Convert extracted information into structured JSON records.
4. Verify every extracted value using its original character span.
5. Compare rule-based extraction with NLP and LLM-based approaches.
6. Evaluate the system using precision, recall, F1-score and hallucination rate.
7. Improve the reliability of automated clinical information extraction.

## 3. Project Requirements

### Functional Requirements

- Accept clinical documents in PDF or TXT format.
- Extract and preprocess document text.
- Identify important medical entities and information.
- Extract medication names, dosages and frequencies.
- Generate structured JSON output.
- Verify extracted values against the original document.
- Flag unsupported or potentially incorrect information.
- Display extracted information with its source evidence.

### Non-Functional Requirements

- Accuracy and reliability of extracted information.
- Maintain traceability between source text and extracted values.
- Protect sensitive patient information.
- Provide a modular and maintainable system design.
- Support reproducible evaluation.

## 4. Dataset and Sources

The following datasets are proposed for the project:

### A. MIMIC-IV-Note

Official source: https://physionet.org/content/mimic-iv-note/

- Contains de-identified clinical notes.
- Includes discharge summaries and other clinical documents.
- Requires credentialed access and CITI training.

### B. n2c2 Clinical NLP Datasets

Official source: https://portal.dbmi.hms.harvard.edu/projects/n2c2-nlp/

- Provides de-identified clinical text datasets.
- Useful for medical entity extraction and clinical NLP research.
- Access may require registration and approval.

### C. Synthetic Clinical Notes

If access to restricted datasets is unavailable, synthetic discharge summaries will be created using predefined templates and a public drug vocabulary.

**Initial dataset strategy:** Begin with synthetic clinical notes and explore access to the restricted datasets.

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| spaCy | Natural Language Processing |
| medspaCy | Clinical text processing |
| scispaCy | Biomedical information extraction |
| BioClinicalBERT | Clinical language understanding |
| LLM | Comparison-based information extraction |
| RxNorm / Indian National Formulary | Drug normalisation |
| RapidFuzz | Fuzzy text matching |
| FastAPI | Backend API |
| React | Frontend interface |
| SQLite | Structured data storage |

## 6. Proposed Methodology

The proposed system will follow these steps:

1. Document Input: Accept clinical notes and discharge summaries.
2. Text Preprocessing: Extract and clean the document text.
3. Information Extraction: Identify diagnoses, medications, dosages, procedures and follow-up instructions.
4. Structured Output: Convert the extracted information into JSON format.
5. Span Verification: Check whether each extracted value is supported by the original document text.
6. Evaluation: Compare extraction methods using precision, recall, F1-score and hallucination rate.

## 7. Expected Outcomes

The expected deliverables are:

1. An AI-based clinical information extraction approach.
2. Automated identification of important medical information.
3. Structured JSON output from unstructured clinical documents.
4. A character-span verification mechanism.
5. Identification of unsupported or hallucinated information.
6. Comparative evaluation of rule-based and AI-based extraction methods.
7. A documented and reproducible project proposal.

**Note:** These are proposed outcomes. Actual performance and experimental results will be reported only after implementation and evaluation.

## 8. Research Scope

The project focuses on combining clinical NLP, structured information extraction and evidence-based verification.

Existing clinical NLP approaches, including medspaCy and BioClinicalBERT, provide a foundation for medical information extraction. The proposed work will focus on evaluating whether extracted values are directly supported by their original source text.

## 9. References

1. MIMIC-IV-Note: https://physionet.org/content/mimic-iv-note/
2. n2c2 Clinical NLP: https://portal.dbmi.hms.harvard.edu/projects/n2c2-nlp/
3. medspaCy: https://github.com/medspacy/medspacy
4. spaCy: https://spacy.io/
5. scispaCy: https://allenai.github.io/scispacy/

## 10. Project Status

Current Stage: Problem Statement Selection and Project Proposal Preparation.

Project ID: MP-06.3

Student: Sejal Shinde

Institution: Sanjivani University
