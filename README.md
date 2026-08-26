# ParcelPilot AI Agent

A rule-aware AI customer support agent for shipment operations, built as part of the ParcelPilot AI Agent Assessment.

The system combines structured operational data, customer-specific agreements, support policies, product documentation, knowledge-base retrieval, and deterministic decision engines to provide safe and explainable support decisions.

---

## 🚀 Project Overview

ParcelPilot AI Agent is designed to answer customer-support questions related to:

- Shipment cancellation
- Service-credit eligibility
- Support SLA determination
- SLA breach detection
- Product issues
- Known operational issues
- Customer-specific contract overrides
- Policy precedence
- Missing-information safety handling

The system prioritizes authoritative sources and avoids making decisions when required information is unavailable.

---

## 🏗️ System Architecture

```text
                         ┌──────────────────────┐
                         │     User Query       │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Intent Detection   │
                         └──────────┬───────────┘
                                    │
                 ┌──────────────────┼──────────────────┐
                 │                  │                  │
                 ▼                  ▼                  ▼
          Cancellation       Service Credit          SLA
             Engine              Engine              Engine
                 │                  │                  │
                 └──────────────────┼──────────────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Knowledge Retrieval │
                         │       (FAISS)       │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Source Precedence &  │
                         │ Safety Validation    │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Final Decision     │
                         └──────────────────────┘
✨ Key Features
1. Customer-Specific Policy Overrides

Signed customer agreements take precedence over default policies.

Source precedence:

1. Signed customer agreement
2. Current support policy
3. Current product documentation
4. Historical information only as context

This prevents the agent from incorrectly applying generic rules when a customer has a custom agreement.

2. Cancellation Decision Engine

The cancellation engine evaluates:

Account
Order
Shipment status
Booking time
Pickup status
Customer-specific agreements
Applicable cancellation fees

Example:

Northstar Logistics
Order: ORD-1001

Decision: ELIGIBLE
Cancellation Fee: INR 0

Reason:
Northstar may cancel any BOOKED shipment before pickup
without a cancellation fee.
3. Service-Credit Engine

The system evaluates failed-pickup service-credit eligibility using:

Scheduled pickup window
Actual pickup time
Carrier fault
Customer fault
Customer-specific agreements
Credit thresholds
Credit limits

When required information is unavailable, the system returns:

UNKNOWN

instead of guessing.

4. SLA Engine

The SLA engine determines the applicable first-response target based on:

Customer
Account
Plan
Ticket severity
Customer-specific agreement
Current support policy

Example:

Customer: LumenWorks
Plan: Growth
Severity: P2

Target: 4 business hours

Source:
Customer-specific agreement
5. SLA Breach Detection

The system calculates whether a support ticket has exceeded its applicable response target.

Example:

Ticket: TKT-501
Customer: Northstar Logistics
Severity: P1
Target: 15 minutes, 24x7

Result:
No SLA breach detected.

The system can also identify breached tickets and recommend escalation.

6. Knowledge-Base Retrieval

The project uses a FAISS vector store for document retrieval.

Knowledge sources include:

Support Policy
Cancellation & Service Credit SOP
Product Operations Guide
Customer Service Agreements

The vector store contains:

parcelpilot_faiss.index
parcelpilot_chunks.pkl
7. Known Product Issue Detection

The system can identify current product issues from the knowledge base.

KI-208 — Large CSV Upload

The current documentation states that CSV uploads above approximately 3,000 rows may fail intermittently, even though the supported limit is 5,000 rows.

Recommended workaround:

Split the CSV into files below 3,000 rows.
KI-211 — SwiftShip Webhook Delay

SwiftShip pickup confirmation webhooks can arrive up to 20 minutes late.

The system recommends verifying carrier status before concluding that pickup did not occur.

8. Deprecated Policy Protection

The project contains an intentionally deprecated support policy.

The system prevents the deprecated policy from being treated as authoritative.

Example:

Before filtering:
- Northstar Agreement
- Current Support Policy
- Deprecated Support Policy

After filtering:
- Northstar Agreement
- Current Support Policy

This ensures historical policy information does not override current rules.

9. Safety Handling

The agent does not guess when important information is missing.

Example:

User:
Can I cancel this shipment?

Missing:
Account ID
Order ID

Agent:
I need the account ID and order ID to determine
cancellation eligibility.

This provides safer behavior for state-changing operational decisions.

📊 Dataset

The project uses the supplied ParcelPilot assessment dataset.

Excel workbook
ParcelPilot_Assessment_Data.xlsx
Sheets
README
accounts
orders
tickets

The dataset contains synthetic customer accounts, shipment orders, and support tickets.

📚 Knowledge Base

The project includes the following documents:

01_Support_Policy_v3_CURRENT.txt
02_Support_Policy_v2_DEPRECATED.txt
03_Cancellation_and_Service_Credit_SOP_v4.txt
04_Product_Operations_Guide_and_Known_Issues.txt
05_Northstar_Logistics_Enterprise_Agreement.txt
06_LumenWorks_Service_Agreement.txt
👥 Customer-Specific Rules
Northstar Logistics

Account:

ACCT-001

Key rules:

P1 SLA: 15 minutes, 24x7
P2 SLA: 1 hour
P3 SLA: 8 business hours

BOOKED shipment:
Can be cancelled before pickup with no cancellation fee.

Monthly service-credit cap:
INR 5,000
LumenWorks

Account:

ACCT-002

Key rules:

P1 SLA: 2 business hours
P2 SLA: 4 business hours
P3 SLA: 2 business days

Failed-pickup credit:
INR 300 when applicable
🧪 Testing

The project includes regression, edge-case, and safety tests.

Final assessment tests

The following functionality was tested:

✅ Northstar cancellation
✅ LumenWorks cancellation
✅ Northstar P1 SLA
✅ LumenWorks P2 SLA
✅ Northstar SLA breach
✅ LumenWorks SLA breach
✅ KI-208 large CSV issue
✅ KI-211 SwiftShip issue
✅ Beacon Retail cancellation
Edge-case tests
✅ Current policy precedence
✅ LumenWorks service-credit safety
✅ Northstar cancellation override
✅ Product known issue retrieval
✅ Missing-information safety
Final safety tests
✅ Deprecated policy protection
✅ Missing information handling
✅ Customer agreement override
✅ LumenWorks SLA override
✅ KI-208 known issue detection
📈 Final Assessment Status
Knowledge Base              PASS
Document Retrieval           PASS
Deprecated Policy Filter     PASS
Source Precedence            PASS
Cancellation Engine          PASS
Service Credit Engine        PASS
SLA Engine                   PASS
SLA Breach Engine            PASS
Intent Detection             PASS
Product Issue Detection      PASS
Customer Overrides            PASS
Safety Handling               PASS
Regression Tests              PASS
Final Safety Tests            PASS
Overall
STATUS: READY FOR SUBMISSION
🤖 LLM Component

An optional OpenAI-based response-generation component was prepared for natural-language answer generation.

During final testing, the API quota was unavailable, so the deterministic/rule-based agent and retrieval components were validated independently.

The core assessment functionality does not depend on an active LLM API call.

📁 Project Structure
ParcelPilot_AI_Agent_Final/
│
├── README.md
│
├── data/
│   └── ParcelPilot_Assessment_Data.xlsx
│
├── vector_store/
│   ├── parcelpilot_faiss.index
│   └── parcelpilot_chunks.pkl
│
└── knowledge_base/
    ├── 01_Support_Policy_v3_CURRENT.txt
    ├── 02_Support_Policy_v2_DEPRECATED.txt
    ├── 03_Cancellation_and_Service_Credit_SOP_v4.txt
    ├── 04_Product_Operations_Guide_and_Known_Issues.txt
    ├── 05_Northstar_Logistics_Enterprise_Agreement.txt
    └── 06_LumenWorks_Service_Agreement.txt
🛠️ Technologies
Python
Pandas
FAISS
Vector Search
Natural Language Processing
Rule-Based Decision Engines
Knowledge-Base Retrieval
Google Colab
OpenAI API (optional)
▶️ Running the Project

The project was developed and tested in Google Colab.

1. Open the notebook

Open the ParcelPilot project notebook in Google Colab.

2. Load the dataset

The project uses:

ParcelPilot_Assessment_Data.xlsx
3. Load the knowledge base

The knowledge-base documents are stored under:

knowledge_base/
4. Load the vector store
vector_store/parcelpilot_faiss.index
vector_store/parcelpilot_chunks.pkl
5. Run the agent tests

Run the assessment and safety test cells to verify:

Cancellation
Service credits
SLA
SLA breach
Knowledge retrieval
Intent detection
Product issues
Safety handling
🎥 Demo

The demo demonstrates:

Northstar cancellation
LumenWorks SLA override
SLA breach detection
KI-208 product issue retrieval
KI-211 SwiftShip issue detection
Missing-information safety handling
Final safety tests
🔐 Safety Principles

The system follows several safety principles:

Prefer signed customer agreements over default policies
Use only current authoritative policies
Exclude deprecated policies from authoritative retrieval
Do not guess when critical information is missing
Identify uncertainty before state-changing actions
Recommend escalation when an SLA is breached
Provide the source used for important decisions
👨‍💻 Author

Khalil Ullah

AI / ML Engineer

This project was developed as part of the ParcelPilot AI Agent Assessment.


### GitHub par kya upload karein

Aapke GitHub repository mein ideally ye structure ho:

```text
ParcelPilot-AI-Agent/
│
├── README.md
├── data/
│   └── ParcelPilot_Assessment_Data.xlsx
├── vector_store/
│   ├── parcelpilot_faiss.index
│   └── parcelpilot_chunks.pkl
└── knowledge_base/
    ├── 01_Support_Policy_v3_CURRENT.txt
    ├── 02_Support_Policy_v2_DEPRECATED.txt
    ├── 03_Cancellation_and_Service_Credit_SOP_v4.txt
    ├── 04_Product_Operations_Guide_and_Known_Issues.txt
    ├── 05_Northstar_Logistics_Enterprise_Agreement.txt
    └── 06_LumenWorks_Service_Agreement.txt
