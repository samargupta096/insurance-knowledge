# 📕 Module 4 — Underwriting & Rating

> Underwriting is where the insurer decides **who** to insure, **what** to cover, and **how much** to charge.

[← Back to Index](./README.md) | [← Prev: Policy Lifecycle](./03-policy-lifecycle.md) | [Next → Claims](./05-claims-management.md)

---

## 4.1 What Is Underwriting?

**Underwriting** is the process of evaluating risk to determine:
1. Whether to **accept** or **decline** the applicant
2. The **terms and conditions** of coverage
3. The **premium** to charge

> 🔑 **The underwriter's job**: Balance risk selection to build a **profitable book of business** while remaining competitive.

---

## 4.2 The Underwriting Process

```mermaid
graph TD
    A["📋 Application Received"] --> B["🔍 Information Gathering"]
    B --> C["⚖️ Risk Assessment"]
    C --> D["📊 Risk Classification"]
    D --> E["💵 Rating / Premium Calc"]
    E --> F{"Decision"}
    F -->|Accept| G["✅ Policy Issued"]
    F -->|Modify| H["📝 Counter-offer"]
    F -->|Refer| I["👔 Senior UW Review"]
    F -->|Decline| J["❌ Application Rejected"]

    style A fill:#264653,color:#fff
    style F fill:#e76f51,color:#fff
    style G fill:#2a9d8f,color:#fff
    style J fill:#d62828,color:#fff
```

---

## 4.3 Information Sources Used by Underwriters

| Source | What It Provides | Used For |
|--------|-----------------|----------|
| **Application Form** | Self-reported data from the applicant | All lines |
| **CLUE Report** | Comprehensive Loss Underwriting Exchange — 7-year claims history | Auto, Home |
| **MVR (Motor Vehicle Report)** | Driving record, violations, accidents | Auto |
| **Credit Score / Insurance Score** | Financial responsibility indicator | Auto, Home |
| **Inspection Reports** | Physical condition of property | Home, Commercial |
| **Medical Records / MIB** | Health history (MIB = Medical Information Bureau) | Life, Health |
| **Financial Statements** | Business revenue, assets, liabilities | Commercial |
| **Loss Runs** | Prior claims history from previous insurers | All lines |
| **Third-party Data** | IoT/telematics, satellite imagery, social data | Emerging |

---

## 4.4 Risk Classification

Underwriters classify applicants into risk categories that determine terms and pricing.

### Personal Auto Risk Classes

| Class | Description | Premium Impact |
|-------|-------------|----------------|
| **Preferred** | Clean driving record, excellent credit, low risk | Lowest premium |
| **Standard** | Average risk profile | Moderate premium |
| **Non-Standard** | Poor driving record, young drivers, lapses | High premium |
| **High Risk / Assigned Risk** | DUI/DWI, multiple accidents — may go to state pool | Highest premium |

### Life Insurance Risk Classes

| Class | Description |
|-------|-------------|
| **Preferred Plus / Super Preferred** | Excellent health, no tobacco, family history clean |
| **Preferred** | Very good health, minor issues |
| **Standard** | Average health and mortality risk |
| **Substandard / Rated** | Higher risk — premium loaded (table ratings) |
| **Declined** | Uninsurable at any price |

---

## 4.5 Rating — How Premium Is Calculated

**Rating** is the mathematical process of converting risk factors into a dollar premium.

### The Rating Formula (Simplified)

```
Premium = Base Rate × Rating Factors × Exposure Units − Discounts + Fees/Taxes
```

### Key Rating Components

| Component | Description | Example |
|-----------|-------------|---------|
| **Base Rate** | Starting rate for the coverage | $500 base rate for auto liability |
| **Rating Factors** | Multipliers based on risk characteristics | Age factor: 1.5× for drivers under 25 |
| **Exposure Units** | Measure of risk quantity | Number of cars, square footage, revenue |
| **Discounts** | Reductions for favorable characteristics | Multi-policy discount, good driver |
| **Surcharges** | Increases for unfavorable characteristics | At-fault accident surcharge |
| **Taxes & Fees** | State-mandated charges | State premium tax (typically 2–4%) |

### Common Rating Factors by LOB

**Personal Auto**:
| Factor | Why It Matters |
|--------|---------------|
| Age & Gender | Younger/older drivers = higher risk |
| Driving History | Accidents, tickets increase risk |
| Vehicle Type | Sports cars vs. sedans vs. SUVs |
| Location (ZIP code) | Urban = more accidents than rural |
| Annual Mileage | More miles = more exposure |
| Credit/Insurance Score | Correlates with claim frequency |
| Coverage & Deductible | Higher limits = higher premium; higher deductible = lower premium |

**Homeowners**:
| Factor | Why It Matters |
|--------|---------------|
| Location | Proximity to fire station, flood zone, hurricane belt |
| Construction Type | Frame vs. masonry (fire resistance) |
| Age of Home | Older homes = more risk (wiring, plumbing) |
| Replacement Cost | More to replace = higher premium |
| Roof Type/Age | Old roof = higher claim likelihood |
| Claims History | Prior claims increase premium |
| Protective Devices | Alarm, sprinkler, deadbolts → discounts |

---

## 4.6 Underwriting Rules & Authority Levels

| Level | Authority | Handles |
|-------|-----------|---------|
| **Automated / Rules Engine** | System decision | Standard risks within clear guidelines |
| **Junior Underwriter** | Up to $X limit | Simple applications, minor exceptions |
| **Senior Underwriter** | Higher limit | Complex risks, larger exposures |
| **Underwriting Manager** | Top authority | Exceptions to guidelines, very large risks |
| **Referral** | Committee/Head Office | Catastrophe-exposed, novel risks |

> 💡 **IT Context**: Underwriting Workbenches use **business rules engines** (e.g., Drools, Guidewire rules) to auto-approve standard risks and flag exceptions for human review.

---

## 4.7 Key Underwriting Concepts

| Concept | Definition |
|---------|-----------|
| **Adverse Selection** | Tendency of higher-risk individuals to seek more insurance — UW guards against this |
| **Moral Hazard** | Dishonesty or character issues that increase risk (e.g., intentional arson) |
| **Morale Hazard** | Carelessness due to having insurance (e.g., not locking doors because "I'm insured") |
| **Loss Ratio** | Incurred Losses / Earned Premiums — measures underwriting profitability |
| **Appetite** | Types of risks an insurer is **willing** to write |
| **Capacity** | Amount of risk an insurer **can** absorb |
| **Retention** | Amount of risk the insurer keeps (vs. ceding to reinsurer) |
| **Rate Adequacy** | Whether premiums are sufficient to cover losses + expenses |
| **Experience Modification (Mod)** | Workers' Comp adjustment based on employer's loss history |

---

## 4.8 Modern Underwriting — Technology Trends

| Technology | Application in Underwriting |
|---|---|
| **Automated Underwriting** | Rules-based auto-decision for standard risks |
| **Predictive Analytics** | ML models predicting loss likelihood |
| **Telematics (Usage-Based)** | Driving data from OBD devices → personalized auto pricing |
| **Aerial/Satellite Imagery** | Roof condition assessment without physical inspection |
| **IoT Sensors** | Water leak detectors, smoke sensors for home insurance |
| **Natural Language Processing** | Reading and extracting data from submission documents |
| **Continuous Underwriting** | Ongoing risk monitoring vs. point-in-time assessment |

---

## 4.9 Reinsurance — Insuring the Insurer

**Reinsurance** = an insurance company buying insurance for itself to manage catastrophic exposure.

```mermaid
graph LR
    A["Policyholder"] -->|Premium| B["Primary Insurer<br>(Ceding Company)"]
    B -->|Cedes Part of Risk| C["Reinsurer"]
    C -->|Pays Share of Claims| B

    style A fill:#264653,color:#fff
    style B fill:#2a9d8f,color:#fff
    style C fill:#e76f51,color:#fff
```

| Type | How It Works |
|------|-------------|
| **Treaty Reinsurance** | Automatic — all policies in a class are reinsured |
| **Facultative Reinsurance** | Individual — each risk negotiated separately |
| **Quota Share** | Reinsurer takes a fixed % of every policy (e.g., 30%) |
| **Excess of Loss** | Reinsurer pays only when losses exceed a threshold |

> 📌 Major reinsurers: **Munich Re**, **Swiss Re**, **Berkshire Hathaway Re**, **Lloyd's of London**

---

## 🧪 Quick Self-Check

1. What is the CLUE report used for?
2. Name the risk classes in personal auto underwriting.
3. What is the difference between Moral Hazard and Morale Hazard?
4. What is the basic rating formula?
5. What is adverse selection and how do underwriters prevent it?

<details>
<summary><b>Answers</b></summary>

1. **CLUE** (Comprehensive Loss Underwriting Exchange) — provides 7-year claims history for auto and homeowners
2. Preferred, Standard, Non-Standard, High Risk / Assigned Risk
3. **Moral Hazard** = intentional dishonesty (arson for insurance money). **Morale Hazard** = carelessness because of insurance (not locking doors).
4. Premium = Base Rate × Rating Factors × Exposure Units − Discounts + Fees/Taxes
5. Higher-risk people seek more insurance. Underwriters prevent it through proper risk assessment, screening, and pricing.

</details>

---

[← Back to Index](./README.md) | [← Prev: Policy Lifecycle](./03-policy-lifecycle.md) | [Next → Claims](./05-claims-management.md)
