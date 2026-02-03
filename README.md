# 📊 Research Platform – Sample Data & Documents

This repository contains **sample companies, documents, and test data** for a research platform designed to ingest, organize, and extract insights from large volumes of **unstructured documents** such as PDFs, reports, and filings.

The dataset is **synthetic but realistic**, created to simulate real-world research workflows across multiple industries.

---

## 🎯 Purpose

This sample data is intended to help:

- Test document ingestion pipelines
- Validate text extraction, OCR, and chunking
- Build semantic search and Q&A (RAG)
- Create company- and industry-level dashboards
- Demonstrate system design and execution thinking

---

## 🗂 Repository Structure

├── README.md
├── companies.csv
└── uploads/
├── Alpha_Motors/
│ └── Alpha_Motors_Annual_Report_2024.pdf
├── Industry_Reports/
│ └── EV_Industry_Research_Report_2024.pdf
├── BlueWave_Pharma/
│ └── BlueWave_Pharma_Financial_Filing_Q2_2024.pdf
└── GreenGrid_Energy/
└── GreenGrid_Energy_Project_Note_2023.pdf

---

## 🏢 Companies Metadata

### `companies.csv`

| company_id | company_name        | industry           | country  |
|-----------|---------------------|--------------------|----------|
| C001      | Alpha Motors Ltd    | Automotive (EV)    | India    |
| C002      | BlueWave Pharma     | Pharmaceuticals    | USA      |
| C003      | GreenGrid Energy    | Renewable Energy   | Germany  |

This file is used to seed the metadata database and link documents to companies.

---

## 📄 Document Types Included

### 1️⃣ Annual Report
**Company:** Alpha Motors Ltd  

- Financial performance
- Strategic initiatives
- Risks and outlook  
- Text-heavy document suitable for summarization and insight extraction

---

### 2️⃣ Industry Research Report
**Topic:** Electric Vehicles (Asia-Pacific)  

- Market size and growth
- Industry trends
- Cross-company references
- Suitable for thematic and comparative research

---

### 3️⃣ Financial Filing (Table-heavy)
**Company:** BlueWave Pharma  

- Revenue and profit tables
- R&D expenditure breakdown
- Regulatory updates
- Suitable for table extraction and structured data parsing

---

### 4️⃣ OCR / Low-quality Document
**Company:** GreenGrid Energy  

- Poor formatting and inconsistent text
- Simulates scanned PDFs
- Used to test OCR robustness and error handling

---

## 🔍 Example Queries for Testing

### Research Questions
- What risks are mentioned for Alpha Motors?
- Which companies are active in EV-related projects?
- Compare R&D spending across companies
- What regulatory approvals has BlueWave Pharma received?

### Dashboard Metrics
- Revenue by company
- R&D spend by industry
- Risk themes across documents
- Projects by region and timeline

---

## ⚠️ Disclaimer

All companies, documents, figures, and data in this repository are **fictional** and created solely for demonstration and testing purposes.  
They do **not** represent real entities or financial information.

---

## 🚀 Next Steps

This dataset can be extended with:

- More companies and industries
- Multi-year filings
- Scanned PDFs with images
- Real-world regulatory filings (public data)
- User interaction logs for analytics testing
