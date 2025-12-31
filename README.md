# Global Banking Market Intelligence

## Overview
Financial data published by central banks and commercial banks across countries is rich but fragmented, unstructured and inconsistent in format. This makes cross-country analysis, market sizing and comparative research time-consuming.

This project builds a **reproducible data pipeline** to extract and store key banking-sector metrics from **central bank publications** and **commercial bank annual reports** into a unified relational database. The resulting dataset enables **global market sizing**, **cross-country comparisons** and **bank-level analysis**.

## Data Sources

### Central Banks (examples)
- Reserve Bank of India (RBI)
- Federal Reserve (USA)
- Bank of England (UK)

Data includes:
- Total banking sector assets
- Deposits and credit
- Number of commercial banks
- Yearly aggregates and growth indicators

### Commercial Banks (examples)
- JP Morgan Chase
- Bank of America
- HSBC
- Barclays
- HDFC Bank
- ICICI Bank

Data includes:
- Total assets
- Deposits
- Net interest income
- Non-performing loan (NPL) ratios (where available)
- Capital adequacy metrics (where available)

All data is sourced from **publicly available annual reports and official publications**.

## Pipeline Architecture

1. **Document Ingestion**
   - Central bank reports and bank annual reports collected as PDFs
   - Metadata recorded (source, year, institution type)

2. **Data Extraction**
   - Tables and metrics extracted using Python based PDF parsing tools
   - Semi-automated extraction with validation checks

3. **Data Cleaning & Normalization**
   - Currency and unit normalization
   - Consistent column naming
   - Handling missing and non-comparable fields

4. **Database Load**
   - Cleaned data loaded into a relational database 
   - Year-wise, repeatable ingestion

5. **Analysis & Querying**
   - SQL based market sizing and comparison queries
   - Bank level market share and concentration analysis

