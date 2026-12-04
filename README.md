# PharmaFlow
### Pharmaceutical Procurement Intelligence & Trade-Finance Due-Diligence Platform

**Developed by ELYSYN | Aethermind 2026**

![HTML5](https://img.shields.io/badge/HTML5-prototype-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-styling-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/status-frontend%20prototype-D8B979)

PharmaFlow transforms fragmented pharmaceutical procurement documentation into structured, explainable procurement dossiers that can support financial institutions in their independent trade-finance due diligence.

| Resource | Link |
|---|---|
| Live Frontend Prototype | [pharma-flow-elysyn.vercel.app](https://pharma-flow-elysyn.vercel.app) |
| Pitch Video (YouTube) | [Insert YouTube URL] |
| Pitch Deck (Google Drive) | [Insert Google Drive URL] |

> **Prototype notice.** This is a competition-stage, frontend-only prototype. All data, documents, scores and review outcomes are simulated. No OCR, AI model, database, bank integration or regulatory integration exists in this repository.

---

## Table of Contents

1. [Overview](#overview)
2. [Problem Statement](#problem-statement)
3. [Our Solution](#our-solution)
4. [How It Works](#how-it-works)
5. [Key Features](#key-features)
6. [PharmaBridge: Scientific Procurement Intelligence](#pharmabridge-scientific-procurement-intelligence)
7. [Procurement Readiness Assessment](#procurement-readiness-assessment)
8. [Technology Stack](#technology-stack)
9. [System Architecture](#system-architecture)
10. [Prototype Capabilities and Limitations](#prototype-capabilities-and-limitations)
11. [Installation and Local Setup](#installation-and-local-setup)
12. [Project Structure](#project-structure)
13. [User Workflow and Demo Guide](#user-workflow-and-demo-guide)
14. [Demo Data Disclaimer](#demo-data-disclaimer)
15. [Screenshots](#screenshots)
16. [Future Development Roadmap](#future-development-roadmap)
17. [Business and Stakeholder Value](#business-and-stakeholder-value)
18. [UN Sustainable Development Goals](#un-sustainable-development-goals)
19. [Team](#team)
20. [Disclaimer](#disclaimer)
21. [License](#license)

---

## Overview

PharmaFlow is a platform concept for organizing the documentation behind pharmaceutical raw-material imports. Manufacturers that import active pharmaceutical ingredients (APIs) assemble purchase orders, Certificates of Analysis, supplier GMP documents and regulatory records. PharmaFlow brings these into one structured procurement dossier that a financial institution can review as part of its own due diligence.

**Intended users**

- Pharmaceutical manufacturers that import APIs and other raw materials.
- Banks and financial institutions that review pharmaceutical import-financing requests.

**Components**

- **PharmaFlow:** The main platform for procurement documentation, workflow management, readiness assessment and financial-institution review.
- **PharmaBridge:** The scientific procurement-intelligence component. It applies biotechnology-informed rules to assess document completeness and consistency between pharmaceutical material specifications and the available documentation.

PharmaBridge is not a laboratory testing service, a regulatory certification provider or a credit-scoring engine.

## Problem Statement

Bangladesh has a substantial domestic pharmaceutical manufacturing industry but depends on imported APIs and other raw materials. Each import involves procurement documentation: purchase orders, Certificates of Analysis, supplier GMP documents and applicable regulatory records.

**For manufacturers**, this documentation is often fragmented. Preparing it for a financing request means repeated manual work, and gaps or inconsistencies can surface late in the process.

**For financial institutions**, reviewing pharmaceutical import financing means comparing several disconnected documents. Pharmaceutical-specific inconsistencies, such as an API name that differs between a purchase order and a Certificate of Analysis, are hard to spot without domain context.

This README does not cite market statistics. Any figures added later should link to their original source and date.

## Our Solution

PharmaFlow addresses these problems through seven connected capabilities:

1. **Procurement case management:** a case record for each API import.
2. **Document submission and organization:** required documents collected against a checklist.
3. **Structured information extraction:** key fields presented in an editable layout.
4. **PharmaBridge scientific procurement checks:** completeness and consistency findings with explanations.
5. **Procurement Readiness Assessment:** an explainable score with category breakdown.
6. **Consolidated procurement dossier:** one shareable view of the case.
7. **Financial-institution review workflow:** a reviewer portal with comments, clarification requests and status tracking.

PharmaFlow is not a marketplace, lender, loan-approval engine or bank replacement.

## How It Works

> **Try it live:** [pharma-flow-elysyn.vercel.app](https://pharma-flow-elysyn.vercel.app)
>
> Enter the Manufacturer Portal to follow layers 1 and 2 below, then switch to the Financial Institution Portal for layer 3.

### Workflow at a Glance

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontSize':'17px','primaryColor':'#DCEBE3','primaryBorderColor':'#167C68','primaryTextColor':'#253C38','lineColor':'#167C68','clusterBkg':'#F7F8F2','clusterBorder':'#70B9A6'},'flowchart':{'nodeSpacing':60,'rankSpacing':90,'curve':'basis','padding':24}}}%%
flowchart TB
    subgraph L1["LAYER 1 · MANUFACTURER SUBMISSION"]
        direction LR
        A["Manufacturer<br/>API importer"] --> B["Procurement Case<br/>API, supplier, quantity, value"] --> C["Document Submission<br/>PO · CoA · GMP · DGDA · Supporting"]
    end
    subgraph L2["LAYER 2 · PHARMAFLOW PLATFORM AND PHARMABRIDGE"]
        direction LR
        D["Structured Information<br/>Extracted fields (simulated)"] --> E["PharmaBridge Checks<br/>Completeness · Specification · Consistency"] --> F["Procurement Readiness Assessment<br/>Weighted illustrative score"] --> G["Consolidated Dossier<br/>Shareable procurement record"]
    end
    subgraph L3["LAYER 3 · FINANCIAL INSTITUTION REVIEW"]
        direction LR
        H["Bank Reviewer<br/>Opens the dossier"] --> I["Review Actions<br/>Comments · status · document requests"] --> J["Independent Financing Decision<br/>Made only by the bank"]
    end
    L1 --> L2
    L2 --> L3
    L3 -. "Clarification request" .-> L1
    classDef mf fill:#DCEBE3,stroke:#167C68,color:#253C38
    classDef pf fill:#FFFFFF,stroke:#167C68,color:#253C38
    classDef bk fill:#F6EAD0,stroke:#D8B979,color:#253C38
    classDef dec fill:#D8B979,stroke:#253C38,color:#253C38
    class A,B,C mf
    class D,E,F,G pf
    class H,I bk
    class J dec
```

| Layer | Who acts | What happens |
|---|---|---|
| 1. Manufacturer Submission | Manufacturer | Creates the case and submits the required documents. |
| 2. PharmaFlow Platform and PharmaBridge | PharmaFlow | Organizes fields, runs document-based checks, produces the readiness assessment and builds the dossier. |
| 3. Financial Institution Review | Bank reviewer | Reviews the dossier, comments and requests clarification. The bank alone makes the financing decision. |

The dotted arrow shows the clarification loop: a bank request returns to the manufacturer, who supplies the document and resubmits.

| Stage | Description |
|---|---|
| 1. Procurement Submission | The manufacturer creates a case and submits the PO, CoA, supplier GMP certificate, DGDA approval and supporting documents. |
| 2. Document Information Extraction | Key fields such as API name, supplier, quantity and dates are organized into structured form. |
| 3. PharmaBridge Scientific Checks | Documents are checked for completeness and cross-document consistency. |
| 4. Procurement Readiness Assessment | A score and category breakdown summarize dossier completeness and consistency. |
| 5. Financial Institution Review | A bank reviewer inspects the dossier, comments and requests clarification. |

The final financing decision belongs exclusively to the financial institution. PharmaFlow never approves or rejects financing.

## Key Features

Status legend: **Frontend** means a working interaction in the browser. **Simulated** means the result is mock data. **Planned** means not built.

| Feature | Description | Intended Value | Status |
|---|---|---|---|
| Manufacturer dashboard | Case counts, recent cases with readiness and status | Single view of procurement activity | Frontend with mock data |
| Procurement case management | Case form that creates a draft case | Structured case intake | Frontend (creates a sample draft) |
| Document center | Required-document checklist with add and remove actions | Organized dossier building | Frontend with sample files |
| Document extraction preview | Document placeholder beside editable extracted fields | Transparent field capture | Simulated extraction, local edits |
| PharmaBridge analysis | Pass, warning and flag findings with source and next step | Explainable document checks | Simulated rule results |
| Specification and completeness checks | Findings on API name consistency, required fields and missing documents | Early detection of gaps | Simulated |
| Procurement Readiness Assessment | Score ring, category bars, outstanding issues | Clear view of dossier gaps | Demonstration score |
| Dossier preview | Consolidated dossier layout with print view | Shareable summary for banks | Frontend preview |
| Bank review portal | Dossier queue with search, filter and sort, plus case review | Organized reviewer workflow | Frontend with mock data |
| Review comments and clarification requests | Comments, status changes and a document request | Documented reviewer interaction | Simulated workflow |
| Analytics | Volume, completion, missing-category and workflow charts | Portfolio-level visibility | Static demonstration data |

## PharmaBridge: Scientific Procurement Intelligence

PharmaBridge is the project's key differentiator. It reflects the biotechnology side of the ELYSYN team and is designed to:

- Compare available API information against configured reference specifications.
- Run document completeness checks.
- Run cross-document consistency checks.
- Highlight missing or potentially inconsistent information.
- Support human reviewers with a recommended next step for each finding.

**Illustrative example 1: consistent documents**

| Document | API listed |
|---|---|
| Purchase Order | Paracetamol |
| Certificate of Analysis | Paracetamol |

Result: **PASS:** API name is consistent across the two documents.

**Illustrative example 2: inconsistent documents**

| Document | API listed |
|---|---|
| Purchase Order | Paracetamol |
| Certificate of Analysis | Metformin Hydrochloride |

Result: **FLAG:** API name mismatch detected. Human review required.

These examples demonstrate document consistency checks. They do not verify actual product quality.

**Important distinctions**

- Document checks are not laboratory testing.
- Specification comparisons are not quality certification.
- Supplier-document organization does not authenticate a supplier.
- A flagged issue requires human review.
- Regulatory and external-source verification requires authorized data access and appropriate integrations.

In the current prototype, the findings shown on the PharmaBridge screen are fixed sample results. The prototype shows the PASS case above. The FLAG shown in the demo is a quantity difference between the PO and a supporting record. No rule engine is executing.

## Procurement Readiness Assessment

The Procurement Readiness Assessment measures the completeness and consistency of the available procurement dossier. It is intended to help users identify documentation gaps and organize procurement information.

Categories shown in the prototype:

- Document Completeness
- Specification Consistency
- Supplier Documentation
- Procurement Information

> The Procurement Readiness Assessment is not a credit score, borrower risk rating, financing approval, guarantee of supplier authenticity or laboratory quality certification.

No scoring formula is implemented or published. The prototype displays an illustrative score of 86 out of 100 for sample case PF-2026-001. Adding the missing supporting document raises the displayed score to 90 as a demonstration of how the assessment could respond to dossier changes.

## Technology Stack

This prototype has no build step and no package manager. It is one HTML file.

| Category | Technology | Role |
|---|---|---|
| Frontend framework | None (vanilla JavaScript) | Renders every screen from template strings and handles navigation |
| Programming language | JavaScript (ES2015+) | Application state, rendering and interactions |
| Markup | HTML5 | Single-page document structure |
| Styling | CSS3 with custom properties | Design tokens for the brand palette, grid layouts and responsive rules |
| Typography | Inter via Google Fonts | Primary typeface with system-font fallback |
| UI components and icons | Hand-written CSS components | Cards, chips, tables and forms. No icon library is used |
| Charts and visualization | CSS bars and inline SVG | Readiness ring and analytics bars. No charting library is used |
| State management | In-memory JavaScript object | Holds the demo state for the browser session |
| Data handling | Hard-coded mock data | Sample cases, documents and findings |
| Deployment | Any static host | See [Installation](#installation-and-local-setup) |

The prototype does not use localStorage. Refreshing the page restores the initial demo data.

**Brand palette**

| Name | Hex |
|---|---|
| Soft Ivory | `#F7F8F2` |
| Emerald | `#167C68` |
| Soft Teal | `#70B9A6` |
| Pale Mint | `#DCEBE3` |
| Champagne Gold | `#D8B979` |
| Deep Forest | `#253C38` |

## System Architecture

The current prototype is frontend-only.

```mermaid
flowchart TD
    A[Manufacturer Portal] --> C[Frontend Application]
    B[Bank Portal] --> C
    C --> D[In-memory UI State and Mock Data]
    D --> E[Simulated Procurement Workflow]
```

There is no backend, database, OCR service, AI model or external API in the current implementation.

### Proposed Future Architecture

The following is a proposal and does not exist today:

```mermaid
flowchart TD
    A[Web Frontend] --> B[Authenticated API Layer]
    B --> C[Secure Document Storage]
    B --> D[Extraction Pipeline]
    B --> E[PharmaBridge Rule Engine]
    B --> F[Persistent Case Database]
    E --> G[Reference Specification Library]
```

## Prototype Capabilities and Limitations

| Capability | Current Prototype Status | Explanation |
|---|---|---|
| Landing page and portal entry | Implemented frontend | Welcome screen with entry to both portals |
| Navigation and portal switching | Implemented frontend | Sidebar navigation and a portal switcher in the top bar |
| Procurement case creation | Local frontend interaction | The form is visual only. Saving adds a fixed sample draft case (PF-2026-005) and does not read the typed values |
| Document upload | Simulated | Clicking the upload area or "Add sample file" attaches a sample file name. The drop zone does not accept dragged files and nothing is uploaded |
| Document remove and re-add | Implemented frontend | Updates the checklist and the progress bar |
| OCR extraction | Simulated | Extracted values are hard-coded |
| AI document extraction | Simulated | No model is integrated |
| Editing extracted fields | Local frontend interaction | Edits persist only until the page is refreshed |
| PharmaBridge checks | Simulated rule results | Findings are fixed sample data. One finding updates when the supporting document is added |
| Procurement Readiness Score | Demonstration result | No scoring engine exists |
| Dossier generation | Frontend preview | Renders an on-screen layout. The print button opens the browser print dialog. No PDF service exists |
| Dossier sharing | Simulated | Sets the sample case status. Nothing is sent |
| Bank queue search, filter and sort | Implemented frontend | Operates on mock data |
| Bank review actions | Simulated workflow | Comments, status changes and clarification requests update the on-screen history |
| Clarification response loop | Simulated | A bank request creates a banner in the Manufacturer Portal, and responding resolves it |
| Bank case review content | Simulated | All cases display the same documents and findings as PF-2026-001 |
| Analytics | Static demonstration data | Charts are not computed from case data |
| Global search, notifications, Settings page | Not implemented | Not part of this prototype |
| External supplier authentication | Not implemented | No integration exists |
| Bank, DGDA and customs integration | Not implemented | No integration exists |
| Laboratory testing | Not provided | PharmaFlow does not perform laboratory testing |

> The current competition-stage prototype is intended to demonstrate the product workflow and user experience. Demonstration data and simulated outcomes should not be interpreted as live financial, regulatory or pharmaceutical verification.

## Installation and Local Setup

### Prerequisites

- A modern web browser.
- An internet connection is optional. It is only used to load the Inter font. Without it the page falls back to system fonts.

No Node.js, package manager or build tool is required.

### Clone repository

```bash
git clone <repository-url>
cd <repository-directory>
```

### Install dependencies

None. The project has no `package.json`.

### Environment configuration

No environment variables are required.

### Run locally

Open `pharmaflow.html` directly in a browser. To serve it locally instead, any static server works. For example, with Python installed:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/pharmaflow.html`.

### Build for production

There is no build step. To deploy, upload the file to any static host. Renaming it to `index.html` lets most hosts serve it at the site root.

## Project Structure

```text
.
├── pharmaflow.html   # Complete prototype: markup, styles, mock data and logic
└── README.md
```

Inside `pharmaflow.html`:

| Section | Purpose |
|---|---|
| `<style>` | Design tokens, layout grid, components and responsive and print rules |
| `C`, `DOCS0`, `F()` | Mock cases, sample documents and PharmaBridge findings |
| `V` | One render function per screen |
| `A` | Action handlers for navigation and simulated workflow steps |
| Event listeners | Delegated click, input and change handling |

## User Workflow and Demo Guide

1. Open the deployed prototype or the local file.
2. Select **Enter Manufacturer Portal**.
3. Review the dashboard and its case table.
4. Open a case row or select **New Procurement Case**, then **Save and continue to documents**.
5. In the Document Center, add or remove sample files and watch the checklist update.
6. Select **Open extraction** on a document and edit a field.
7. Select **Run PharmaBridge analysis** and read the findings with their sources and next steps.
8. Open **Readiness** from the sidebar and review the score and outstanding issues.
9. Open **Dossier**, select **Generate Dossier**, then **Share with Aurum Commercial Bank**.
10. Use **Switch to Bank portal** in the top bar.
11. Open case PF-2026-001 from the queue.
12. Add a review comment or select **Request additional documentation**.
13. Switch back to the Manufacturer Portal to see the request banner and respond.

**Two to three minute pitch sequence:** Landing, Manufacturer dashboard, Document Center, extraction preview, PharmaBridge analysis, Readiness, Dossier with sharing, switch to Bank portal, case review with a clarification request.

## Demo Data Disclaimer

All manufacturer names, supplier names, institutions, procurement cases, quantities, financial values, readiness scores and review outcomes are fictional sample data. They do not represent real transactions, partnerships, verified suppliers or actual financing decisions. "Aurum Commercial Bank" is a fictional institution.

## Screenshots

Screenshots have not been added yet. Add images to a `docs/screenshots/` folder and reference them here. Recommended captures:

| # | Screen | Suggested file name |
|---|---|---|
| 1 | PharmaFlow welcome screen | `01-welcome.png` |
| 2 | Manufacturer dashboard | `02-manufacturer-dashboard.png` |
| 3 | Procurement document upload | `03-document-upload.png` |
| 4 | Document extraction preview | `04-extraction-preview.png` |
| 5 | PharmaBridge analysis | `05-pharmabridge.png` |
| 6 | Procurement Readiness Assessment | `06-readiness.png` |
| 7 | Procurement dossier preview | `07-dossier.png` |
| 8 | Financial Institution dashboard | `08-bank-dashboard.png` |
| 9 | Bank dossier review | `09-bank-review.png` |

## Future Development Roadmap

None of the following is implemented. No bank, regulator, manufacturer or supplier has agreed to partner with ELYSYN.

**Phase 1: Prototype Validation**
- Refine the procurement workflow.
- Validate the user experience with prospective manufacturers.
- Improve document structure and assessment explanations.

**Phase 2: Backend Development**
- Secure document storage.
- Persistent procurement records.
- User authentication and role-based access.
- Structured extraction pipeline.

**Phase 3: Scientific Intelligence**
- Expand the configured API specification library.
- Improve document consistency rules.
- Introduce validated assessment logic.
- Support human review and audit trails.

**Phase 4: Institutional Collaboration**
- Explore authorized bank and NBFI integrations.
- Investigate authorized regulatory data access.
- Explore supplier-data verification partnerships.
- Validate the workflow through controlled pilots.

**Phase 5: Expansion**
- Support additional pharmaceutical raw materials.
- Expand institutional workflows.
- Improve analytics and reporting.

## Business and Stakeholder Value

PharmaFlow is designed to support the following outcomes. No processing-time or cost reductions have been measured.

**Manufacturers**
- Better-organized procurement documents.
- Improved visibility into missing information.
- More structured preparation for financial-institution review.

**Financial institutions**
- More organized procurement dossiers.
- Easier access to relevant pharmaceutical documentation.
- Visibility into document inconsistencies and outstanding requirements.

**Pharmaceutical ecosystem**
- Better-structured procurement information.
- Potentially more efficient coordination.
- A foundation for more transparent trade-finance documentation workflows.

## UN Sustainable Development Goals

**SDG 9: Industry, Innovation and Infrastructure**, specifically **Target 9.3**, which concerns access of small-scale industrial and other enterprises to financial services and their integration into value chains and markets.

PharmaFlow aims to support better-organized procurement documentation that could help manufacturers engage with financial institutions. Direct SDG impact has not been measured.

Source: [UN SDG 9](https://sdgs.un.org/goals/goal9)

## Team

**ELYSYN | Aethermind 2026**

The team combines two Computer Science and Engineering members with two Biotechnology members.

- **Computer Science and Engineering:** software engineering, system design and data processing.
- **Biotechnology:** pharmaceutical context, scientific specifications and procurement-document interpretation.

| Name | Discipline | Profile |
|---|---|---|
| [Insert name] | Computer Science and Engineering | [Insert link] |
| [Insert name] | Computer Science and Engineering | [Insert link] |
| [Insert name] | Biotechnology | [Insert link] |
| [Insert name] | Biotechnology | [Insert link] |

## Disclaimer

PharmaFlow is a procurement-documentation and intelligence-support concept. It is not a bank, lender, credit-scoring agency, regulatory authority, laboratory testing provider or pharmaceutical quality certification service. Procurement Readiness Assessments are not financing decisions or guarantees of product quality. Financial institutions retain full responsibility for their independent due diligence and financing decisions. Any external verification requires appropriate authorization and validated integrations.

## License

Licensing has not yet been specified for this project. No license file is currently included. Until one is added, all rights are reserved by the authors.
