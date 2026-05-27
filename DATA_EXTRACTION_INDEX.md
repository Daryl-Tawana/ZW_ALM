# ZW-ALM: Complete Data Extraction Package

**Date Generated:** May 27, 2026  
**System:** Zimbabwe Asset Liability Management Platform v1.0

---

## 📦 Package Contents

This package contains **all extractable data and parameters** from the ZW-ALM system, organized for sharing and external use.

### **Data Files (Demo Dataset)**

| File | Size | Purpose | Format |
|------|------|---------|--------|
| [Premium_Data_2024.xlsx](Premium_Data_2024.xlsx) | 5.2 KB | Insurance premiums by class | Excel |
| [Claims_Paid_2024.xlsx](Claims_Paid_2024.xlsx) | 5.3 KB | Historical paid claims | Excel |
| [Outstanding_Claims.xlsx](Outstanding_Claims.xlsx) | 5.0 KB | Unresolved claims reserves | Excel |
| [ZICARP_QRT_Dec2024.xlsx](ZICARP_QRT_Dec2024.xlsx) | 6.4 KB | Regulatory balance sheet | Excel |

**Also available in CSV format** for easy ETL/integration

### **Economic Parameters & Assumptions**

| File | Size | Purpose |
|------|------|---------|
| [Economic_Parameters_2024.xlsx](Economic_Parameters_2024.xlsx) | 9.6 KB | Structured economic data (5 sheets) |
| [ECONOMIC_PARAMETERS.md](ECONOMIC_PARAMETERS.md) | 13 KB | Complete parameter documentation |

### **Documentation**

| File | Purpose |
|------|---------|
| [DEMO_DATA_FILES.md](DEMO_DATA_FILES.md) | Demo dataset explanation |
| [DATA_EXTRACTION_INDEX.md](DATA_EXTRACTION_INDEX.md) | This file |

---

## 📊 Economic Parameters Summary

### **Regime-Switching Model**
- **3-State Markov Framework** (Hamilton 1989)
- **Transition Matrix** - annual probabilities between Stable, Volatile, Crisis
- **Current State:** 22% Stable, 61% Volatile, 17% Crisis (Dec 2024)

### **Asset Returns & Volatility**
- **6 Asset Classes** with regime-specific returns
- **Property:** 12.4% (Stable) → -15.2% (Crisis)
- **Equities:** 18.6% (Stable) → -28.4% (Crisis)
- **Gold:** 6.1% (Stable) → +22.7% (Crisis) — hedge asset

### **Risk Capital Charges**
- **Equity Risk:** 32% listed, 45% unlisted shock
- **Property Risk:** 25% NAV shock
- **Market Correlation Matrix:** 5×5 correlation structure
- **Underwriting Risk:** Class-specific by line of business

### **Technical Provisions (IFRS 17)**
- **IBNR:** 5.0% of NWP
- **UPR:** 365th daily proportional method
- **Risk Adjustment:** 10-20% by class
- **Loss Component:** Triggered when CR > 1.0

### **Operational Risk**
- **Formula:** max(3% BSCR, 3% NEP)

### **Liquidity & Duration**
- **Asset Duration:** 9.5 years (property-weighted)
- **Liability Duration:** 0.8 years (short-tail)
- **LCR Target:** ≥ 1.0 (100% coverage)
- **LCR Haircuts:** Cash 100%, Property 5%, Others 50-95%

---

## 🔍 Data Details by Sheet

### Economic_Parameters_2024.xlsx Contains:

**Sheet 1: Regime Model**
- 3×3 Markov transition matrix
- Current regime probabilities
- Regime state descriptions

**Sheet 2: Returns & Volatility**
- 6 asset classes × 3 regimes (returns)
- 6 asset classes × 3 regimes (volatility)
- 18 parameter cells total

**Sheet 3: Risk Factors**
- Individual market risk shocks
- 5×5 correlation matrix
- Risk aggregation parameters

**Sheet 4: Underwriting Risk**
- Premium risk by 7 insurance classes
- Reserve risk by class
- Risk adjustment factors

**Sheet 5: Key Assumptions**
- 18 major model assumptions
- Technical provision methodology
- Stress testing parameters
- ALM projection assumptions

---

## 💾 How to Use These Files

### **Option 1: Upload to Dashboard**
```
1. Open http://localhost:8000/ZWALM_System.html
2. Drag & drop Excel files onto upload area
3. System auto-detects format
4. Click "▶ Run ALM Engine"
```

### **Option 2: Integrate into Your Model**
```
Python:
import openpyxl
wb = openpyxl.load_workbook('Economic_Parameters_2024.xlsx')
regime_sheet = wb['Regime Model']

R-script:
library(readxl)
transitions <- read_excel('Economic_Parameters_2024.xlsx', sheet='Regime Model')
```

### **Option 3: Share with Stakeholders**
- Email the `*.xlsx` files directly
- No software installation needed to view
- Opens in Excel, Google Sheets, LibreOffice
- Ready for ZICARP board reporting

---

## 📋 Complete File Listing

```
/workspaces/ZW_ALM/

Data Files:
  ✓ Premium_Data_2024.xlsx              5.2 KB
  ✓ Premium_Data_2024.csv               316 B
  ✓ Claims_Paid_2024.xlsx               5.3 KB
  ✓ Claims_Paid_2024.csv                559 B
  ✓ Outstanding_Claims.xlsx             5.0 KB
  ✓ Outstanding_Claims.csv              181 B
  ✓ Outstanding_Claims_Reserve.csv      152 B
  ✓ ZICARP_QRT_Dec2024.xlsx             6.4 KB
  ✓ Balance_Sheet_2024.csv              476 B

Economic Parameters:
  ✓ Economic_Parameters_2024.xlsx       9.6 KB
  ✓ ECONOMIC_PARAMETERS.md              13 KB

Documentation:
  ✓ DEMO_DATA_FILES.md                  4.9 KB
  ✓ DATA_EXTRACTION_INDEX.md            This file

Core System Files:
  ✓ alm_engine.js                       52 KB   (Calculation engine)
  ✓ ZWALM_System.html                   ~112 KB (Dashboard application)
  ✓ README.md                           Usage guide
```

**Total Extracted Package:** ~75 KB (easily sharable)

---

## 🔗 Data Dependencies

```
Economic_Parameters_2024.xlsx
        ↓
    Used by ↓
        ↓
   alm_engine.js
   (52 KB of JavaScript)
        ↓
   ZWALM_System.html
   (Web Dashboard)
        ↓
    Accepts ↓
        ↓
Demo Data Files (*.xlsx)
   + Manual Inputs
        ↓
   Generates ↓
        ↓
ALM Results:
- SCR, MCR, Own Funds
- 12 analytical sections
- Charts & reports
```

---

## ⚙️ System Architecture

```
┌─────────────────────────────────────────────┐
│         ZW-ALM System Architecture          │
├─────────────────────────────────────────────┤
│                                             │
│  1. INPUT LAYER                             │
│  ├─ Premium_Data_2024.xlsx                  │
│  ├─ Claims_Paid_2024.xlsx                   │
│  ├─ Outstanding_Claims.xlsx                 │
│  ├─ ZICARP_QRT_Dec2024.xlsx                 │
│  └─ Economic_Parameters (embedded)          │
│                                             │
│  2. PROCESSING ENGINE                       │
│  ├─ alm_engine.js (27 calculation functions)│
│  ├─ Technical Provisions (IFRS 17)          │
│  ├─ SCR & MCR (ZICARP)                      │
│  ├─ Regime Switching (Markov)               │
│  └─ ALM Optimization                        │
│                                             │
│  3. VISUALIZATION LAYER                     │
│  ├─ ZWALM_System.html (12 sections)         │
│  ├─ Charts & KPI cards                      │
│  ├─ Stress scenarios                        │
│  └─ ALM optimizer                           │
│                                             │
│  4. OUTPUT                                  │
│  ├─ Dashboard analytics                     │
│  ├─ Regulatory reports                      │
│  └─ Exportable data                         │
│                                             │
└─────────────────────────────────────────────┘
```

---

## 🎯 Use Cases

### **1. Board Reporting**
- Use ZICARP_QRT_Dec2024.xlsx for regulatory filing
- Use stress testing scenarios for risk appetite
- Export charts from dashboard

### **2. Portfolio Optimization**
- Load Economic_Parameters_2024.xlsx into your ALM model
- Use regime returns for strategic asset allocation
- Adjust liability growth assumptions

### **3. Competitor Analysis**
- Share demo data with external actuaries
- Benchmark your assumptions vs. this system
- Validate your own models

### **4. Training & Demonstrations**
- Show how ZICARP calculations work
- Demonstrate regime-switching impacts
- Illustrate duration/liquidity analysis

### **5. Academic Research**
- Use real economic parameters
- Study Markov regime framework
- Implement stochastic ALM

---

## 📖 Parameter Validation Checklist

When using these parameters in your own model:

- [ ] Confirm regime definitions match your economic outlook
- [ ] Validate asset returns against recent performance
- [ ] Adjust risk factors for your portfolio composition
- [ ] Review underwriting risk by your actual experience
- [ ] Verify liability growth assumptions with claims history
- [ ] Test duration assumptions with your actual data
- [ ] Calibrate correlations to your historical data

---

## 🔒 Data Governance

**Demo Data Status:**
- ✓ Fully synthetic/anonymized
- ✓ Realistic ranges for Zimbabwe insurance
- ✓ Representative of Dec 2024 conditions
- ✓ Safe to share externally
- ✗ Not actual company data
- ✗ Not for regulatory submission

**Economic Parameters Status:**
- ✓ Based on published sources (ZICARP, IFRS 17, RBZ)
- ✓ Calibrated to public macro data
- ✓ Fully transparent & documented
- ✓ Safe to use for benchmarking
- ⚠ Subject to updates as economy changes

---

## 📞 Support & References

### Regulatory Documents Referenced:
- ZICARP Technical Specifications 1-6
- IFRS 17: Insurance Contracts
- Circular 1/2014 (RBZ): Insurance Reserves
- Circular 7/2023 (RBZ): Own Funds & MCR
- APN 401 (ASSA): South African Actuarial Standard

### Academic References:
- Hamilton, J.D. (1989): Regime-switching models
- Di Francesco & Simonella (2023): Life ALM framework
- Dissertation: Dynamic ALM for Non-Life Insurers

---

## 🚀 Getting Started

**Quick Start (5 minutes):**
1. Download all `*.xlsx` files
2. Open ZWALM_System.html in browser (local or http://localhost:8000/)
3. Drag premium + claims files onto upload area
4. View instant results in 12-section dashboard

**Deep Dive (30 minutes):**
1. Read ECONOMIC_PARAMETERS.md
2. Open Economic_Parameters_2024.xlsx
3. Study regime transition matrix & returns
4. Explore underwriting risk parameters
5. Review stress scenario assumptions

**Integration (2 hours):**
1. Extract parameters from xlsx files
2. Implement in your modeling platform
3. Validate outputs against demo
4. Adjust for your specific data

---

**Last Updated:** May 27, 2026  
**System Version:** 1.0  
**Extraction Complete:** ✓

For questions or to request additional parameter extracts, contact the development team.
