# 📘 Module 1 — Insurance Fundamentals

> Everything starts here. Understand these concepts and you'll understand **why** insurance works the way it does.

[← Back to Index](./README.md) | [Next → Types & Products](./02-insurance-types-and-products.md)

---

## 1.1 What Is Insurance?

**Insurance** is a legal contract (called a **policy**) between two parties:

| Party | Role |
|-------|------|
| **Insurer** (Insurance Company) | Promises to pay for covered losses |
| **Insured** (Policyholder) | Pays a **premium** in exchange for protection |

> 🔑 **In one line**: Insurance is the transfer of risk from an individual/business to an insurance company in exchange for payment (premium).

### The Core Equation

```
Policyholder pays PREMIUM → Insurer pays CLAIMS (if loss occurs)
```

The insurer collects premiums from **many** policyholders and uses that **pool of money** to pay the **few** who actually suffer losses. This is called **risk pooling**.

---

## 1.2 The Six Principles of Insurance

These are the foundational pillars. **Expect 3–5 questions on these in your L1 exam.**

### 1️⃣ Principle of Utmost Good Faith (*Uberrimae Fidei*)

Both parties must act honestly and disclose all material facts.

- **Policyholder** must truthfully disclose health conditions, past claims, property details, etc.
- **Insurer** must clearly explain policy terms, exclusions, and limitations.
- **Violation**: If the policyholder hides a pre-existing condition, the insurer can **void** the policy.

> 💡 **IT Context**: Application forms, health questionnaires, and disclosure screens in PAS systems enforce this principle.

---

### 2️⃣ Principle of Insurable Interest

The policyholder must have a **financial stake** in the subject of insurance — they would suffer a financial loss if the insured event occurs.

| Insurance Type | Who Has Insurable Interest? |
|---|---|
| Life Insurance | Spouse, dependents, business partner |
| Auto Insurance | Owner of the vehicle |
| Home Insurance | Homeowner or mortgage lender |
| Business Insurance | Business owner |

- **Without insurable interest** → the policy is **void** (it's considered gambling, not insurance).
- **When required**: At the **time of taking the policy** (Life) or at the **time of loss** (P&C).

---

### 3️⃣ Principle of Indemnity

The insurer will compensate the insured **only for the actual loss** — no more, no less. The goal is to restore the insured to their **pre-loss financial position**, not to make them profit.

- Applies to: **Property & Casualty** insurance
- Does NOT apply to: **Life Insurance** (because you can't put a price on a life)

**Example**: Your car worth $20,000 is totaled. The insurer pays $20,000 (minus deductible), not $30,000.

> ⚠️ **Key Term**: **Actual Cash Value (ACV)** = Replacement Cost − Depreciation

---

### 4️⃣ Principle of Subrogation

After paying a claim, the insurer **steps into the shoes of the insured** and can recover the loss from the third party who caused it.

**Example Flow**:
```
1. Driver B crashes into your car (Driver A)
2. Your insurer pays YOUR claim
3. Your insurer then sues Driver B (or Driver B's insurer) to recover the money
```

> 💡 **IT Context**: Claims systems have a "Subrogation" module to track recovery amounts from third parties.

---

### 5️⃣ Principle of Contribution

If the same risk is covered by **two or more insurers**, each insurer pays a **proportional share** of the claim.

**Example**: You have two health insurance policies. Policy A covers 60%, Policy B covers 40%. A $10,000 claim is split:
- Policy A pays: $6,000
- Policy B pays: $4,000

This prevents the insured from **profiting** by claiming the full amount from both.

---

### 6️⃣ Principle of Proximate Cause (*Causa Proxima*)

The insurer is liable only if the **nearest or dominant cause** of the loss is a covered peril.

**Example**: A fire breaks out (covered peril) → firefighters use water → water damages furniture. The **proximate cause** is fire, so the water damage is also covered.

**Counter-example**: Earthquake (excluded) → fire breaks out → damages property. If earthquake is excluded, the entire claim may be denied because earthquake is the proximate cause.

---

## 1.3 Key Insurance Terminology (Starter Pack)

| Term | Definition | Example |
|------|-----------|---------|
| **Policy** | The legal contract between insurer and insured | Auto insurance policy document |
| **Premium** | Amount paid by policyholder for coverage | $150/month for auto insurance |
| **Claim** | Formal request for payment after a loss | Filing a claim after a car accident |
| **Deductible** | Amount the insured pays out-of-pocket before insurance kicks in | $500 deductible on home insurance |
| **Coverage / Sum Insured** | Maximum amount the insurer will pay | $300,000 dwelling coverage |
| **Peril** | The cause of loss (fire, theft, flood) | Hailstorm damaging the roof |
| **Hazard** | Condition that increases the chance of a peril | Faulty wiring (increases fire risk) |
| **Exclusion** | What the policy does NOT cover | Intentional damage, war, nuclear |
| **Endorsement / Rider** | Modification or addition to the policy | Adding flood coverage as a rider |
| **Beneficiary** | Person who receives the payout (mainly Life) | Spouse named as beneficiary |
| **Underwriter** | Person who evaluates risk and decides terms | UW reviews application and approves |
| **Actuary** | Professional who uses math/statistics for pricing | Calculates premium rates using data |
| **Agent** | Sells insurance on behalf of the company | Independent agent selling multiple brands |
| **Broker** | Represents the **buyer** (not the insurer) | Helps businesses find the best coverage |
| **Adjuster** | Investigates and settles claims | Inspects damaged property after a storm |

---

## 1.4 The Insurance Value Chain

This is how insurance companies operate — understanding this helps you see where your IT systems fit.

```mermaid
graph TD
    A["🧲 Distribution & Sales"] --> B["📝 New Business & Underwriting"]
    B --> C["📄 Policy Administration"]
    C --> D["💰 Billing & Collections"]
    D --> E["🔄 Policy Servicing & Renewals"]
    E --> F["📢 Claims (FNOL → Settlement)"]
    F --> G["📊 Reinsurance"]
    G --> H["📈 Actuarial & Finance"]

    style A fill:#264653,color:#fff
    style B fill:#2a9d8f,color:#fff
    style C fill:#e9c46a,color:#000
    style D fill:#f4a261,color:#000
    style E fill:#e76f51,color:#fff
    style F fill:#d62828,color:#fff
    style G fill:#457b9d,color:#fff
    style H fill:#1d3557,color:#fff
```

| Stage | What Happens | IT Systems Involved |
|-------|-------------|---------------------|
| **Distribution** | Agents/brokers sell policies | CRM, Agent Portal, Quote Engine |
| **New Business** | Application submitted, risk evaluated | Underwriting Workbench, PAS |
| **Policy Admin** | Policy issued, stored, managed | Policy Administration System (PAS) |
| **Billing** | Premiums invoiced and collected | Billing System, Payment Gateway |
| **Servicing** | Endorsements, renewals, cancellations | PAS, Customer Portal |
| **Claims** | Losses reported, investigated, paid | Claims Management System (CMS) |
| **Reinsurance** | Insurer transfers part of risk to reinsurer | Reinsurance Accounting System |
| **Actuarial** | Pricing, reserving, financial reporting | Actuarial Models, Data Warehouse |

---

## 1.5 Types of Insurance — Overview

```mermaid
graph TD
    INS["🏛️ Insurance"] --> LIFE["💚 Life Insurance"]
    INS --> PC["🔵 Property & Casualty (P&C)"]
    INS --> HEALTH["🟠 Health Insurance"]
    INS --> SPECIALTY["🟣 Specialty Lines"]

    LIFE --> TERM["Term Life"]
    LIFE --> WHOLE["Whole Life"]
    LIFE --> UL["Universal Life"]
    LIFE --> ANNUITY["Annuities"]

    PC --> PERSONAL["Personal Lines"]
    PC --> COMMERCIAL["Commercial Lines"]

    PERSONAL --> AUTO["Auto"]
    PERSONAL --> HOME["Homeowners"]
    PERSONAL --> RENTERS["Renters"]

    COMMERCIAL --> GL["General Liability"]
    COMMERCIAL --> WC["Workers' Comp"]
    COMMERCIAL --> COMMPROP["Commercial Property"]
    COMMERCIAL --> BOP["BOP"]

    HEALTH --> INDIVIDUAL["Individual"]
    HEALTH --> GROUP["Group / Employer"]

    SPECIALTY --> MARINE["Marine"]
    SPECIALTY --> AVIATION["Aviation"]
    SPECIALTY --> CYBER["Cyber"]
    SPECIALTY --> ENS["E&S / Surplus"]

    style INS fill:#1a1a2e,color:#fff
    style LIFE fill:#16697a,color:#fff
    style PC fill:#0b4f6c,color:#fff
    style HEALTH fill:#e07a5f,color:#fff
    style SPECIALTY fill:#6c5b7b,color:#fff
```

> 📌 **For your L1 exam**: Focus heavily on **P&C** (Property & Casualty) — this is the bread and butter for clients like Liberty Mutual and The Hartford.

---

## 1.6 Risk — The Heart of Insurance

### What Is Risk?

**Risk** = Uncertainty about the occurrence of a loss.

### Types of Risk

| Type | Definition | Insurable? |
|------|-----------|-----------|
| **Pure Risk** | Only a chance of loss or no loss (no gain possible) | ✅ Yes |
| **Speculative Risk** | Chance of loss, gain, or no change | ❌ No |
| **Fundamental Risk** | Affects large groups (earthquake, war) | 🔶 Sometimes |
| **Particular Risk** | Affects individuals (car accident, theft) | ✅ Yes |

### Four Requirements for an Insurable Risk

1. **Large number of similar exposure units** — Law of Large Numbers
2. **Loss must be definite and measurable** — clear time, place, cause, and amount
3. **Loss must be fortuitous (accidental)** — not intentional
4. **Loss must not be catastrophic** — insurer must be able to predict and manage

---

## 1.7 How Insurance Companies Make Money

Insurance companies have **two revenue streams**:

```mermaid
graph LR
    A["Revenue"] --> B["📋 Underwriting Income"]
    A --> C["📈 Investment Income"]

    B --> D["Premiums Collected − Claims Paid − Operating Expenses"]
    C --> E["Returns from investing the 'float' (collected premiums)"]

    style A fill:#2d3436,color:#fff
    style B fill:#0984e3,color:#fff
    style C fill:#00b894,color:#fff
```

| Revenue Source | Description |
|---|---|
| **Underwriting Profit** | Earned Premiums − Incurred Losses − Expenses |
| **Investment Income** | Investing the premium pool ("float") in bonds, stocks, real estate |

> 🔑 **Key Ratio**: **Combined Ratio** = (Incurred Losses + Expenses) / Earned Premiums
> - Below 100% → Underwriting profit
> - Above 100% → Underwriting loss (company relies on investment income)

---

## 🧪 Quick Self-Check

1. What principle prevents an insured from profiting from a loss?
2. Name the 6 principles of insurance.
3. What is the difference between a peril and a hazard?
4. What does ACV stand for, and how is it calculated?
5. What is the "combined ratio" and what does it tell you?

<details>
<summary><b>Answers</b></summary>

1. **Principle of Indemnity**
2. Utmost Good Faith, Insurable Interest, Indemnity, Subrogation, Contribution, Proximate Cause
3. **Peril** = cause of loss (fire, theft); **Hazard** = condition that increases chance of a peril (faulty wiring)
4. **Actual Cash Value** = Replacement Cost − Depreciation
5. Combined Ratio = (Losses + Expenses) / Premiums. Below 100% = profit. Above 100% = loss.

</details>

---

[← Back to Index](./README.md) | [Next → Types & Products](./02-insurance-types-and-products.md)
