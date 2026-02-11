# 📘 Module 7 — Client Insights: Liberty Mutual & The Hartford

> Know your clients. This module gives you the key facts about the two major US insurance carriers you work with at Capgemini.

[← Back to Index](./README.md) | [← Prev: Regulation](./06-us-regulatory-framework.md) | [Next → Glossary](./08-insurance-tech-glossary.md)

---

## 7.1 Liberty Mutual Insurance

### Company Snapshot

| Attribute | Detail |
|-----------|--------|
| **Founded** | 1912, Boston, Massachusetts |
| **Headquarters** | Boston, MA |
| **Type** | Mutual company (owned by policyholders, not shareholders) |
| **Revenue** | ~$50 billion (one of the world's largest insurers) |
| **US Ranking** | #5 in US P&C by direct written premium |
| **Global Presence** | Operations in 29 countries |
| **Employees** | ~45,000+ |
| **Key Brands** | Liberty Mutual, Safeco, Ironshore |

> 🔑 **"Mutual" company** = owned by policyholders, not traded on the stock exchange. Profits go back to policyholders or into the company.

### Business Segments

```mermaid
graph TD
    LM["🟢 Liberty Mutual Group"] --> USR["US Retail Markets"]
    LM --> GRS["Global Risk Solutions"]

    USR --> PER["Personal Lines"]
    USR --> SC["Small Commercial"]
    USR --> SAF["Safeco (Partner Distribution)"]

    PER --> AUTO["Personal Auto"]
    PER --> HOME["Homeowners"]
    PER --> LIFE_A["Life & Annuity"]

    GRS --> CL["US/Global Commercial"]
    GRS --> SPEC["Global Specialty"]
    GRS --> IRON["Ironshore (E&S)"]

    CL --> WC["Workers' Comp"]
    CL --> CAUTO["Commercial Auto"]
    CL --> CGL["General Liability"]
    CL --> CPROP["Commercial Property"]

    SPEC --> MARINE["Marine"]
    SPEC --> AVIATION["Aviation"]
    SPEC --> ENERGY["Energy"]
    SPEC --> PROF["Professional Liability"]

    style LM fill:#1a1a2e,color:#fff
    style USR fill:#0b4f6c,color:#fff
    style GRS fill:#2a9d8f,color:#fff
    style IRON fill:#e76f51,color:#fff
```

### Key Products

| Segment | Products | Target Customer |
|---------|----------|-----------------|
| **Personal Lines** | Auto, Homeowners, Life, Annuity | Individual consumers |
| **Small Commercial** | BOP, WC, Commercial Auto, GL | Small businesses |
| **US Commercial** | Workers' Comp, CGL, Commercial Property, Commercial Auto | Mid-to-large businesses |
| **Global Specialty** | Marine, Aviation, Energy, Professional Liability, Crisis Management | Complex/global risks |
| **Ironshore** | E&S, Professional, Management Liability, Environmental | Hard-to-place, non-standard risks |

### Safeco Brand

- **Safeco** = Liberty Mutual's **independent agent** brand
- Products: Personal auto, homeowners, renters, umbrella
- Distributed exclusively through **independent agents** (not direct to consumer)
- Think of it as Liberty Mutual's channel strategy for the independent agent market

### Technology & IT Landscape

| Area | Key Systems/Initiatives |
|------|-------------------------|
| **Policy Admin** | Guidewire PolicyCenter (P&C), proprietary systems |
| **Claims** | Guidewire ClaimCenter |
| **Billing** | Guidewire BillingCenter |
| **Digital** | Mobile app, online quoting, self-service portals |
| **Data & Analytics** | Advanced analytics, IoT/telematics for auto |
| **Cloud** | Multi-cloud strategy (AWS, Azure) |
| **Modernization** | Legacy system migration, API-first architecture |

### What Capgemini Teams Typically Work On

| Area | Common Projects |
|------|----------------|
| **Guidewire Implementation** | PolicyCenter, ClaimCenter, BillingCenter customization |
| **Application Development** | Agent portals, customer portals, microservices |
| **Testing / QA** | Functional, regression, performance testing |
| **Data Engineering** | Data warehouse, reporting, analytics pipelines |
| **Cloud Migration** | On-prem to cloud infrastructure |
| **Integration** | API development, system-to-system integration |

---

## 7.2 The Hartford Financial Services

### Company Snapshot

| Attribute | Detail |
|-----------|--------|
| **Founded** | 1810, Hartford, Connecticut |
| **Headquarters** | Hartford, CT |
| **Type** | Publicly traded company (NYSE: HIG) |
| **Revenue** | ~$24 billion |
| **Specialty** | Leader in **small commercial** and **workers' compensation** |
| **Employees** | ~18,000+ |
| **Brand** | "The Buck" (Hartford's iconic stag/deer logo) |

> 🔑 **Stock company** = owned by shareholders, traded on NYSE. Different governance from a mutual like Liberty Mutual.

### Business Segments

```mermaid
graph TD
    TH["🦌 The Hartford"] --> COMM["Commercial Lines"]
    TH --> PL["Personal Lines"]
    TH --> GB["Group Benefits"]

    COMM --> SCOMM["Small Commercial"]
    COMM --> MCOMM["Middle & Large Commercial"]
    COMM --> SC_SPEC["Specialty Casualty"]
    COMM --> BI_MGMT["Bond & Specialty Insurance"]

    SCOMM --> BOP_H["BOP"]
    SCOMM --> WC_H["Workers' Comp"]
    SCOMM --> GL_H["General Liability"]
    SCOMM --> CA_H["Commercial Auto"]

    PL --> A_H["Auto (via AARP)"]
    PL --> H_H["Homeowners (via AARP)"]

    GB --> GD["Group Disability (STD/LTD)"]
    GB --> GL_LIFE["Group Life"]
    GB --> PFL["Paid Family Leave"]
    GB --> ABS["Absence Management"]

    style TH fill:#1a1a2e,color:#fff
    style COMM fill:#264653,color:#fff
    style PL fill:#2a9d8f,color:#fff
    style GB fill:#e76f51,color:#fff
```

### Key Products

| Segment | Products | Target Customer |
|---------|----------|-----------------|
| **Small Commercial** | BOP, Workers' Comp, GL, Commercial Auto | Businesses with <50 employees |
| **Middle & Large Commercial** | Commercial Property, Umbrella, Specialty Casualty | Mid-to-large enterprises |
| **Personal Lines** | Auto, Home (through **AARP partnership**) | AARP members (50+ age group) |
| **Group Benefits** | Group disability (STD/LTD), Group Life, Paid Family Leave, Absence Management | Employers for their employees |

> 📌 **The Hartford's Superpower**: #1 in **workers' compensation** and a leader in **small commercial** — their "Spectrum" platform automates small business quoting.

### AARP Partnership

- The Hartford is the **exclusive auto & home insurance provider** for AARP members
- AARP members get **preferred rates** and dedicated customer service
- This is a massive distribution channel — access to 38 million+ AARP members

### Technology & IT Landscape

| Area | Key Systems/Initiatives |
|------|-------------------------|
| **Policy Admin** | Duck Creek Policy, proprietary systems |
| **Claims** | Custom claims systems, third-party tools |
| **Digital** | "The Hartford Spectrum" (small commercial quoting platform) |
| **Analytics** | Predictive modeling, data-driven underwriting |
| **Cloud** | Cloud-first strategy |
| **API Economy** | API-driven integration with agents and partners |

### What Capgemini Teams Typically Work On

| Area | Common Projects |
|------|----------------|
| **Duck Creek Implementation** | Policy, billing, claims platform work |
| **Application Modernization** | Legacy-to-modern platform migration |
| **Quality Engineering** | Test automation, performance testing |
| **Data & Analytics** | Data lake, BI reporting, ML model support |
| **Digital Platforms** | Agent portal, customer self-service |
| **Group Benefits Systems** | Disability claims processing, absence management |

---

## 7.3 Liberty Mutual vs. The Hartford — Side by Side

| Dimension | Liberty Mutual | The Hartford |
|-----------|---------------|-------------|
| **Company Type** | Mutual (policyholder-owned) | Stock (publicly traded — NYSE: HIG) |
| **Size** | ~$50B revenue | ~$24B revenue |
| **Headquarters** | Boston, MA | Hartford, CT |
| **P&C Focus** | Full spectrum — personal + commercial + specialty | Small commercial leader + personal (via AARP) |
| **Specialty** | Global specialty, E&S (Ironshore) | Workers' Comp #1, Small Commercial leader |
| **Personal Lines** | Direct + Independent Agents (Safeco) | AARP partnership |
| **Group Benefits** | Limited | Major segment (disability, group life) |
| **Core Platform** | Guidewire InsuranceSuite | Duck Creek + proprietary |
| **Global** | Yes — 29 countries | Primarily US |

---

## 7.4 Industry Context — Top US P&C Insurers

| Rank | Company | DWP (Direct Written Premium) |
|------|---------|------------------------------|
| 1 | State Farm | ~$82B |
| 2 | Berkshire Hathaway | ~$56B |
| 3 | Progressive | ~$52B |
| 4 | Allstate | ~$47B |
| 5 | **Liberty Mutual** | ~$42B |
| 6 | Travelers | ~$37B |
| 7 | USAA | ~$30B |
| 8 | Chubb | ~$28B |
| 9 | **The Hartford** | ~$20B |
| 10 | Nationwide | ~$19B |

> 📌 Note: Numbers are approximate and for context only.

---

## 🧪 Quick Self-Check

1. What type of company is Liberty Mutual (mutual vs. stock)?
2. What brand does Liberty Mutual use for independent agent distribution?
3. What is The Hartford's strongest line of business?
4. Who is The Hartford's key partnership for personal lines?
5. What core PAS platform does Liberty Mutual primarily use?

<details>
<summary><b>Answers</b></summary>

1. **Mutual** company — owned by policyholders
2. **Safeco**
3. **Workers' Compensation** — they're #1 in the US for WC
4. **AARP** — The Hartford is the exclusive auto/home provider for AARP members
5. **Guidewire InsuranceSuite** (PolicyCenter, ClaimCenter, BillingCenter)

</details>

---

[← Back to Index](./README.md) | [← Prev: Regulation](./06-us-regulatory-framework.md) | [Next → Glossary](./08-insurance-tech-glossary.md)
