# 📙 Module 3 — Policy Lifecycle

> This is the **most IT-relevant module**. Every system you build or test touches some part of the policy lifecycle.

[← Back to Index](./README.md) | [← Prev: Types & Products](./02-insurance-types-and-products.md) | [Next → Underwriting](./04-underwriting-and-rating.md)

---

## 3.1 The Policy Lifecycle — End to End

```mermaid
graph LR
    A["1️⃣ Quote"] --> B["2️⃣ Application"]
    B --> C["3️⃣ Underwriting"]
    C --> D["4️⃣ Policy Issuance"]
    D --> E["5️⃣ Billing"]
    E --> F["6️⃣ Policy Servicing"]
    F --> G["7️⃣ Renewal"]
    G --> H["8️⃣ Cancellation / Non-Renewal"]

    style A fill:#264653,color:#fff
    style B fill:#2a9d8f,color:#fff
    style C fill:#e9c46a,color:#000
    style D fill:#f4a261,color:#000
    style E fill:#e76f51,color:#fff
    style F fill:#d62828,color:#fff
    style G fill:#457b9d,color:#fff
    style H fill:#6d6875,color:#fff
```

---

## 3.2 Stage-by-Stage Breakdown

### Stage 1️⃣ — Quote / Rating

**What happens**: Customer requests a price estimate for coverage.

| Aspect | Detail |
|--------|--------|
| **Input** | Customer information (age, location, driving history, property details) |
| **Process** | Rating engine calculates premium based on risk factors and rate tables |
| **Output** | Quote with coverage options and premium amounts |
| **IT Systems** | Quote Engine, Rating Engine, Comparative Rater |

> 💡 **IT Context**: Rating engines use complex rule engines and rate tables. Many carriers use third-party tools like **Guidewire**, **Duck Creek**, or **Majesco**.

---

### Stage 2️⃣ — Application / Submission

**What happens**: Customer submits a formal application for insurance.

| Aspect | Detail |
|--------|--------|
| **Input** | Completed application form, supporting documents |
| **Process** | Data captured, validated, and sent to underwriting |
| **Output** | Submission record in the system |
| **IT Systems** | Agent Portal, Customer Portal, PAS, Document Management |

**Key data captured**:
- Personal/business details
- Risk information (property details, driving history, medical history)
- Coverage preferences
- Prior insurance history (including CLUE reports for prior claims)

---

### Stage 3️⃣ — Underwriting

**What happens**: Underwriter evaluates the risk and decides whether to accept, modify, or decline.

| Decision | What It Means |
|----------|---------------|
| **Accept** | Policy issued as-is |
| **Accept with modifications** | Different terms, higher premium, or exclusions |
| **Refer** | Sent to senior UW for complex risks |
| **Decline** | Risk is too high — application rejected |

> 📌 **Detailed coverage in [Module 4 — Underwriting & Rating](./04-underwriting-and-rating.md)**

---

### Stage 4️⃣ — Policy Issuance (Binding)

**What happens**: Policy is created in the system and legal coverage begins.

| Aspect | Detail |
|--------|--------|
| **Binding** | The moment coverage officially starts — even before the physical document is generated |
| **Policy Document** | Generated with all terms, conditions, declarations page, endorsements |
| **Declarations Page ("Dec Page")** | Summary page — insured name, coverage limits, deductibles, premium, policy period |
| **IT Systems** | PAS (core), Document Generation (template-based), e-Delivery |

**What's in a Policy Document**:

| Section | Contents |
|---------|----------|
| **Declarations** | Who, what, when, how much |
| **Insuring Agreement** | What the insurer promises to do |
| **Conditions** | Duties of both parties |
| **Exclusions** | What is NOT covered |
| **Endorsements** | Modifications/add-ons to the base policy |

---

### Stage 5️⃣ — Billing & Premium Collection

**What happens**: Premium invoices are generated and payments are collected.

| Billing Type | Description |
|---|---|
| **Direct Bill** | Insurer bills the policyholder directly |
| **Agency Bill** | Agent collects premium and remits to insurer |
| **Payroll Deduction** | Premium deducted from employee paycheck (group policies) |

| Payment Mode | Frequency |
|---|---|
| **Annual** | One lump payment per year |
| **Semi-Annual** | Every 6 months |
| **Quarterly** | Every 3 months |
| **Monthly** | Most common for personal lines |

> 💡 **IT Context**: Billing systems must handle installment plans, payment reversals, late fees, grace periods, and account receivables.

---

### Stage 6️⃣ — Policy Servicing (Mid-Term Changes)

**What happens**: Changes made to the policy during its active term.

| Transaction Type | Description | Example |
|---|---|---|
| **Endorsement** | Change to coverage, limits, or details | Adding a new driver to auto policy |
| **Cancellation** | Terminating the policy before expiry | Insured sells the property |
| **Reinstatement** | Reactivating a lapsed or cancelled policy | Paying overdue premium within grace period |
| **Policy Change** | Address change, name change | Insured moves to a new state |
| **Non-Renewal** | Insurer decides not to renew at term end | High claims history |

**Types of Cancellation**:

| Type | Initiated By | Reason |
|------|-------------|--------|
| **Insured-requested** | Policyholder | Found better coverage, sold property |
| **Insurer-initiated** | Insurance company | Non-payment, fraud, material misrepresentation |
| **Flat cancellation** | Either | Policy voided as if it never existed |
| **Pro-rata cancellation** | Insurer | Refund for unused portion at exact rate |
| **Short-rate cancellation** | Insured | Refund minus a penalty |

---

### Stage 7️⃣ — Renewal

**What happens**: Policy term is ending, and coverage needs to continue.

| Renewal Type | Description |
|---|---|
| **Automatic Renewal** | Policy renews at same terms unless cancelled |
| **Conditional Renewal** | Renewed with changed terms (higher premium, reduced coverage) |
| **Non-Renewal** | Insurer chooses not to renew |

> 💡 **IT Context**: Renewal processing is one of the **highest-volume batch processes** in any PAS — hundreds of thousands of policies may renew in a single month.

---

### Stage 8️⃣ — Expiration / Lapse

**What happens**: Policy reaches end of term and is not renewed.

- **Expiration**: Natural end of policy period with proper notice
- **Lapse**: Policy ends due to non-payment of premium (after grace period)

---

## 3.3 Policy Administration System (PAS) — The Core System

The PAS is the **heart of an insurance company's IT infrastructure**. It manages the entire policy lifecycle.

### Major PAS Vendors (Know These for Your Projects)

| Vendor | Product | Used By |
|--------|---------|---------|
| **Guidewire** | PolicyCenter | Liberty Mutual, many large P&C carriers |
| **Duck Creek** | Duck Creek Policy | The Hartford, mid-market carriers |
| **Majesco** | Majesco Policy | Life & P&C carriers |
| **Oracle** | OIPA (Oracle Insurance Policy Admin) | Life & Annuity carriers |
| **EIS Group** | EIS PolicyCore | Innovative carriers |
| **Sapiens** | Sapiens PolicyPro | Global carriers |

> 📌 **Guidewire InsuranceSuite** = PolicyCenter + ClaimCenter + BillingCenter — the dominant platform in P&C.

### Guidewire InsuranceSuite

```mermaid
graph TD
    GW["🟢 Guidewire InsuranceSuite"] --> PC["PolicyCenter"]
    GW --> CC["ClaimCenter"]
    GW --> BC["BillingCenter"]

    PC --> PC1["Quote & Bind"]
    PC --> PC2["Policy Issuance"]
    PC --> PC3["Endorsements"]
    PC --> PC4["Renewals"]

    CC --> CC1["FNOL"]
    CC --> CC2["Claim Investigation"]
    CC --> CC3["Reserves"]
    CC --> CC4["Payments"]

    BC --> BC1["Invoice Generation"]
    BC --> BC2["Payment Processing"]
    BC --> BC3["Delinquency"]
    BC --> BC4["Commission Management"]

    style GW fill:#1a1a2e,color:#fff
    style PC fill:#2a9d8f,color:#fff
    style CC fill:#e76f51,color:#fff
    style BC fill:#457b9d,color:#fff
```

---

## 3.4 Key Documents in a Policy

| Document | Purpose |
|----------|---------|
| **Application** | Original information submitted by the applicant |
| **Declarations Page (Dec Page)** | Summary of who/what/when/how much — the "receipt" |
| **Policy Jacket** | Full contract with all terms and conditions |
| **Endorsements** | Amendments or riders attached to the policy |
| **Certificate of Insurance (COI)** | Proof of coverage (given to third parties like landlords) |
| **Loss Runs** | History of claims on a policy — used at renewal |
| **Binder** | Temporary proof of coverage until policy is issued |

---

## 3.5 Policy Statuses

| Status | Meaning |
|--------|---------|
| **Quoted** | Premium calculated but not yet bound |
| **Bound** | Coverage is in effect |
| **Issued** | Policy document generated and delivered |
| **In Force** | Policy is active and coverage is current |
| **Pending Cancellation** | Cancellation has been requested but not yet effective |
| **Cancelled** | Coverage has ended before natural expiry |
| **Expired** | Policy reached its natural end date |
| **Lapsed** | Coverage ended due to non-payment |
| **Reinstated** | Previously lapsed/cancelled policy reactivated |

---

## 🧪 Quick Self-Check

1. What are the 8 stages of the policy lifecycle?
2. What is a "Dec Page" and what information does it contain?
3. What is the difference between pro-rata and short-rate cancellation?
4. Name the 3 components of Guidewire InsuranceSuite.
5. What is the difference between "Binding" and "Issuance"?

<details>
<summary><b>Answers</b></summary>

1. Quote → Application → Underwriting → Issuance → Billing → Servicing → Renewal → Cancellation/Expiration
2. **Declarations Page** — summary showing insured name, policy number, coverage limits, deductibles, premium, effective dates
3. **Pro-rata**: insurer-initiated, refund for exact unused portion. **Short-rate**: insured-initiated, refund minus penalty.
4. PolicyCenter, ClaimCenter, BillingCenter
5. **Binding** = moment coverage starts (can happen verbally). **Issuance** = formal policy document is generated and delivered.

</details>

---

[← Back to Index](./README.md) | [← Prev: Types & Products](./02-insurance-types-and-products.md) | [Next → Underwriting](./04-underwriting-and-rating.md)
