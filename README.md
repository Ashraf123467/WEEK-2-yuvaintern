# Virtual Construction Business Intelligence – Week 2 Data Sourcing & Transformation

**Intern:** Ashraf Shabbir Shikalgar  
**Role:** Virtual Construction Business Intelligence Intern  
**Organization:** YuvaIntern (A Henry Harvin Education Initiative)  
**Duration:** November 11, 2026 – December 23, 2026 (6 Weeks)  
**Deliverable:** Week 2 – Data Sourcing, Import, and Transformation for Construction Metrics  

---

## 📌 Project Overview
This repository contains the **Week 2 Technical Documentation Report** for the Virtual Construction Business Intelligence (VCBI) internship. The focus of this phase is designing and documenting a replicable, end-to-end Extract, Transform, Load (ETL) pipeline in **Microsoft Power BI** and **Power Query (M)** using open, publicly available construction datasets—without relying on proprietary corporate data.

---

## 🎯 Key Highlights of the Report
* **Public Construction Data Sourcing Catalog:** Identifies six authoritative open data repositories—including **OGD India / MoSPI**, **U.S. Bureau of Labor Statistics (BLS)**, **FRED Commodity Price Indices**, **U.S. Census Construction Spending (VIP)**, **OSHA Severe Injury Archives**, and **Public Primavera P6 / BIM datasets**—covering cost management, labor productivity, project schedules, and site safety.
* **Multi-Format Power BI Ingestion Workflows:** Details extraction mechanics across CSV/TSV flat files (with strict UTF-8 encoding), multi-sheet Excel workbooks, live REST/Web API feeds, Folder batch imports, and nested JSON payloads.
* **8-Step Power Query (M) Data Wrangling Pipeline:** Documents header promotion, locale-specific type casting (`en-US` vs. `en-IN`), text standardization, null imputation, unpivoting wide monthly budget matrices, conditional bucketing, composite-key deduplication, and staging load optimization—complete with a replicable **Power Query (M)** script.
* **Schema Normalization & Multi-Source Bridging:** Shapes raw operational tables into a normalized Star Schema (`Fact_Project_Metrics` bridged by conformed dimensions `Dim_Date`, `Dim_Project`, `Dim_WBS_Trade`, and `Dim_Vendor`) using fuzzy matching (`Table.FuzzyNestedJoin`) and month-start date alignment.
* **Data Wrangling Challenges & Safeguards:** Provides practical resolutions for cross-region date formats, inconsistent WBS trade descriptions, embedded Excel subtotal rows, multi-granularity join fan-out, and upstream schema drift.

---

## 📂 Repository Contents
* `Week_2_Data_Sourcing_Transformation_Virtual_Construction_BI_Ashraf_Shikalgar.docx` – Complete Week 2 ETL & Data Transformation Technical Report.
