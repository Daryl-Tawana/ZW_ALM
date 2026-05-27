# Demo Data Files for ZW-ALM System

## Overview
These files contain sample data extracted from the embedded demo dataset in the ZWALM_System.html application. They represent a realistic Zimbabwe insurance company dataset as of December 31, 2024.

---

## Excel Files (Recommended for Sharing)

### 1. **Premium_Data_2024.xlsx**
**Size:** 5.2 KB | **Format:** Excel Workbook

Contains gross and net written premium data by insurance class.

| Class | GWP | NWP | RI | Gross UPR | Net UPR |
|-------|-----|-----|----|-----------|---------| 
| Agriculture | 32,673,035 | 29,868,704 | 2,804,330 | 20,698,786 | 20,435,318 |
| Engineering | 672,099 | 500,498 | 171,601 | 299,362 | 234,562 |
| Liability | 122,341 | 48,227 | 74,113 | 15,146 | 9,260 |
| Motor | 8,413,285 | 4,211,978 | 4,201,307 | 2,921,100 | 1,368,198 |
| Accident | 7,952,059 | 4,552,733 | 3,399,326 | 2,530,284 | 2,111,933 |
| Property | 1,025,924 | 234,405 | 791,520 | 261,154 | 63,041 |

**Columns:**
- GWP: Gross Written Premium
- NWP: Net Written Premium  
- RI: Reinsurance ceded
- Gross/Net UPR: Unearned Premium Reserves

---

### 2. **Claims_Paid_2024.xlsx**
**Size:** 5.3 KB | **Format:** Excel Workbook

Contains historical paid claims data from 2022–2023.

**Columns:**
- ZWL: Amount in Zimbabwe currency
- USD: Amount in US dollars (where applicable)
- Type: Claim type (Crop, Motor, Plant-Liability, Tobacco, etc.)
- D.O.L: Date of Loss
- Reported: Date claim was reported
- DATE PAID: Settlement date

**11 sample claims** ranging from ZWL 1.1M to ZWL 54.5M

---

### 3. **Outstanding_Claims.xlsx**
**Size:** 5.0 KB | **Format:** Excel Workbook

Contains outstanding (unresolved) claims data as of Dec 31, 2024.

**Columns:**
- Occur Date: Date of loss event
- Currency: Claim denomination (USD)
- Claim Amount Inc: Total claim including inflation/adjustment
- Gross Inc: Gross outstanding before recovery
- Net Inc: Net outstanding after recoveries

**4 outstanding claims** totaling ~USD 1.24M

---

### 4. **ZICARP_QRT_Dec2024.xlsx**
**Size:** 6.4 KB | **Format:** Excel Workbook (Multi-sheet)

Complete balance sheet formatted for ZICARP regulatory reporting.

**Sheet 1: Assets**
- Admissible assets: Property, Equities, Gold, Cash, Receivables
- Inadmissible assets: Intangibles, IT, Furniture, Vehicles
- Total Admissible: ZWG 747.8M

**Sheet 2: Own Funds**
- Share Capital: ZWG 6.1M
- Retained Earnings: ZWG 404.8M
- Recon Reserve: ZWG -5.2M
- **Total: ZWG 405.7M**

**Sheet 3: Liabilities**
- Technical Provisions: ZWG 500M
- Non-Tech Liabilities: ZWG 299.2M
- **Total: ZWG 799.2M**

---

## CSV Files (Alternative Format)

CSV versions are also available for import into other systems:
- `Premium_Data_2024.csv`
- `Claims_Paid_2024.csv`
- `Outstanding_Claims.csv`
- `Balance_Sheet_2024.csv`
- `Outstanding_Claims_Reserve.csv`

---

## How to Use These Files

### Option 1: Upload to ZW-ALM Dashboard
1. Open `http://localhost:8000/ZWALM_System.html`
2. Drag & drop the Excel files onto the upload area
3. System auto-detects format and imports data
4. Click **"▶ Run ALM Engine"** to generate results

### Option 2: Share with Stakeholders
- Email Excel files to colleagues
- No software installation required to view
- Opens in Excel, Google Sheets, LibreOffice Calc
- Data is ready for ZICARP compliance review

### Option 3: Integration with Other Systems
- Use CSV files for data warehouse imports
- Formulas maintain currency precision (ZWG)
- All dates in ISO 8601 format (YYYY-MM-DD)

---

## Data Dictionary

### Columns Reference

| Column | Description | Unit | Example |
|--------|-------------|------|---------|
| GWP | Gross Written Premium | ZWG | 32,673,035 |
| NWP | Net Written Premium (after reinsurance) | ZWG | 29,868,704 |
| RI | Reinsurance ceded | ZWG | 2,804,330 |
| UPR | Unearned Premium Reserve | ZWG | 20,698,786 |
| D.O.L | Date of Loss | YYYY-MM-DD | 2023-01-10 |
| Currency | Denomination | Code | USD / ZWL |
| OCR | Outstanding Claims Reserve | ZWG | - |
| ClaimAmount | Total claim value incl. inflation | ZWG | 829,973 |

---

## Data Validation Notes

- **Currency:** All amounts in ZWG unless marked USD
- **Dates:** ISO 8601 format (YYYY-MM-DD)
- **Decimals:** Standard (no thousands separator in raw data)
- **Null values:** Empty cells indicate no USD component
- **Regime:** Data represents Dec 31, 2024 (year-end snapshot)

---

## Disclaimer

This is **demo data for system demonstration purposes only**. It reflects:
- A hypothetical Zimbabwe-based non-life insurance company
- Realistic data volumes and structures per ZICARP requirements
- IFRS 17 classification principles
- Not actual financial data

For production use, replace with actual company data.

---

## Files Generated
```
✓ Premium_Data_2024.xlsx         (5.2 KB)
✓ Claims_Paid_2024.xlsx           (5.3 KB)
✓ Outstanding_Claims.xlsx         (5.0 KB)
✓ ZICARP_QRT_Dec2024.xlsx         (6.4 KB)
+ CSV alternatives for each
```

**Total Demo Package:** ~27 KB

---

Generated: May 27, 2026
