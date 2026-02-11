# 📒 Module 5 — Claims Management

> Claims is where **insurance delivers on its promise**. It's also one of the most complex IT areas — touching every other system.

[← Back to Index](./README.md) | [← Prev: Underwriting](./04-underwriting-and-rating.md) | [Next → Regulation](./06-us-regulatory-framework.md)

---

## 5.1 What Is a Claim?

A **claim** is a formal request by the policyholder (or a third party) for the insurer to **pay for a loss** covered under the policy.

> 🔑 **Claims are the #1 cost for insurers** — typically 60–80% of premium dollars go toward paying claims (this ratio is the **Loss Ratio**).

---

## 5.2 The Claims Lifecycle

```mermaid
graph TD
    A["1️⃣ FNOL<br>First Notice of Loss"] --> B["2️⃣ Claim Registration<br>& Assignment"]
    B --> C["3️⃣ Investigation"]
    C --> D["4️⃣ Coverage Determination"]
    D --> E["5️⃣ Reserving"]
    E --> F["6️⃣ Evaluation & Negotiation"]
    F --> G["7️⃣ Settlement / Payment"]
    G --> H["8️⃣ Closure"]
    H --> I["9️⃣ Subrogation / Recovery"]

    style A fill:#264653,color:#fff
    style C fill:#e9c46a,color:#000
    style D fill:#f4a261,color:#000
    style G fill:#2a9d8f,color:#fff
    style I fill:#e76f51,color:#fff
```

---

## 5.3 Stage-by-Stage Breakdown

### 1️⃣ First Notice of Loss (FNOL)

The **first report** of a loss event by the insured, agent, or third party.

| Channel | Description |
|---------|-------------|
| **Phone** | Call center — still the most common |
| **Online Portal** | Self-service claim filing |
| **Mobile App** | Photo/video uploads, GPS-tagged reports |
| **Agent** | Agent files on behalf of the insured |
| **Email / Chat** | Emerging channels with AI chatbots |

**Information captured at FNOL**:
- Policy number
- Date, time, and location of loss
- Description of what happened
- Parties involved (for auto — other driver details)
- Injuries (if any)
- Police report number (if applicable)
- Photos/documentation

> 💡 **IT Context**: Digital FNOL is a major modernization focus. Many carriers are implementing AI-powered FNOL with image recognition, chatbots, and automated triage.

---

### 2️⃣ Claim Registration & Assignment

| Activity | Detail |
|----------|--------|
| **Claim Number** | Unique identifier assigned |
| **Coverage Verification** | Check if policy was in force at time of loss |
| **Triage** | Route to appropriate claim handler based on complexity |
| **Assignment** | Assign to adjuster (field or desk) |

**Triage Categories**:
| Category | Complexity | Handling |
|----------|-----------|---------|
| **Fast Track / Express** | Low severity, clear liability | Auto-adjudicated or junior adjuster |
| **Standard** | Moderate complexity | Regular desk adjuster |
| **Complex / Litigation** | High severity, disputed liability | Senior adjuster, SIU, or attorney |
| **Catastrophe (CAT)** | Mass event (hurricane, earthquake) | CAT team deployment |

---

### 3️⃣ Investigation

The adjuster gathers evidence to determine **what happened**, **who is liable**, and **how much damage occurred**.

| Investigation Activity | Description |
|---|---|
| **Recorded Statement** | Interviewing involved parties |
| **Scene Inspection** | Visiting the loss location |
| **Damage Assessment** | Estimating repair/replacement costs |
| **Medical Records Review** | Reviewing injuries and treatment (BI claims) |
| **Police Report** | Verifying facts of the incident |
| **Expert Engagement** | Engineers, appraisers, medical experts |
| **SIU Referral** | If fraud is suspected → Special Investigations Unit |

---

### 4️⃣ Coverage Determination

| Question | Explanation |
|----------|------------|
| **Was the policy in force?** | Active at the time of loss? |
| **Is the peril covered?** | Is the cause of loss an insured peril? |
| **Are there exclusions?** | Does any exclusion apply? |
| **Are there conditions?** | Were policy conditions met (timely reporting, cooperation)? |
| **What are the limits?** | Coverage Amount, deductible, sub-limits |

**Possible Outcomes**:
| Outcome | Action |
|---------|--------|
| **Covered** | Proceed with evaluation and payment |
| **Partially Covered** | Pay covered portion; deny excluded portion |
| **Denied** | Send denial letter with explanation + appeal rights |
| **Reserved** | Pending further investigation |

---

### 5️⃣ Reserving

**Reserves** = the insurer's estimate of how much a claim will ultimately cost.

| Reserve Type | Description |
|---|---|
| **Case Reserve** | Adjuster's estimate for a specific claim |
| **IBNR (Incurred But Not Reported)** | Actuarial estimate for claims that have occurred but not yet reported |
| **Bulk Reserve** | Estimate for groups of similar claims |

> 🔑 **Why reserves matter**: They directly impact the insurer's **financial statements** and **regulatory filings**. Inaccurate reserves = financial instability.

---

### 6️⃣ Evaluation & Negotiation

| Activity | Description |
|----------|-------------|
| **Damage Estimate** | Use tools like **Xactimate** (property) or **Mitchell/CCC** (auto) |
| **Medical Evaluation** | IME (Independent Medical Exam) for bodily injury claims |
| **Negotiation** | With insured, claimant, or their attorney |
| **Mediation / Arbitration** | Alternative dispute resolution if parties disagree |

---

### 7️⃣ Settlement & Payment

| Payment Type | Description |
|---|---|
| **Indemnity Payment** | Payment for the actual loss (repair, replacement, medical) |
| **Expense Payment** | Costs of handling the claim (adjuster fees, legal fees) |
| **Partial Payment** | Advance payment while claim is still being processed |
| **Total Loss Payment** | Full ACV of the asset (minus deductible) when repair isn't feasible |

**Payment Calculation**:
```
Payment = Covered Loss Amount − Deductible (subject to coverage limits)
```

---

### 8️⃣ Closure

| Closure Type | Description |
|---|---|
| **Closed — Paid** | Claim settled, all payments made |
| **Closed — No Payment** | Claim denied or withdrawn |
| **Closed — Subrogation Pending** | Claim paid, but recovery efforts ongoing |
| **Reopened** | Claim reopened due to new information or supplemental damages |

---

### 9️⃣ Subrogation & Recovery

After paying the claim, the insurer may **recover costs** from the responsible party.

| Recovery Type | Description |
|---|---|
| **Subrogation** | Pursuing the at-fault party's insurer |
| **Salvage** | Selling damaged property (e.g., totaled car at auction) |
| **Deductible Recovery** | Recovering the insured's deductible as well |

---

## 5.4 Types of Claims

| Type | Description | Example |
|------|-----------|---------|
| **First-Party Claim** | Insured claims against own policy | Your car damaged in a hailstorm |
| **Third-Party Claim** | Someone else claims against YOUR policy | Pedestrian injured by your car |
| **Bodily Injury (BI)** | Physical injuries to people | Broken bone from car accident |
| **Property Damage (PD)** | Damage to physical property | Fire destroying a building |
| **Liability Claim** | Legal obligation to pay for harm caused | Slip-and-fall at your business |
| **Workers' Comp Claim** | Employee injured on the job | Back injury while lifting heavy box |
| **CAT Claim** | Mass claims from catastrophic event | Hurricane damaging thousands of homes |

---

## 5.5 Key Claims Roles

| Role | Responsibility |
|------|---------------|
| **Claims Adjuster** | Investigates and settles claims |
| **Desk Adjuster** | Handles claims remotely (phone/computer) |
| **Field Adjuster** | Physically inspects damage at the site |
| **Independent Adjuster (IA)** | Third-party adjuster hired by the insurer |
| **Public Adjuster** | Hired by the **insured** to negotiate with the insurer |
| **SIU Investigator** | Investigates suspected fraud |
| **Claims Manager** | Oversees team of adjusters, manages reserves |
| **TPA (Third Party Administrator)** | Outsourced claims handling company |

---

## 5.6 Fraud Detection

| Fraud Type | Example |
|---|---|
| **Hard Fraud** | Staged accident, arson for insurance money |
| **Soft Fraud** | Exaggerating a legitimate claim, inflating damages |
| **Organized Fraud** | Ring of people staging accidents for claims |

**Red Flags (SIU Triggers)**:
- Claim filed immediately after policy inception
- Multiple claims in short period
- Claimant overly knowledgeable about claims process
- Inconsistent statements
- No police report for a major incident
- Loss occurred while policy was about to lapse

---

## 5.7 Claims IT Systems

| System | Purpose |
|--------|---------|
| **Claims Management System (CMS)** | Core system — tracks entire claim lifecycle |
| **FNOL System** | Captures first notice of loss |
| **Damage Estimation Tools** | Xactimate (property), CCC/Mitchell (auto) |
| **Document Management** | Stores claim photos, reports, correspondence |
| **Litigation Management** | Tracks lawsuits, attorney assignments |
| **Analytics / SIU Tools** | Fraud detection, predictive analytics |
| **Payment System** | Issues checks, EFTs, drafts |

> 📌 **Guidewire ClaimCenter** is the most widely used P&C claims system in the US market.

---

## 🧪 Quick Self-Check

1. What does FNOL stand for and why is it critical?
2. What are IBNR reserves?
3. What is the difference between a first-party and third-party claim?
4. What is subrogation?
5. Name 3 red flags for insurance fraud.

<details>
<summary><b>Answers</b></summary>

1. **First Notice of Loss** — the first report of an incident. Critical because it starts the claims process and sets the tone for customer experience.
2. **Incurred But Not Reported** — actuarial estimates for claims that have happened but haven't been filed yet.
3. **First-party** = you claim on your own policy. **Third-party** = someone else claims against your policy.
4. **Subrogation** = after paying a claim, the insurer pursues the at-fault party to recover costs.
5. Claim filed right after policy starts, multiple claims in short time, inconsistent statements, no police report, overly knowledgeable claimant (any 3).

</details>

---

[← Back to Index](./README.md) | [← Prev: Underwriting](./04-underwriting-and-rating.md) | [Next → Regulation](./06-us-regulatory-framework.md)
