<h1> 🤖 AI Healthcare Support Agent </h1>

### **Khan Md Shibli Nomani**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/khan-md-shibli-nomani-45445612b/)  [![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black?logo=github)](https://github.com/Shibli-Nomani)  [![ORCID](https://img.shields.io/badge/ORCID-0009--0001--0867--5817-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0001-0867-5817)

# 1. Introduction
## 1.1 Overview:
The AI Healthcare Support Agent (AI-HSA) is an intelligent, scalable system designed to manage high-volume patient interactions across web, mobile, and voice channels. Leveraging advanced NLP and large language models, the system interprets natural language queries, retrieves relevant medical information, executes routine healthcare tasks, and seamlessly escalates complex cases to human staff. It ensures uninterrupted service while maintaining strict compliance with healthcare data privacy standards.

## 1.2  Objectives:
- Understand patient inquiries rapidly and  accurately and in real time using natural language understanding.
- Automate routine healthcare operations including appointment scheduling, prescription refills, insurance verification, and general medical guidance.
- Maintain multi-turn conversation context for personalized, coherent patient support.
- Seamlessly escalate complex or sensitive cases to human agents with full context.
- Ensure high scalability, concurrency handling, reliability, and strict compliance with healthcare privacy regulations.

### 1.3 Key Goals: 
- **Intelligent Patient Interaction:** Enable real-time, context-aware, multi-channel communication for personalized patient support and natural-language-based medical related general information medical queries..
- **Knowledge-Driven Automation:**
  - **External Knowledge Sources:** Retrieve, summarize, and integrate trusted academic and medical sources (PubMed, WHO, ClinicalTrials) to answer general medical and research-based queries. Ensure traceability and citation-based factual accuracy.
  - **Internal Healthcare Operations:** Access internal knowledge bases, patient records, and clinic systems to automate operational tasks such as appointment scheduling, prescription refills, and insurance eligibility verification.
Operational Efficiency: Minimize human workload while ensuring accurate, high-quality service delivery.
- **Security & Compliance:** Design with strict adherence to HIPAA-like privacy standards, data protection regulations, modularity, observability, and security.
- **Scalability & Performance:** Maintain low latency, cost efficiency, and reliability while supporting large-scale concurrent queries.

# 2. System Architecture Overview
The AI Healthcare Support Agent uses a modular, multi-layer architecture, combining LLM orchestration (via LangGraph) with external and internal knowledge retrieval. It ensures secure, API-driven communication and enables scalability, maintainability, and strict compliance with healthcare data privacy standards.

## 2.1 High-Level Architecture (HLD)
<h3>System Layer</h3>

**1. Presentation Layer**

  - **Patient Interfaces:**
      1. Chatbot interface for submitting queries and receiving real-time responses.
      2. Web/mobile dashboard to view appointment details, prescription refill status, insurance eligibility, and other personalized information.
  - **Human Agent Interfaces:**
      1. Agent dashboard to monitor ongoing conversations, manage escalated queries, and provide human support when needed.
  - **Admin Interfaces:**
      1. Admin dashboard for system monitoring, analytics, and management of knowledge bases or operational workflows.
  - **Multi-Channel Support:** Web, mobile apps, and voice assistants for real-time, context-aware interaction.
  - **Communication:** Interacts via Secure REST APIs 

**2. Application Layer**
   - Built with FastAPI or equivalent for API management.
   - Uses a LangGraph-based orchestrator to manage agent workflows including query understanding, external/internal knowledge retrieval, and task automation.

**3. Data Layer**
  - MongoDB: Store metadata, logs, and query history.
  - ChromaDB (Vector DB): Store embedding of  medical literature, FAQs, or internal documents
  - MySQL: Store patient records, clinic schedules, prescriptions, and insurance data for automated tasks.
  - External API Connectors: PubMed, WHO, ClinicalTrials.gov

**4. Model Layer**
  - Quantized LLMs (e.g., Qwen 3B, LLaMA 3B) for summarization, response generation, and context-aware reasoning.
  - Embedding models (e.g., Gemini) for text-to-vector conversion and semantic search.
  - Fine-tuned LLM (e.g., Qwen 3B, LLaMA 3B) and NLU model (e.g., Rasa NLU) for automated operational actions like scheduling and prescription handling.
  - NER-based PHI detection using spaCy + medSpaCy to ensure patient data safety and HIPAA-like compliance..
  - Heuristic or scoring models for factual accuracy and relevance ranking.

**5. Observability & Security Layer**
  - Observability: LangFuse for trace and latency monitoring
  - Prometheus & Grafana for system metrics and performance dashboards..
  - Security & Compliance: Encryption, role-based access control, and adherence to HIPAA-like privacy standards to ensure safe, compliant operations.

## 2.2 Major Components and Their Roles

| Problem / Need                 | Component                                                                 | Purpose / Description                                                                                   |
|--------------------------------|---------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| User query submission           | Patient Interface (Chatbot, Voice Assistants, Web, Mobile)               | Allows users to submit medical queries or request services.                                             |
| Request routing & authentication | API Gateway / Backend (FastAPI)                                           | Validates authentication and routes requests to the orchestrator.                                      |
| Query understanding             | Orchestrator: Intent Detection                                           | Identifies user intent (query, scheduling, prescription, insurance).                                    |
| Reliable retrieval              | Orchestrator: Internal DBs (MongoDB), Vector Storage (ChromaDB), External Knowledge Sources | Fetches data from internal DBs, performs semantic search in ChromaDB, and queries external sources.   |
| Document ranking & filtering    | Orchestrator: Ranker                                                     | Filters and ranks documents for relevance and accuracy.                                                 |
| Automated operations            | MySQL DB + Fine-tuned Models (Qwen 3B, LLaMA 3B) + NLU Models (Rasa NLU) | Automates scheduling, prescriptions, and insurance actions.                                             |
| Knowledge synthesis             | LLM Summarizer (Qwen 3B, LLaMA 3B)                                       | Summarizes and reasons over retrieved data for concise outputs.                                        |
| Factual accuracy & privacy      | Heuristic Scoring + PHI Detection (SpaCy + medSpaCy)                     | Ensures factual accuracy and HIPAA compliance.                                                          |
| Response delivery & automation  | Patient Interface + Admin & Human Agent Dashboards                        | Returns responses and executes automated actions; dashboards allow monitoring and intervention (~10 seconds). |
| Traceability & monitoring       | LangFuse + Prometheus/Grafana + Security Checks                           | Logs transactions, monitors performance, and enforces security and compliance.                           |

## 2.3 High-Level System Flow
1. A user interacts with the Patient Interface (Chatbot, Voice Assistants, Web, Mobile) to submit a general medical query or request a service.
2. The API Gateway / backend validates authentication and routes the request.
3. The orchestrator performs:
   - Detects user intent.
   - Retrieves relevant information from internal databases (MongoDB), vector storage (ChromaDB), and external knowledge sources.
   - Performs document ranking and filtering.
4. If the query involves automated operations such as scheduling appointments, processing prescriptions, or handling insurance requests, the system triggers these actions automatically using MySQL databases, fine-tuned models (e.g., Qwen 3B, LLaMA 3B), and NLU models (e.g., Rasa NLU).
5. LLMs (Qwen 3B, LLaMA 3B) summarize and reason over retrieved data.
6. Heuristic scoring and PHI detection (spaCy + medSpaCy) ensure factual accuracy and privacy compliance.
7. The summarizer produces a concise, citation-backed output for the user.
8. The response is returned to the user within approximately 10 seconds.
9. All transactions are logged in LangFuse for traceability, with monitoring via Prometheus/Grafana and security/compliance checks (encryption, RBAC, HIPAA standards) applied.

## 2.4 High Level Recommendation

| Aspect                     | Recommendation                                                                                                                                                   |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Interaction                | Multi-channel, context-aware patient interfaces (chatbot, web, mobile, voice)                                                                                    |
| Knowledge Integration      | Hybrid retrieval from internal DBs (MongoDB/MySQL) and external sources (PubMed, WHO, ClinicalTrials); vectorized search via ChromaDB and embeddings with Gemini |
| Automation                 | Fine-tuned LLMs (Qwen 3B, LLaMA 3B) + NLU models (Rasa NLU) for operational tasks                                                                                |
| Accuracy & Compliance      | PHI detection, heuristic scoring, encryption, HIPAA-like standards                                                                                               |
| Observability & Monitoring | LangFuse, Prometheus, Grafana for traceability, latency, and performance dashboards                                                                              |
| Scalability & Performance  | Low-latency, cost-efficient, reliable system for large-scale concurrent queries                                                                                  |

## 2.5 High Level Diagram 

```mermaid
flowchart LR
%% ---------- Presentation Layer ----------
subgraph L1
direction LR
L1Title[🖥️ Presentation Layer]
P1[💬 Patient Interface: Chatbot, Voice, Web, Mobile Dashboard view appointments, prescriptions, insurance info]
P2[👩‍⚕️ Human Agent Dashboard monitor and manage escalated queries]
P3[🧑‍💼 Admin Dashboard analytics, knowledge base, workflow control]
end
L1Title --> P1
L1Title --> P2
L1Title --> P3

%% ---------- Application Layer ----------
subgraph L2
direction LR
L2Title[⚙️ Application Layer]
A1[FastAPI Backend API routing and orchestration]
A2[LangGraph Orchestrator query handling, knowledge retrieval, automation]
A3[Secure REST APIs communication between layers]
end
L2Title --> A1
L2Title --> A2
L2Title --> A3

%% ---------- Data & Knowledge Layer ----------
subgraph L3
direction LR
L3Title[🗄️ Data & Knowledge Layer]
D1[Internal Databases: patient records, schedules, prescriptions, insurance]
D2[Vector & Metadata Storage: ChromaDB, MongoDB]
D3[External Knowledge: PubMed, WHO, ClinicalTrials]
end
L3Title --> D1
L3Title --> D2
L3Title --> D3

%% ---------- Model Layer ----------
subgraph L4
direction LR
L4Title[🤖 Model Layer]
M1[LLMs: Qwen 3B, LLaMA 3B summarization, reasoning, response generation]
M2[NLU Models: Rasa NLU automate scheduling and prescriptions]
M3[PHI Detection: spaCy, medSpaCy privacy, HIPAA compliance]
M4[Heuristic Scoring: factual accuracy, ranking]
end
L4Title --> M1
L4Title --> M2
L4Title --> M3
L4Title --> M4

%% ---------- Observability and Security Layer ----------
subgraph L5
direction LR
L5Title[🔍 Observability & Security Layer]
S1[Monitoring: LangFuse, Prometheus, Grafana]
S2[Security & Compliance: encryption, RBAC, HIPAA standards]
end
L5Title --> S1
L5Title --> S2

%% ---------- Layer Connections ----------
L1 --> L2 --> L3 --> L4 --> L5

%% ---------- Styles ----------
classDef L1 fill:#DBEAFE,stroke:#3B82F6,color:#000;
classDef L2 fill:#E5E7EB,stroke:#6B7280,color:#000;
classDef L3 fill:#DCFCE7,stroke:#22C55E,color:#000;
classDef L4 fill:#FEF9C3,stroke:#F59E0B,color:#000;
classDef L5 fill:#FCE7F3,stroke:#DB2777,color:#000;

class L1 L1
class L2 L2
class L3 L3
class L4 L4
class L5 L5
```
# 3. Low-Level Design (LDD) 

## 3.1 API Endpoints and Purpose
| Endpoint                | Method | Description                                                                 | Target Latency |
| ----------------------- | ------ | --------------------------------------------------------------------------- | -------------- |
| /v1/patient/query       | POST   | Accepts patient queries or service requests.                                | ≤ 8 s          |
| /v1/orchestrator/intent | POST   | Detects and classifies intent (query, scheduling, prescription, insurance). | ≤ 2 s          |
| /v1/query/sources       | GET    | Returns list of connected external sources (PubMed, WHO).                   | ≤ 1 s          |
| /v1/data/retrieve       | POST   | Retrieves relevant data from internal and external sources.                 | ≤ 3 s          |
| /v1/llm/summarize       | POST   | Generates factual, privacy-compliant summaries.                             | ≤ 2 s          |
| /v1/automation/execute  | POST   | Automates scheduling, prescription, and insurance actions.                  | ≤ 2 s          |
| /v1/system/health       | GET    | Returns system and dependency health status.                                | ≤ 0.5 s        |

## 3.2 Sequence Diagram
### 3.2.1 Schedule Appointment Inquiry
```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontSize": "24px",
    "fontFamily": "Inter, sans-serif"
  }
}}%%

sequenceDiagram
    autonumber
    participant U as 👤 User (Patient)
    participant PI as 💬 Patient Interface (Chatbot / Web / Mobile)
    participant API as ⚙️ FastAPI Gateway
    participant ORC as 🧭 LangGraph Orchestrator
    participant DB as 🗄️ MySQL + MongoDB
    participant NLU as 🧠 Rasa NLU
    participant LLM as 🤖 LLM (Qwen 3B / LLaMA 3B)
    participant MON as 🔍 LangFuse / Prometheus / Grafana

    U->>PI: Requests appointment scheduling
    PI->>API: Sends request for authentication & routing
    API->>ORC: Forwards validated query
    ORC->>NLU: Detects intent (scheduling)
    ORC->>DB: Checks doctor availability & patient records
    ORC->>LLM: Generates confirmation and message draft
    LLM-->>ORC: Returns natural-language summary
    ORC->>DB: Updates MySQL (appointment details)
    ORC-->>API: Sends structured response
    API-->>PI: Displays confirmed appointment
    PI-->>U: Confirms schedule (time/date)
    ORC-->>MON: Logs trace & latency metrics

```
### 3.2.2  Prescription Refill Request
```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontSize": "24px",
    "fontFamily": "Inter, sans-serif"
  }
}}%%

sequenceDiagram
    autonumber
    participant U as 👤 User (Patient)
    participant PI as 💬 Patient Interface (Chatbot / Web / Mobile)
    participant API as ⚙️ FastAPI Gateway
    participant ORC as 🧭 LangGraph Orchestrator
    participant DB as 🗄️ MySQL + MongoDB (Prescriptions)
    participant NLU as 🧠 Rasa NLU
    participant LLM as 🤖 LLM (Qwen 3B / LLaMA 3B)
    participant SEC as 🛡️ PHI Detection (SpaCy + medSpaCy)
    participant MON as 🔍 LangFuse / Prometheus / Grafana

    U->>PI: Requests prescription refill
    PI->>API: Sends refill request
    API->>ORC: Routes to orchestrator
    ORC->>NLU: Identifies refill intent
    ORC->>DB: Validates prescription history
    ORC->>SEC: Performs PHI and privacy compliance check
    ORC->>LLM: Drafts refill confirmation and dosage summary
    LLM-->>ORC: Returns human-readable message
    ORC->>DB: Updates refill transaction in MySQL
    ORC-->>API: Returns final confirmation
    API-->>PI: Displays refill confirmation to user
    ORC-->>MON: Logs transaction & metrics


```
### 3.2.3  General Medical Advice Query

```mermaid

sequenceDiagram
    autonumber
    participant U as 👤 User (Patient)
    participant PI as 💬 Patient Interface (Chatbot / Web / Mobile)
    participant API as ⚙️ FastAPI Gateway
    participant ORC as 🧭 LangGraph Orchestrator
    participant VDB as 🧩 Vector DB (ChromaDB)
    participant EXT as 🌐 External Sources (PubMed / WHO / ClinicalTrials)
    participant LLM as 🤖 LLM (Qwen 3B / LLaMA 3B)
    participant RANK as 🪄 Ranker + Heuristic Scoring
    participant MON as 🔍 LangFuse / Prometheus / Grafana

    U->>PI: Asks “What are the latest findings on SGLT2 inhibitors?”
    PI->>API: Sends query request
    API->>ORC: Routes to orchestrator
    ORC->>VDB: Searches embeddings for related documents
    ORC->>EXT: Fetches top publications from external sources
    ORC->>RANK: Filters and ranks documents
    RANK-->>ORC: Returns top results
    ORC->>LLM: Summarizes results with citations
    LLM-->>ORC: Provides concise medical summary
    ORC-->>API: Sends summarized, factual response
    API-->>PI: Displays answer to user (~8–10s)
    ORC-->>MON: Logs performance and compliance metrics

```
## 3.3 Database Schema and Data Models

### 3.3.1. PatientContext (MongoDB)
| Field               | Type                      | Description                                |
| ------------------- | ------------------------- | ------------------------------------------ |
| patient_id          | UUID                      | Primary Key — unique patient identifier    |
| name                | String                    | Patient full name                          |
| gender              | Enum(Male, Female, Other) | Gender                                     |
| date_of_birth       | Date                      | Birth date                                 |
| contact             | JSON                      | Email, phone, address                      |
| medical_history     | JSON                      | Past conditions, allergies, chronic issues |
| current_medications | JSON                      | Active medications                         |
| preferences         | JSON                      | Preferred doctor, communication channel    |
| context_state       | JSON                      | Conversational or contextual memory cache  |
| last_interaction    | Datetime                  | Last recorded interaction timestamp        |

**Purpose:** <span style="color:blue">Maintains patient profile, preferences, and medical background for context-aware responses.</span>

### 3.3.2 PatientQuery (MongoDB)
| Field             | Type                                                        | Description                               |
| ----------------- | ----------------------------------------------------------- | ----------------------------------------- |
| query_id          | UUID                                                        | Primary Key — unique query identifier     |
| patient_id        | UUID                                                        | Reference Key → PatientContext.patient_id |
| query_text        | String                                                      | Original query or request                 |
| intent            | Enum(Query, Schedule, Prescription, Insurance, GeneralInfo) | Detected intent type                      |
| timestamp         | Datetime                                                    | Query submission time                     |
| status            | Enum(Pending, Processing, Completed, Failed)                | Current state of query                    |
| latency_breakdown | JSON                                                        | Optional latency record for observability |
| priority          | Enum(Normal, Urgent)                                        | Used for triage prioritization            |

**Purpose:** <span style="color:blue">Captures all user queries and intents linked to a patient for processing and tracking.</span>

### 3.3.3 MedicalDocument (MongoDB --> ChromaDB)

| Field        | Type                                          | Description                                                                  |
| ------------ | --------------------------------------------- | ---------------------------------------------------------------------------- |
| doc_id       | UUID                                          | Primary Key — unique document ID                                             |
| title        | String                                        | Medical paper or article title                                               |
| abstract     | Text                                          | Short abstract text                                                          |
| source       | Enum(PubMed, WHO, ClinicalTrials, InternalDB) | Source origin                                                                |
| embedding_id | UUID                                          | Reference to vector embedding in ChromaDB. Semantic embedding for retrieval. |
| trust_score  | Float                                         | Reliability score (0–1)                                                      |
| url          | String                                        | Reference link                                                               |
| last_updated | Datetime                                      | Data freshness indicator                                                     |

**Purpose:** <span style="color:blue">Stores and indexes documents for semantic search, retrieval, and ranking.</span>

### 3.3.4 AppointmentSchedule (MySQL)

| Field           | Type                                           | Description                                                                                 |
| --------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------- |
| appointment_id  | UUID                                           | Primary Key — unique appointment identifier                                                 |
| patient_id      | UUID                                           | Reference Key → PatientContext(patient_id)                                                  |
| doctor_id       | String                                         | Doctor identifier                                                                           |
| department      | String                                         | Doctor specialization or department                                                         |
| date_time       | Datetime                                       | Appointment date and time                                                                   |
| booking_channel | Enum(Chatbot, Mobile, Voice, Web)              | Channel used for booking                                                                    |
| status          | Enum(Confirmed, Pending, Cancelled, Completed) | Appointment state                                                                           |
| created_query   | UUID                                           | Reference Key → PatientQuery(query_id) — tracks which user query triggered this appointment |

**Purpose:** <span style="color:blue">Handles scheduling and appointment lifecycle for each patient. And it links to the user query that triggered it.</span>

**Relations:**<span style="color:#006A4E; font-family:'Roboto', sans-serif; font-weight:bold;">
PatientContext (1:N) → AppointmentSchedule
PatientQuery (1:N) → AppointmentSchedule
</span>

### 3.3.5 PrescriptionRecord (MySQL)
| Field           | Type                                     | Description                                                                          |
| --------------- | ---------------------------------------- | ------------------------------------------------------------------------------------ |
| prescription_id | UUID                                     | Primary Key                                                                          |
| patient_id      | UUID                                     | Reference Key → PatientContext(patient_id)                                           |
| query_id        | UUID                                     | Reference Key → PatientQuery(query_id) — trace back to the request that generated it |
| doctor_name     | String                                   | Prescribing doctor                                                                   |
| medication      | JSON                                     | Drug name, dosage, frequency                                                         |
| issue_date      | Date                                     | Date issued                                                                          |
| refill_count    | Integer                                  | Remaining refills                                                                    |
| status          | Enum(Active, Expired, Refilled, Revoked) | Prescription status                                                                  |
| verified_by     | String                                   | Verification (model or human agent)                                                  |

**Purpose:** <span style="color:blue">Tracks prescriptions, refills, and compliance checks.</span>

**Relations:**<span style="color:#006A4E; font-family:'Roboto', sans-serif; font-weight:bold;">
PatientContext (1:N) → PrescriptionRecord
PatientQuery (1:N) → PrescriptionRecord
</span>

### 3.3.6 InsuranceReport (MySQL)
| Field            | Type   | Description                                |
| ---------------- | ------ | ------------------------------------------ |
| insurance_id     | UUID   | Primary Key                                |
| patient_id       | UUID   | Reference Key → PatientContext(patient_id) |
| provider         | String | Insurance company                          |
| plan_name        | String | Plan type or coverage                      |
| coverage_details | JSON   | Coverage limits, deductible, co-pay info   |
| valid_from       | Date   | Policy start                               |
| valid_to         | Date   | Policy end                                 |
| status           | Enum   | Active, Expired, Suspended                 |

**Purpose:** <span style="color:blue">Stores patient insurance details for automated verification, claims, and coverage checks.</span>

**Relations:**<span style="color:#006A4E; font-family:'Roboto', sans-serif; font-weight:bold;">
PatientContext (1:N) → InsuranceReport
AutomationTransaction (1:N) → InsuranceReport
</span>

### 3.3.7 AutomationTransaction (MySQL)
| Field             | Type     | Description                                                                                                  |
| ----------------- | -------- | ------------------------------------------------------------------------------------------------------------ |
| transaction_id    | UUID     | Primary Key                                                                                                  |
| query_id          | UUID     | Reference Key → PatientQuery(query_id) — identifies which user action triggered the automation               |
| related_record_id | UUID     | Foreign Key → AppointmentSchedule(appointment_id) or PrescriptionRecord(prescription_id) depending on action |
| action_type       | Enum     | Schedule, Prescription, Insurance — Type of automation                                                       |
| model_used        | Enum     | Qwen3B, LLaMA3B, RasaNLU — AI model that performed the automation                                            |
| outcome           | Enum     | Success, Failure — Result status                                                                             |
| execution_time    | Float    | Processing time (seconds)                                                                                    |
| created_at        | Datetime | Time of execution                                                                                            |

**Purpose:** <span style="color:blue">Tracks automated actions executed by the system (appointments, prescriptions, insurance).</span>

**Relations:**<span style="color:#006A4E; font-family:'Roboto', sans-serif; font-weight:bold;">
PatientQuery (1:N) → AutomationTransaction
AppointmentSchedule / PrescriptionRecord (1:N) → AutomationTransaction
</span>

### 3.3.8 MonitoringLog (MySQL)
| Field             | Type     | Description                                                                                 |
| ----------------- | -------- | ------------------------------------------------------------------------------------------- |
| log_id            | UUID     | Primary Key                                                                                 |
| transaction_id    | UUID     | Foreign Key → AutomationTransaction(transaction_id) — ties monitoring metrics to automation |
| query_id          | UUID     | Reference Key → PatientQuery(query_id) — for traceability                                   |
| latency_total     | Float    | Total request latency                                                                       |
| component_latency | JSON     | Latency breakdown per module (NLU, LLM, DB, etc.)                                           |
| status_code       | Integer  | HTTP or API status code                                                                     |
| alert_triggered   | Boolean  | Flag if anomaly detected                                                                    |
| created_at        | Datetime | Timestamp                                                                                   |

**Purpose:** <span style="color:blue">Tracks latency, errors, and system health metrics; ensures observability and traceability.</span>

**Relations:**<span style="color:#006A4E; font-family:'Roboto', sans-serif; font-weight:bold;">
AutomationTransaction (1:N) → MonitoringLog
PatientQuery (1:N) → MonitoringLog
</span>

## 3.3.9 Relationship Diagram
```mermaid
%%{init: {"theme":"base", "themeVariables":{"primaryColor":"#b4f0f8ff","secondaryColor":"#b98c95ff","lineColor":"#992525ff","textColor":"#000000","fontSize":26}}}%%
classDiagram
    %% MongoDB Collections (Blue)
    class PatientContext {
        +🔑 UUID patient_id PK
        +String name
        +Enum gender
        +Date date_of_birth
        +JSON contact
        +JSON medical_history
        +JSON current_medications
        +JSON preferences
        +JSON context_state
        +Datetime last_interaction
    }

    class PatientQuery {
        +🔑 UUID query_id PK
        +📌 UUID patient_id RK
        +String query_text
        +Enum intent
        +Datetime timestamp
        +Enum status
        +JSON latency_breakdown
        +Enum priority
    }

    class MedicalDocument {
        +🔑 UUID doc_id PK
        +String title
        +Text abstract
        +Enum source
        + ✅ UUID embedding_id
        +Float trust_score
        +String url
        +Datetime last_updated
    }

    %% MySQL Tables (Green)
    class AppointmentSchedule {
        +🔑 UUID appointment_id PK
        +📌 UUID patient_id RK
        +String doctor_id
        +String department
        +Datetime date_time
        +Enum booking_channel
        +Enum status
        +📌 UUID created_query RK
    }

    class PrescriptionRecord {
        +🔑 UUID prescription_id PK
        +📌 UUID patient_id RK
        +📌 UUID query_id RK
        +String doctor_name
        +JSON medication
        +Date issue_date
        +Integer refill_count
        +Enum status
        +String verified_by
    }

    class InsuranceReport {
        +🔑 UUID insurance_id PK
        +📌 UUID patient_id RK
        +String provider
        +String plan_name
        +JSON coverage_details
        +Date valid_from
        +Date valid_to
        +Enum status
    }

    class AutomationTransaction {
        +🔑 UUID transaction_id PK
        +📌 UUID query_id RK
        +🔹 UUID related_record_id FK
        +Enum action_type
        +Enum model_used
        +Enum outcome
        +Float execution_time
        +Datetime created_at
        +🔹 UUID insurance_id FK
    }

    class MonitoringLog {
        +🔑 UUID log_id PK
        +🔹 UUID transaction_id FK
        +📌 UUID query_id RK
        +Float latency_total
        +JSON component_latency
        +Integer status_code
        +Boolean alert_triggered
        +Datetime created_at
    }

    %% Relationships with Column Names
    PatientContext "1" --> "0..*" PatientQuery : patient_id RK
    PatientContext "1" --> "0..*" AppointmentSchedule : patient_id RK
    PatientContext "1" --> "0..*" PrescriptionRecord : patient_id RK
    PatientContext "1" --> "0..*" InsuranceReport : patient_id RK

    PatientQuery "1" --> "0..*" AppointmentSchedule : created_query RK
    PatientQuery "1" --> "0..*" PrescriptionRecord : query_id RK
    PatientQuery "1" --> "0..*" AutomationTransaction : query_id RK
    PatientQuery "1" --> "0..*" MonitoringLog : query_id RK

    AppointmentSchedule "1" --> "0..*" AutomationTransaction : related_record_id FK
    PrescriptionRecord "1" --> "0..*" AutomationTransaction : related_record_id FK
    InsuranceReport "1" --> "0..*" AutomationTransaction : insurance_id FK
    AutomationTransaction "1" --> "0..*" MonitoringLog : transaction_id FK
```

## 3.4 API interface definitions (request/response formats)

### 3.4.1 API Endpoints Mapping with Databases

| **Endpoint**                  | **Method** | **Description**                                                                                               | **Primary Data Mapping**                                                                | **Target Latency** |
| ----------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------ |
| **`/v1/patient/query`**       | `POST`     | Accepts and logs patient service requests (appointment, prescription, insurance, or general medical queries). | `PatientContext`, `PatientQuery`                                                        | ≤ 8 s              |
| **`/v1/orchestrator/intent`** | `POST`     | Detects and classifies the query intent (e.g., scheduling, refill, insurance claim, medical info).            | `PatientQuery.intent`                                                                   | ≤ 2 s              |
| **`/v1/query/sources`**       | `GET`      | Retrieves list of integrated external data sources (PubMed, WHO, ClinicalTrials, etc.).                       | `MedicalDocument.source`                                                                | ≤ 1 s              |
| **`/v1/data/retrieve`**       | `POST`     | Retrieves and ranks relevant medical or contextual data from internal and external repositories.              | `MedicalDocument`, `PatientQuery`                                                       | ≤ 3 s              |
| **`/v1/llm/summarize`**       | `POST`     | Generates structured, privacy-compliant summaries using validated knowledge and contextual embeddings.        | `MedicalDocument`, (no DB write)                                                        | ≤ 2 s              |
| **`/v1/automation/execute`**  | `POST`     | Automates workflow actions — appointment scheduling, prescription refill, or insurance validation.            | `AutomationTransaction`, `AppointmentSchedule`, `PrescriptionRecord`, `InsuranceReport` | ≤ 2 s              |
| **`/v1/system/health`**       | `GET`      | Returns real-time system, latency, and dependency health metrics for monitoring.                              | `MonitoringLog`                                                                         | ≤ 0.5 s            |


###  3.4.2 API interface (request/response formats)

#### 🩺 1. Endpoint: /v1/patient/query : Schedule Appointment Inquiry

**Purpose:** Accepts user queries (appointment scheduling, prescription refill, medical advice, or insurance requests) and stores them in PatientQuery.

**Databases:** `PatientContext`, `PatientQuery`, `AppointmentSchedule`, `AutomationTransaction`, `MonitoringLog`

**Involved Endpoints:**

`/v1/orchestrator/intent` → Detects and classifies “Schedule Appointment Inquiry”.

`/v1/automation/execute` → Executes scheduling automation.

`/v1/system/health` → Ensures dependent microservices are available before commit.

**Query**
```json
{
  "patient_id": "PAT-3f8d77e1-cb59-4a89-9e76-f08c1234bbaf",
  "query": "I need a cardiology appointment next week.",
  "preferred_date": "2025-11-10",
  "department": "Cardiology",
  "booking_channel": "mobile_app"
}
```
**Response**
```json
{
  "appointment_id": "APT-948b2c9f-311a-4b82-9929-2d9cdb4a2147",
  "status": "Confirmed",
  "doctor_id": "DOC-412",
  "date_time": "2025-11-10T09:30:00Z",
  "linked_query": "QRY-772a8a11-2a7b-4b3a-89d1-84e18cc912ac",
  "transaction_ref": "TXN-78591c3a-1845-41a7-9f88-2b3fa9c4e3e2",
  "latency": {
    "total": 4.5,
    "intent_classification": 1.0,
    "context_retrieval": 1.2,
    "slot_filling": 1.2,
    "DB_write": 1.1
  },
  "timestamp": "2025-11-01T14:12:00Z"
}

```
#### 💊 2. Endpoint: /v1/patient/query : Prescription Refill Request

**Purpose:** Handles prescription refill requests and routes them for validation, verification, and confirmation.

**Databases:** `PatientContext`, `PatientQuery`, `PrescriptionRecord`, AutomationTransaction, MonitoringLog

**Involved Endpoints:**

`/v1/orchestrator/intent` → Detects “Prescription Refill Request” intent.

`/v1/data/retrieve` → Fetches previous prescription details.

`/v1/automation/execute` → Executes refill operation and logs automation.

`/v1/system/health` → Confirms connectivity with prescription validation service.

**Query**
```json
{
  "patient_id": "PAT-529b45ee-cb12-4d7a-92f2-f83a445fbb92",
  "query": "I need a refill for my diabetes medicine.",
  "medication": "Metformin 500mg",
  "preferred_pharmacy": "HealthPlus Pharmacy, Dhaka"
}

```
**Response**
```json
{
  "prescription_id": "PRC-62f93a4e-41c1-43af-b21b-bdfaa8a3f117",
  "status": "Approved",
  "doctor_name": "Dr. Afsana Rahman",
  "refill_count": 2,
  "verified_by": "AI_AuditModule",
  "linked_query": "QRY-0a5c2b19-23f3-4b2d-bb26-5ce1b5d1b8f1",
  "transaction_ref": "TXN-0918ac7f-0b72-4a6a-8ed8-dc4c6f18b339",
  "latency": {
    "total": 3.8,
    "intent_classification": 0.8,
    "data_retrieval": 1.3,
    "verification": 0.9,
    "DB_write": 0.8
  },
  "timestamp": "2025-11-01T15:22:00Z"
}
```
#### 🧠 3. Endpoint: /v1/patient/query : General Medical Advice Query

**Purpose:** Accepts general medical advice or symptom-related questions and retrieves validated summaries using LLM and trusted sources.

**Databases:** PatientContext, PatientQuery, MedicalDocument, MonitoringLog

**Involved Endpoints:**

`/v1/orchestrator/intent` → Detects “General Medical Advice Query”.

`/v1/query/sources` → Lists valid external sources (PubMed, WHO).

`/v1/data/retrieve` → Fetches semantically matched documents (vector DB - Chroma DB) from MedicalDocument.

`/v1/llm/summarize` → Generates factual, privacy-compliant summary.

`/v1/system/health` → Ensures source APIs and model endpoints are active.

**Query**
```json
{
  "patient_id": "PAT-1b7b4c2e-1cc4-4b21-bb32-a1c423d08ac2",
  "query": "What are the early symptoms of hypertension?",
  "preferred_response_format": "summary"
}

```
**Response**
```json
{
  "summary": "Early signs of hypertension include headaches, dizziness, blurred vision, and chest discomfort. Regular blood pressure checks are advised for adults over 30.",
  "citations": [
    {"source": "PubMed", "id": "PMID:3928745"},
    {"source": "WHO", "id": "WHO-GUIDE-2025-HTN"}
  ],
  "confidence": 0.94,
  "linked_query": "QRY-2a9a6b91-7b9c-4ad1-921d-77b91c1123f0",
  "latency": {
    "total": 5.1,
    "retrieval": 2.0,
    "inference": 2.5,
    "DB_write": 0.6
  },
  "timestamp": "2025-11-01T16:05:00Z"
}
```
## 3.5 Error Handling & Fallback Strategy

### 3.5.1 Error Handling Table

| Type                     | Handler                | Example Scenario                                   | System Behavior                                               |
| ------------------------ | ---------------------- | -------------------------------------------------- | ------------------------------------------------------------- |
| **Validation Error**     | `Pydantic`             | Missing `patient_id` or malformed payload          | Return `HTTP 400 (Bad Request)` with validation details       |
| **Business Logic Error** | `HTTPException`        | Appointment slot unavailable, prescription expired | Return `HTTP 422 (Unprocessable Entity)` with specific cause  |
| **Dependency Error**     | Retry logic / fallback | External API (WHO, PubMed) not reachable           | Retry (max 2 attempts) → Fallback to cached `MedicalDocument` |
| **Automation Error**     | Transaction + logging  | LLM timeout or DB insert failure                   | Rollback transaction → Log in `MonitoringLog`                 |
| **System Error**         | Exception middleware   | Unexpected server or model crash                   | Return `HTTP 500` with trace ID for debugging                |

### 3.5.2 Fallback Strategy

| Component / Step            | Fallback Strategy                            | Notes / Behavior                                                    |
| --------------------------- | -------------------------------------------- | ------------------------------------------------------------------- |
| **Patient Query Storage**   | Retry DB insert 1–2 times                    | If failed → log in `MonitoringLog` and return error response        |
| **Intent Detection (NLU)**  | Use default intent `GeneralInfo`             | Ensures query processing continues without crashing                 |
| **External Data Retrieval** | Retry external API (WHO, PubMed) max 2 times | If unreachable → use cached `MedicalDocument` from MongoDB/ChromaDB |
| **LLM Summarization**       | Switch to alternative model / cached summary | If timeout or failure → return last valid summary                   |
| **Automation Execution**    | Rollback transaction / partial execution     | Log failure in `AutomationTransaction` & `MonitoringLog`            |
| **System Health Checks**    | Return degraded mode info                    | Partial functionality allowed; alert triggered for ops              |

## 3.6 Security & access control considerations

| Aspect                        | Implementation / Controls                                         | Notes / Behavior                                                                                  |
|-------------------------------|-------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Authentication                | OAuth2 / JWT tokens                                               | Validate every request from all sources (Chatbot, Voice, Web, Mobile); token expiry and refresh handled |
| Authorization                 | Role-based access control (RBAC)                                  | Roles: Patient, Doctor, Admin; restrict endpoints accordingly                                     |
| Data Privacy & Encryption      | PII / PHI encryption (AES-256 at rest, TLS 1.2+ in transit)      | Protects PII/PHI in transit and storage across all databases and sources. Ensures HIPAA/GDPR compliance; all API endpoints served over HTTPS |
| API Transport Security         | HTTPS / TLS                                                       | All interfaces (Chatbot, Web, Mobile, Voice) use HTTPS                                           |
| Input Validation               | Pydantic schemas, length checks, enum constraints                | Prevents injection attacks and malformed requests                                                |
| Database Security - MySQL      | Encrypted connections, user privileges, regular backups          | Protects sensitive patient, query, and transaction data                                         |
| Database Security - MongoDB    | TLS, role-based access control, field-level encryption           | Protects patient context, queries, and document embeddings metadata                              |
| Database Security - ChromaDB   | TLS, access control, encrypted vectors                            | Ensures secure storage of embeddings and metadata                                               |
| API Rate Limiting              | FastAPI middleware or API gateway                                  | Protects against abuse and DDoS attacks                                                        |
| Audit Logging                  | MonitoringLog + access logs                                       | Tracks who accessed what, when, and from which interface                                        |
| Secrets Management             | Environment variables or secure vaults (e.g., HashiCorp Vault)  | Secure storage of DB credentials, API keys, and model keys                                       |
| Dependency Security            | Validate external sources and libraries                           | Ensure patched, signed, and trusted dependencies                                               |
| Fallback & Safe Mode           | Limited functionality if critical security component fails       | Avoids exposing sensitive data during system degradation                                        |


## 3.7 Performance and Scalability Considerations

| Metric                        | Target / Benchmark                               | Tool / Methodology                                     |
| ----------------------------- | ------------------------------------------------ | ------------------------------------------------------ |
| Average latency               | ≤ Target Latency per endpoint (0.5–8 s)        | Prometheus, Grafana alerting                           |
| Concurrent requests           | ≥ 500 simultaneous API requests                 | Load testing with Locust or JMeter                     |
| Retrieval accuracy            | ≥ 85%                                           | Offline evaluation using test queries and embeddings  |
| Factuality / summary quality  | ≥ 0.9                                           | Human evaluation, automated checks on citations       |
| Error rate                    | ≤ 1%                                            | Grafana alerting, exception monitoring                |
| System throughput             | ≥ 1000 requests/sec                             | Load testing, horizontal scaling with FastAPI workers |
| Database query performance    | ≤ 100 ms per DB call                            | Index optimization, caching (Redis / in-memory cache) |
| Autoscaling responsiveness    | < 30s to scale new worker instances            | Kubernetes / cloud autoscaling metrics                |
| LLM inference latency         | ≤ 2 s                                           | GPU / CPU profiling, batch inference                  |
| Resource utilization          | CPU ≤ 70%, RAM ≤ 80%                            | Monitoring via Prometheus / Grafana                   |
| Data consistency              | Strong consistency for MySQL, eventual for MongoDB | Transaction management, replication lag checks       |
| Backup & recovery time        | < 10 min for critical DBs                       | Scheduled backups, incremental snapshots              |
| Logging and observability     | 100% request traceability                        | MonitoringLog, distributed tracing (OpenTelemetry)   |
| Model versioning & deployment | Seamless hot-reload of LLM models               | Docker, version-controlled endpoints                  |

# 4 Final Architecture Diagram

## 4.1 Coding Architecture Layers
```text
/src
├── api/
│   ├── controllers/         # Handles endpoint logic, input validation
│   └── routers/             # Route definitions (FastAPI routers)
├── application/
│   ├── services/            # Business logic and workflow services
│   └── orchestrator/        # LangGraph-based orchestration of LLMs, embeddings, automation
├── domain/
│   ├── models/              # Pydantic/ORM models
│   └── entities/            # Core domain entities like Patient, Appointment, Prescription
├── infrastructure/
│   ├── databases/           # MySQL, MongoDB, ChromaDB connectors
│   ├── external_connectors/ # PubMed, WHO, ClinicalTrials APIs
│   ├── embeddings/          # Vectorization pipelines
│   └── llm_clients/         # LLM inference clients (Qwen3B, LLaMA3B, Rasa NLU)
├── apps/                   # Web/Mobile dashboards, agent/admin dashboards
│   ├── frontend/            # React/Vue/Flutter components
│   └── templates/           # HTML/Jinja templates
├── monitoring/
│   └── observability/       # LangFuse, Prometheus, Grafana
├── security/
│   ├── auth/                # OAuth2, JWT token handling
│   ├── rbac/                # Role-based access control
│   └── encryption/          # Data encryption utilities
└── tests/                    # Unit, integration, and API tests
```
## 4.2 Summary Table
| Requirement                             | Covered in Directory                                                                               | Notes                                                                                                          |
| --------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Message routing layer**               | `api/controllers/` + `api/routers/`                                                                | Handles endpoints, routes, input validation, and message flow from all channels (Chatbot, Web, Mobile, Voice). |
| **NLP/LLM reasoning module**            | `application/orchestrator/` + `infrastructure/llm_clients/`                                        | Orchestrates LLMs, embeddings, NLU, summarization, and context-aware reasoning.                                |
| **Knowledge retrieval system**          | `infrastructure/databases/` + `infrastructure/external_connectors/` + `infrastructure/embeddings/` | Stores/retrieves patient info, medical documents, embeddings; integrates PubMed, WHO, ClinicalTrials.          |
| **Patient record / scheduling systems** | `domain/entities/` + `infrastructure/databases/`                                                   | Models and stores PatientContext, AppointmentSchedule, PrescriptionRecord, InsuranceReport.                    |
| **Human escalation route**              | `ui_ux/` (agent/admin dashboards)                                                                  | Human agents can monitor conversations, manage escalations, and intervene as needed.                           |
| **Logging and monitoring path**         | `monitoring/observability/`                                                                        | LangFuse, Prometheus, Grafana track system metrics, latency, and errors.                                       |

# 5. Assumptions & Constraints Document

## 5.1 External Dependencies

- PubMed, WHO, ClinicalTrials.gov APIs for medical knowledge.

- LLM models: Qwen 3B, LLaMA 3B, Rasa NLU for reasoning and automation.

- Vector DB: ChromaDB for embeddings and semantic search.

- Monitoring tools: LangFuse, Prometheus, Grafana.

## 5.2 Limitations

- LLM inference latency may vary with load.

- Automation depends on database consistency and availability.

- External APIs may have downtime or rate limits.

- Contextual understanding limited to stored patient data and embeddings.

## 5.3 Privacy & Compliance Considerations

- Patient PII/PHI encrypted at rest (AES-256) and in transit (TLS 1.2+).

- PHI detection and masking using spaCy + medSpaCy for HIPAA-like compliance.

- Role-based access control (RBAC) for endpoints.

- Multi-channel requests validated and logged.

### Disclaimer:
The database architectures, latency, and security measures are based on hypothetical or self-created assumptions. There is room for improvement and a more robust design for industrial-grade systems. Thank you.
