# 📗 Module 2 — Insurance Types & Products

> Know your LOBs (Lines of Business). This is what your clients **sell** — and what your IT systems **manage**.

[← Back to Index](./README.md) | [← Prev: Fundamentals](./01-insurance-fundamentals.md) | [Next → Policy Lifecycle](./03-policy-lifecycle.md)

---

## 2.1 The Two Worlds of Insurance

```mermaid
graph TD
    A["🏛️ Insurance Industry"] --> B["🔵 General Insurance (Non-Life)"]
    A --> C["💚 Life Insurance"]

    B --> D["Property & Casualty (P&C)"]
    B --> E["Health Insurance"]

    D --> F["Personal Lines"]
    D --> G["Commercial Lines"]
    D --> H["Specialty Lines"]

    C --> I["Term Life"]
    C --> J["Permanent Life"]
    C --> K["Annuities"]

    style A fill:#1a1a2e,color:#fff
    style B fill:#0b4f6c,color:#fff
    style C fill:#16697a,color:#fff
```

> 📌 **Liberty Mutual** and **The Hartford** are primarily **P&C carriers**, but The Hartford also has strong **Group Benefits** (disability, life).

---

## 2.2 Property & Casualty (P&C) Insurance — The Big One

P&C is the **largest segment** of the US insurance market and the most relevant for your projects.

### What Does P&C Cover?

| Component | What It Protects Against |
|-----------|--------------------------|
| **Property** | Physical damage to tangible assets (buildings, cars, equipment) |
| **Casualty (Liability)** | Legal liability — injury or damage you cause to others |

---

### 2.2.1 Personal Lines

Products sold to **individuals and families**.

#### 🚗 Auto Insurance (Personal)

The #1 personal line product in the US. **Mandatory in most states.**

| Coverage Type | What It Covers |
|---|---|
| **Bodily Injury Liability** | Injuries YOU cause to others |
| **Property Damage Liability** | Damage YOU cause to others' property |
| **Collision** | Damage to YOUR car from a collision |
| **Comprehensive** | Damage to YOUR car from non-collision (theft, hail, flood) |
| **Uninsured/Underinsured Motorist (UM/UIM)** | Injuries caused by a driver with no/insufficient insurance |
| **Medical Payments (MedPay)** | Medical bills for you/passengers, regardless of fault |
| **Personal Injury Protection (PIP)** | Medical expenses + lost wages (in no-fault states) |

> 💡 **Exam Tip**: Know the difference between **Collision** vs. **Comprehensive** and **Liability** vs. **First-party** coverage.

#### 🏠 Homeowners Insurance (HO Policies)

Protects your home, personal property, and provides liability coverage.

| HO Form | Name | Description |
|---------|------|-------------|
| **HO-1** | Basic Form | Named perils only (very limited) |
| **HO-2** | Broad Form | More perils covered |
| **HO-3** | Special Form | **Most common** — open perils for dwelling, named perils for contents |
| **HO-4** | Renters | Personal property + liability (no dwelling) |
| **HO-5** | Comprehensive | Open perils for both dwelling AND contents — premium policy |
| **HO-6** | Condo | For condo owners — interior + personal property |
| **HO-8** | Modified | For older homes — pays ACV instead of replacement cost |

**Coverage Parts of a Homeowners Policy**:

| Coverage | What It Covers |
|----------|----------------|
| **Coverage A — Dwelling** | The house structure itself |
| **Coverage B — Other Structures** | Detached garage, fence, shed |
| **Coverage C — Personal Property** | Furniture, electronics, clothing |
| **Coverage D — Loss of Use** | Living expenses if home is uninhabitable |
| **Coverage E — Personal Liability** | Lawsuits from injuries on your property |
| **Coverage F — Medical Payments** | Medical costs for guests injured on your property |

---

### 2.2.2 Commercial Lines

Products sold to **businesses and organizations**.

| Product | What It Covers |
|---------|----------------|
| **Commercial Property** | Buildings, equipment, inventory from fire, theft, etc. |
| **Commercial General Liability (CGL)** | Third-party bodily injury and property damage claims |
| **Workers' Compensation (WC)** | Employee injuries/illnesses on the job — **mandatory in most states** |
| **Commercial Auto** | Business-owned vehicles |
| **Business Owner's Policy (BOP)** | Bundled: property + liability + business interruption (for small businesses) |
| **Professional Liability (E&O)** | Errors & Omissions — for professional services |
| **Directors & Officers (D&O)** | Protects company directors from personal liability |
| **Employment Practices Liability (EPLI)** | Wrongful termination, harassment, discrimination claims |
| **Umbrella / Excess Liability** | Additional coverage beyond other policy limits |
| **Cyber Liability** | Data breaches, ransomware, cyber attacks |
| **Business Interruption** | Lost income when business operations are disrupted |
| **Inland Marine** | Goods in transit, contractor's equipment |
| **Surety Bonds** | Guarantees a contractor will complete a project |

> 📌 **Liberty Mutual** is a **top 5** US commercial lines insurer, especially in **Workers' Comp** and **Commercial Auto**.

---

### 2.2.3 Specialty Lines

Products for unusual or complex risks that standard carriers may not cover.

| Line | Description |
|------|-------------|
| **Marine Insurance** | Cargo, hull (ships), marine liability |
| **Aviation Insurance** | Aircraft hull and liability |
| **Excess & Surplus (E&S)** | High-risk or non-standard risks (things admitted carriers won't touch) |
| **Professional Liability** | Malpractice, E&O for professionals |
| **Environmental Liability** | Pollution cleanup and related claims |
| **Political Risk** | Expropriation, political violence in foreign countries |

> 📌 **Liberty Mutual** owns **Ironshore**, a major E&S and specialty insurer.

---

## 2.3 Life Insurance

### How It's Different from P&C

| Aspect | P&C Insurance | Life Insurance |
|---|---|---|
| **What's insured** | Property and liability | Human life |
| **Indemnity applies?** | Yes — restores to pre-loss state | No — death benefit is fixed |
| **Duration** | Typically 6 or 12 months | Years to lifetime |
| **Payout** | Based on actual loss | Fixed sum or annuity |

### Types of Life Insurance

```mermaid
graph TD
    LIFE["💚 Life Insurance"] --> TEMP["⏳ Temporary"]
    LIFE --> PERM["♾️ Permanent"]
    LIFE --> HYBRID["🔄 Hybrid"]

    TEMP --> TERM["Term Life"]
    PERM --> WHOLE["Whole Life"]
    PERM --> UL["Universal Life"]
    PERM --> VUL["Variable Universal Life"]
    HYBRID --> ANNUITY["Annuities"]

    style LIFE fill:#16697a,color:#fff
    style TEMP fill:#e07a5f,color:#fff
    style PERM fill:#3d405b,color:#fff
    style HYBRID fill:#81b29a,color:#fff
```

| Type | Duration | Cash Value? | Premium | Best For |
|------|----------|-------------|---------|----------|
| **Term Life** | Fixed period (10/20/30 yrs) | ❌ No | Lowest | Young families, mortgage protection |
| **Whole Life** | Lifetime | ✅ Yes (guaranteed) | Highest | Estate planning, lifelong coverage |
| **Universal Life** | Lifetime (flexible) | ✅ Yes (varies) | Flexible | Flexibility in premium/benefit |
| **Variable Universal Life** | Lifetime | ✅ Yes (market-linked) | Flexible | Investment-savvy buyers |
| **Annuities** | Accumulation + payout | ✅ Yes | Lump sum or periodic | Retirement income |

### Key Life Insurance Terms

| Term | Meaning |
|------|---------|
| **Death Benefit** | Amount paid to beneficiary upon insured's death |
| **Cash Value** | Savings component in permanent policies — grows tax-deferred |
| **Surrender Value** | Cash value minus surrender charges if policy is cancelled |
| **Grace Period** | Time after premium due date where policy is still active (usually 30 days) |
| **Contestability Period** | First 2 years — insurer can investigate and void for misrepresentation |
| **Accelerated Death Benefit** | Partial early payout if insured is terminally ill |

---

## 2.4 Health Insurance

| Type | Description |
|------|-------------|
| **Individual Health** | Purchased by individuals on exchanges (ACA/Obamacare) |
| **Group Health** | Employer-sponsored — most common in the US |
| **Medicare** | Federal program for 65+ and disabled |
| **Medicaid** | State + Federal program for low-income individuals |
| **Supplemental / Gap** | Covers what primary insurance doesn't (dental, vision) |

> 📌 **The Hartford** offers **Group Benefits** including group disability and group life — not traditional health insurance.

---

## 2.5 Personal Lines vs. Commercial Lines — Summary

| Dimension | Personal Lines | Commercial Lines |
|-----------|---------------|-----------------|
| **Customer** | Individuals / Households | Businesses / Organizations |
| **Products** | Auto, Home, Renters | CGL, WC, Commercial Property, BOP |
| **Policy Complexity** | Simpler, standardized | Complex, customized |
| **Regulation** | Heavy (consumer protection) | Moderate (rate flexibility) |
| **Premiums** | Lower per policy | Much higher per policy |
| **Claims Volume** | High volume, lower severity | Lower volume, higher severity |
| **Distribution** | Direct, agents, online | Brokers, agents, wholesalers |

---

## 2.6 Insurance Products by Your Clients

### Liberty Mutual

| Segment | Key Products |
|---------|-------------|
| **US Retail Markets** | Personal auto, homeowners, life, annuity (also via Safeco brand) |
| **Global Risk Solutions** | Commercial multi-peril, WC, commercial auto, general liability, specialty |
| **Ironshore (Specialty)** | E&S, professional liability, crisis management |

### The Hartford

| Segment | Key Products |
|---------|-------------|
| **Small Commercial** | BOP, GL, WC, commercial auto |
| **Middle & Large Commercial** | Commercial property, umbrella, specialty casualty |
| **Personal Lines** | Auto, home (via AARP partnership) |
| **Group Benefits** | Group disability, group life, paid family leave |

---

## 🧪 Quick Self-Check

1. What is the most common homeowners policy form?
2. What does BOP stand for, and who buys it?
3. Name 3 coverages in a personal auto policy.
4. What is the key difference between Term Life and Whole Life?
5. Which Liberty Mutual subsidiary handles E&S business?

<details>
<summary><b>Answers</b></summary>

1. **HO-3** (Special Form)
2. **Business Owner's Policy** — purchased by small businesses; bundles property + liability + business interruption
3. Bodily Injury Liability, Collision, Comprehensive (any 3 of the listed coverages)
4. Term Life covers a fixed period and has no cash value; Whole Life covers lifetime and builds cash value
5. **Ironshore**

</details>

---

[← Back to Index](./README.md) | [← Prev: Fundamentals](./01-insurance-fundamentals.md) | [Next → Policy Lifecycle](./03-policy-lifecycle.md)
