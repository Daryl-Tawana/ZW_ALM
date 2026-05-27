# Economic Parameters & Assumptions Used in ZW-ALM System

**Document Date:** May 27, 2026  
**System Version:** ZWALM 1.0  
**Data Extraction Source:** alm_engine.js + ZWALM_System.html

---

## 1. Regime-Switching Model Parameters

### Markov 3-State Framework

The system uses a **Hamilton (1989) Markov regime-switching model** with 3 economic states:

| Regime | Description | Characteristics |
|--------|-------------|------------------|
| **R1: Stable** | Normal economic conditions | Low volatility, positive returns, low inflation |
| **R2: Volatile** | Elevated uncertainty | Moderate volatility, moderate returns, higher inflation |
| **R3: Crisis** | Economic distress | High volatility, negative returns, severe inflation |

**Source:** Calibrated on RBZ (Reserve Bank of Zimbabwe) macro data 2017–2024

---

### Transition Matrix (Annual)

**Current Status (Dec 31, 2024):** R2 Volatile dominates (61% probability)

```
Transition Probabilities (from Row → to Column):

                    To:       R1(Stable)  R2(Volatile)  R3(Crisis)
From:  R1(Stable)           72%         22%          6%
       R2(Volatile)          18%         64%          18%
       R3(Crisis)            8%          35%          57%
```

**Interpretation:**
- **R1 stability:** 72% chance to remain stable; 22% slip to volatile; 6% risk of crisis
- **R2 persistence:** 64% chance to stay volatile; 18% improve to stable; 18% deteriorate to crisis
- **R3 gravity:** 57% chance to remain in crisis; 35% escape to volatile; 8% jump to stable

---

### Current Regime Probabilities (Snapshot)

| Regime | Probability | Percentage |
|--------|-------------|-----------|
| R1: Stable | 0.22 | 22% |
| R2: Volatile | 0.61 | 61% |
| R3: Crisis | 0.17 | 17% |

---

## 2. Asset Returns by Regime (Annualized %)

Returns vary significantly across regimes, reflecting economic conditions.

| Asset Class | R1: Stable | R2: Volatile | R3: Crisis |
|-------------|-----------|-------------|-----------|
| **Property** | 12.4% | 6.8% | -15.2% |
| **Equities** | 18.6% | 9.4% | -28.4% |
| **Bonds** | 9.5% | 12.1% | 8.6% |
| **Money Market** | 8.2% | 11.6% | 14.8% |
| **Gold** | 6.1% | 14.3% | 22.7% |
| **Other** | 3.0% | 3.0% | 2.0% |

**Key Observations:**
- **Equities & Property** deteriorate sharply in crisis (negative returns)
- **Bonds & Money Market** provide stability (positive in all regimes)
- **Gold** acts as hedge (best returns in crisis: +22.7%)
- **Correlations** mean diversification is critical in downturns

---

## 3. Asset Volatility by Regime (Annualized %)

Volatility increases dramatically in crisis scenarios.

| Asset Class | R1: Stable | R2: Volatile | R3: Crisis |
|-------------|-----------|-------------|-----------|
| **Property** | 8% | 12% | 25% |
| **Equities** | 15% | 22% | 40% |
| **Bonds** | 4% | 6% | 9% |
| **Money Market** | 2% | 3% | 5% |
| **Gold** | 10% | 14% | 18% |
| **Other** | 3% | 5% | 8% |

**Volatility Multiplier:** Crisis-to-Stable ratio
- Equities: 2.67× (40% ÷ 15%)
- Property: 3.13× (25% ÷ 8%)
- Bonds: 2.25× (9% ÷ 4%)

---

## 4. Market Risk Capital Charges (ZICARP TS-6)

### Individual Risk Shocks

| Risk Component | Shock Factor | Description |
|----------------|-------------|-------------|
| Listed Equities | 32% | Zimbabwe-quoted equities NAV decline |
| Unlisted Equities | 45% | Private/unlisted equity holdings |
| Foreign Equities | 32% | Foreign exchange equity exposure |
| Investment Property | 25% | Real estate NAV shock |
| **Notes** | |  Sympathy adjustment available (+/- factor) |

### Market Risk Correlation Matrix (5×5)

Used to aggregate risk components into aggregated BSCR (Basic SCR):

```
              Equity  Property  Counterparty  Currency  Concentration
Equity        1.0     0.75      0.75          0.5       0.5
Property      0.75    1.0       0.5           0.5       0.5
Counterparty  0.75    0.5       1.0           0.5       0.5
Currency      0.5     0.5       0.5           1.0       0.5
Concentration 0.5     0.5       0.5           0.5       1.0
```

**Key Correlations:**
- Equity ↔ Property: 0.75 (strong co-movement)
- Equity ↔ Counterparty: 0.75 (credit stress linked to market stress)
- All others relatively independent (0.5 or less)

---

## 5. Non-Life Underwriting Risk Parameters

### Premium & Reserve Risk by Class

| Insurance Class | Premium σ | Reserve σ | Description |
|-----------------|-----------|-----------|-------------|
| Farming | 17% | 8% | Weather, crop yield volatility |
| Engineering | 17% | 11% | Project delivery, defects |
| Liability | 15% | 9% | Long-tail claims uncertainty |
| Motor | 10% | 9% | Frequent, predictable claims |
| Accident | 14% | 10% | Personal injury, medical inflation |
| Fire/Property | 10% | 10% | Catastrophe exposure |
| Other | 15% | 11% | Miscellaneous |

**Formula:** NL Risk = √(σ²_prem·V²_prem + σ²_res·V²_res + 2·ρ·σ_prem·σ_res·V_prem·V_res) + Catastrophe

Where ρ(Premium, Reserve) = 0.25 (low correlation assumed)

### Risk Adjustment Factors

| Class | RA Factor | Application |
|-------|-----------|-------------|
| Motor | 10% | Applied to IBNR + OCR |
| Liability | 20% | Higher long-tail risk |
| Other | 15% | Default factor |

**Formula:** RA = RA_factor × (IBNR + OCR)

---

## 6. Operational Risk

### Calculation

**OpRisk = max(3% × BSCR, 3% × NEP)**

- **BSCR:** Basic SCR (market + non-life underwriting risk)
- **NEP:** Net Earned Premium (annual written premium less reinsurance)
- **Floor:** 3% minimum of either component

**Source:** ZICARP Technical Specification 6

---

## 7. Technical Provisions Parameters (IFRS 17 / ZICARP)

### IBNR Methodology

| Parameter | Value | Description |
|-----------|-------|-------------|
| IBNR Rate | 5.0% | % of Net Written Premium |
| Calculation | `IBNR = NWP × 5%` | Percentage method (not triangle-based) |
| Source | Circular 1/2014, APN 401 | Zimbabwe actuarial standard |

### Unearned Premium Reserve (UPR)

| Parameter | Value | Description |
|-----------|-------|-------------|
| Method | 365th method | Daily accrual basis |
| Formula | `UPR = GWP × (unexpired_days / total_policy_days)` | Precise proportional method |
| Application | By policy | Can be aggregated by class |

### Loss Component (Onerous Contracts)

| Parameter | Value | Description |
|-----------|-------|-------------|
| Trigger | Combined Ratio > 1.0 | Underwriting loss exists |
| Formula | `LossComp = Gross_UPR × (CR − 1)` | Provision for onerous policies |
| Applies to | Individual classes | Calculated per LOB |

---

## 8. Counterparty & Concentration Risk

### Counterparty Default Risk

**Category 1 (Reinsurance, Rated):**
- Charge = ∑(Exposure × LGD × PD)
- LGD (Loss Given Default) = typically 1.0 (full loss)
- PD (Probability of Default) = by counterparty rating

**Category 2 (Receivables):**
- Settlement delays apply haircuts:
  - ≤60 days: 15% haircut
  - ≤90 days: 40% haircut
  - >90 days: 90% haircut

### Concentration Risk

**Herfindahl-based** approach:

Charge = ∑ max(0, (RAE_i / A − CT_i)²) × LGD × correlation

- **RAE:** Risk-adjusted exposure
- **A:** Total assets
- **CT:** Counterparty threshold (1.5% default)
- **LGD:** Loss given default (35% standard)

---

## 9. Duration & Liquidity Parameters

### Duration Gap Analysis

| Parameter | Value | Description |
|-----------|-------|-------------|
| Asset Duration | 9.5 years | Weighted avg (property-heavy portfolio) |
| Liability Duration | 0.8 years | Short-tail non-life typical |
| Interest Rate Sensitivity | -1% × Gap | Basis points per 1% yield shift |

**Formula:** Duration Gap = D_A − (L/A) × D_L

---

### Liquidity Coverage Ratio (LCR) Haircuts

| Asset Type | Haircut | Interpretation |
|-----------|---------|-----------------|
| Cash | 100% | Fully liquid |
| Money Market | 95% | 95% liquid (1-week haircut) |
| Gold | 85% | Relatively liquid commodities |
| Equities | 80% | Listed, but volatile |
| Bonds | 90% | Liquid government/AAA bonds |
| Property | 5% | Highly illiquid real estate |
| Receivables | 50% | Collection uncertainty |

**Formula:** LCR = ∑(Haircut_i × Asset_i) / Short_Term_Liabilities

**Target:** LCR ≥ 1.0 (100% coverage)

---

## 10. Liability Growth Assumptions (Stochastic Projections)

Used in Monte Carlo surplus simulations:

| Regime | Annual Growth | Justification |
|--------|--------------|-----------------|
| R1: Stable | 5.0% | Normal inflation + claim frequency |
| R2: Volatile | 10.0% | Elevated claims due to economic stress |
| R3: Crisis | 20.0% | Severe inflation + catastrophic claims |

**Formula in MC:** L(t+1) = L(t) × (1 + growth_rate + noise)

---

## 11. Stress Testing Scenarios

### ZICARP Mandatory Scenarios

| Scenario | Own Funds Adjustment | Description |
|----------|-------------------|-------------|
| Baseline | ±0% | Current position |
| Scenario 1 | −25% | Adverse shock to capital |
| Scenario 2 | +25% | Favorable assumption change |

**Reporting:** SCR Cover and MCR Cover ratios for each scenario

---

### ALM Regime-Based Stress Scenarios

| Scenario | Asset Impact | Liability Impact | Interpretation |
|----------|-------------|-----------------|-----------------|
| Property −30% | −7.4% of assets (property-weighted) | +0.5% | Real estate collapse |
| Property −15% | −3.7% | +0.3% | Moderate correction |
| Inflation +50% | −0.3% | +10% | Cost-push inflation |
| FX Devaluation −40% | −1.1% | +4% | ZWG/USD shock |
| Catastrophic Claims +200% | 0% | +5% | Major insured loss |
| Full Crisis (R3) | −24% | +8% | Complete regime shift |

---

## 12. Reinsurance Adequacy Metrics

### Recovery Ratios

| Metric | Target | Interpretation |
|--------|--------|-----------------|
| Recovery Ratio | >15% | Efficient reinsurance program |
| | 5−15% | Moderate efficiency |
| | 1−5% | Under-review threshold |
| | <1% | Renegotiation required |

**Formula:** Recovery Ratio = Recoveries / Reinsurance_Ceded

---

## 13. Monte Carlo Simulation Parameters

| Parameter | Value | Purpose |
|-----------|-------|---------|
| Simulation Paths | 500 (default) | Sample stochastic outcomes |
| Time Horizon | 5 years | Medium-term projections |
| Percentiles Reported | 5%, 25%, 75%, 95% | Confidence interval estimates |
| Random Numbers | Box-Muller transform | Gaussian normal sampling |
| Regime Transitions | Markov PI matrix | Stochastic regime evolution |

**Output:** Surplus distribution at each annual timestep (median, quantiles, expected value)

---

## 14. Model Calibration Sources

| Reference | Context | Application |
|-----------|---------|-------------|
| Hamilton (1989) | Regime-switching econometrics | Transition matrix framework |
| ZICARP TS-1 to TS-6 | Zimbabwe insurance regulation | SCR, MCR, technical provisions |
| Circular 1/2014 | RBZ insurance regulation | IBNR percentage, reserving |
| APN 401 (ASSA) | South African actuarial standard | Reserve best-practice |
| IFRS 17 | International accounting standard | Technical provision measurement |
| Circular 7/2023 | RBZ solvency requirements | Own funds, admissibility |
| Dissertation (Tawana) | Academic research | ALM stochastic framework, calibrations |
| Di Francesco & Simonella (2023) | Life ALM research | Surplus variance model |
| RBZ Macro Data (2017–2024) | Central bank statistics | Regime persistence, economic parameters |
| World Bank Zimbabwe Reports | Macro outlook | Calibration validation |

---

## 15. Key Formula References

### SCR Aggregation (ZICARP)

```
BSCR = √(C_mkt² + C_nl² + 2×0.25×C_mkt×C_nl)

Where:
  C_mkt = Market Risk charge (equity, property, currency, counterparty, concentration)
  C_nl  = Non-Life Underwriting Risk charge
  0.25  = Correlation between market and underwriting risks

SCR = BSCR + OpRisk
```

### Technical Provisions (IFRS 17)

```
TP = LIC + LRC

Where:
  LIC = OCR + IBNR + RA
  LRC = UPR − IACF + LossComponent
  RA  = Risk Adjustment (VaR 99.5% approach)
  IACF = Insurance Acquisition Cash Flow
```

### Own Funds Tiering (ZICARP)

```
Tier 1 = Share Capital + Retained Earnings + Recon Reserves
```

---

## 16. Data Extract File

**Generated:** May 27, 2026

This document complements:
- `Economic_Parameters_2024.xlsx` — Structured parameters by sheet
- `Premium_Data_2024.xlsx` — Demo insurance data
- `Claims_Paid_2024.xlsx` — Historical claims
- `Outstanding_Claims.xlsx` — Reserves analysis
- `ZICARP_QRT_Dec2024.xlsx` — Balance sheet format

---

## Disclaimer

This extract represents **technical assumptions** used in the ZW-ALM platform as of the system build date. Parameters are:

- Based on academic research and regulatory frameworks
- Calibrated to historical Zimbabwe economic data (2017–2024)
- Subject to update as economic conditions evolve
- **Not regulatory guidance** — Always validate with ZICARP and RBZ

For production use, engage actuarial expertise to validate and adjust assumptions for your specific company data and risk profile.

