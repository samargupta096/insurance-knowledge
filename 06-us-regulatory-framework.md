# 📓 Module 6 — US Insurance Regulatory Framework

> Insurance in the US is **regulated at the state level**, not federal. This makes it unique compared to almost every other country.

[← Back to Index](./README.md) | [← Prev: Claims](./05-claims-management.md) | [Next → Client Insights](./07-client-insights.md)

---

## 6.1 State-Based Regulation — The Foundation

Unlike banking (regulated by the Fed), insurance in the US is regulated by **each state individually**.

```mermaid
graph TD
    FEDERAL["🏛️ Federal Government"] -.->|Limited role| REG["Insurance Regulation"]
    STATE["🗳️ State Governments"] -->|Primary authority| REG

    REG --> DOI["Department of Insurance (DOI)"]
    REG --> COMM["Insurance Commissioner"]
    REG --> NAIC["NAIC (Coordination)"]

    DOI --> LIC["Licensing"]
    DOI --> RATES["Rate Approval"]
    DOI --> SOLV["Solvency Monitoring"]
    DOI --> CONS["Consumer Protection"]
    DOI --> MKT["Market Conduct"]

    style FEDERAL fill:#6d6875,color:#fff
    style STATE fill:#264653,color:#fff
    style NAIC fill:#2a9d8f,color:#fff
    style DOI fill:#e76f51,color:#fff
```

> 🔑 **McCarran-Ferguson Act (1945)**: Federal law that **affirms** state authority to regulate insurance. States have primary regulatory power.

---

## 6.2 Key Regulatory Bodies

### State Department of Insurance (DOI)

Each state has a **DOI** headed by an **Insurance Commissioner** (elected or appointed).

| Function | What the DOI Does |
|----------|-------------------|
| **Licensing** | Licenses insurers, agents, brokers, adjusters |
| **Rate Regulation** | Reviews and approves/rejects rate changes |
| **Solvency Oversight** | Monitors financial health of insurers |
| **Market Conduct** | Examines insurer business practices |
| **Consumer Protection** | Handles complaints, enforces fair treatment |
| **Form Approval** | Reviews and approves policy forms |

### NAIC — National Association of Insurance Commissioners

| Aspect | Detail |
|--------|--------|
| **What** | Voluntary organization of all state insurance commissioners |
| **Founded** | 1871 |
| **Members** | 50 states + DC + 5 US territories |
| **Role** | Coordination, model laws, best practices, data collection |
| **Authority** | Advisory only — states decide whether to adopt NAIC models |

**Key NAIC Tools & Databases**:
| Tool | Purpose |
|------|---------|
| **Model Laws** | Template legislation states can adopt |
| **IRIS (Insurance Regulatory Information System)** | Financial ratios to flag troubled insurers |
| **Annual Statement (Statutory Filing)** | Standardized financial reporting format |
| **SERFF** | System for Electronic Rate and Form Filing |
| **Unifrom Certificate of Authority App (UCAA)** | Standardized application for insurer licensing |

---

## 6.3 Types of Rate Regulation

Different states use different approaches to regulating rates:

| Approach | How It Works | States |
|----------|-------------|--------|
| **Prior Approval** | Rates must be approved by DOI before use | Most common — NY, FL, CA |
| **File and Use** | File rates with DOI, can use immediately | Several states |
| **Use and File** | Use rates first, file with DOI within set period | Some states |
| **Flex Rating** | Rates can deviate within a band without approval | Some states |
| **No File** | No filing required (rare) | Very few states |
| **State-Made Rates** | State sets the rates (e.g., Workers' Comp in some states) | Limited |

> 💡 **IT Context**: Your rating system must support **different rate filing rules per state**. A rate change in one state may require DOI approval, while another state may not.

---

## 6.4 Admitted vs. Non-Admitted Insurers

| Category | Admitted (Standard) | Non-Admitted (E&S / Surplus Lines) |
|----------|--------------------|------------------------------------|
| **Licensed?** | Yes — licensed in the state | No — not licensed in the state |
| **Rate regulation** | Rates are regulated (filed/approved) | Rates are NOT regulated (more flexibility) |
| **Guaranty Fund** | Protected by state guaranty fund if insurer fails | NOT protected by guaranty fund |
| **Policy forms** | Must use approved forms | Can use unique, custom forms |
| **When used?** | Standard, common risks | High-risk, unusual, or hard-to-place risks |
| **Example carriers** | Liberty Mutual, The Hartford | Lloyd's of London, Ironshore (Liberty Mutual) |

> 📌 The **E&S market** has been growing rapidly. When standard ("admitted") carriers won't write a risk, it goes to the E&S market.

---

## 6.5 Key US Insurance Laws & Regulations

| Law / Regulation | What It Does |
|---|---|
| **McCarran-Ferguson Act (1945)** | Affirms state regulation of insurance |
| **Gramm-Leach-Bliley Act (GLBA)** | Financial privacy — insurers must protect customer data |
| **HIPAA** | Health data privacy — applies to health insurers |
| **TRIA (Terrorism Risk Insurance Act)** | Federal backstop for terrorism-related insurance losses |
| **Dodd-Frank Act (2010)** | Created Federal Insurance Office (FIO) — monitoring only, no regulatory power |
| **NFIP (National Flood Insurance Program)** | Federal flood insurance — private market for flood is limited |
| **ACA (Affordable Care Act)** | Health insurance reform — exchanges, mandates, pre-existing conditions |
| **State Unfair Trade Practices Acts** | Prohibit deceptive practices, unfair claims settlement |
| **State Rate Laws** | Each state's specific rate regulation approach |

---

## 6.6 Solvency Regulation

Ensuring insurers can **pay their claims** is the #1 priority of regulators.

| Measure | Purpose |
|---------|---------|
| **Risk-Based Capital (RBC)** | Minimum capital requirements based on risk profile |
| **Annual/Quarterly Financial Filings** | Standardized reports to the state DOI |
| **Statutory Accounting (SAP)** | Conservative accounting rules for insurers (different from GAAP) |
| **Financial Exam** | Periodic on-site examination of insurer's finances |
| **IRIS Ratios** | NAIC's early warning system — flags unusual financial patterns |
| **Guaranty Funds** | State-run funds that pay claims if an admitted insurer goes insolvent |

> 💡 **SAP vs. GAAP**: Insurers file financials using **Statutory Accounting Principles (SAP)** for regulators and **GAAP** for investors/public. SAP is more conservative.

---

## 6.7 Compliance Areas Relevant to IT

| Area | What IT Systems Must Handle |
|------|----------------------------|
| **Data Privacy (GLBA, CCPA, state laws)** | Encrypt PII, access controls, breach notification |
| **Rate Filing (SERFF)** | Rating engine must use approved rates per state |
| **Form Filing** | Policy documents must be approved forms |
| **Claims Regulations** | Fair claims settlement — timely acknowledgment, payment deadlines |
| **Producer Licensing** | Agent/broker licensing validation before transactions |
| **Anti-Fraud** | SIU referral triggers, fraud reporting to state |
| **Market Conduct** | Audit trails for all policy/claim transactions |
| **Reporting** | Annual statements, quarterly filings, complaint tracking |

---

## 6.8 State-Specific Nuances (Important!)

Insurance regulations vary **significantly** by state. Key differences include:

| Area | How It Varies |
|------|--------------|
| **Auto Insurance** | Some states are "no-fault" (12 states + DC), some are "tort" |
| **Workers' Comp** | Monopolistic states (OH, WA, WY, ND) — only state fund |
| **Rate Regulation** | Prior approval vs. file-and-use vs. no-file |
| **Minimum Coverage Limits** | Different bodily injury / property damage limits per state |
| **Cancellation Notice** | 10 days, 30 days, 60 days — varies by state and reason |
| **Cyber Insurance** | Emerging regulations in some states (e.g., NY DFS) |
| **Climate / Catastrophe** | FL, CA, TX have special rules for hurricane/earthquake/wildfire |

> ⚠️ **IT Implication**: A multi-state insurer's PAS must have **state-specific configurations** for rates, forms, rules, cancellation timelines, and reporting.

---

## 🧪 Quick Self-Check

1. Why is insurance regulated at the state level instead of federal?
2. What is the NAIC and does it have regulatory authority?
3. What is the difference between "Prior Approval" and "File and Use"?
4. What is the difference between an admitted and non-admitted insurer?
5. What is the Guaranty Fund?

<details>
<summary><b>Answers</b></summary>

1. The **McCarran-Ferguson Act (1945)** affirms that states have primary authority to regulate insurance. This allows regulations to be tailored to local needs.
2. **National Association of Insurance Commissioners** — a voluntary coordination body of all state insurance commissioners. It has **no direct regulatory authority** — it creates model laws that states may or may not adopt.
3. **Prior Approval**: rates must be approved BEFORE they can be used. **File and Use**: file rates with the DOI and can start using them immediately.
4. **Admitted**: licensed in the state, rates regulated, covered by guaranty fund. **Non-admitted (E&S)**: not licensed, rates unregulated, NOT covered by guaranty fund.
5. A state-run safety net that pays policyholders' claims if an admitted insurer becomes insolvent.

</details>

---

[← Back to Index](./README.md) | [← Prev: Claims](./05-claims-management.md) | [Next → Client Insights](./07-client-insights.md)
