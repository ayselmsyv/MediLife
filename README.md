
<div align="center">

# MediLife AI

### Your Intelligent Medication & Health Companion

*Because every dose matters.*

![Status](https://img.shields.io/badge/Status-Hackathon_MVP-059669?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-047857?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-059669?style=for-the-badge&logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_AI-065F46?style=for-the-badge&logo=googlegemini&logoColor=white)
![HealthTech](https://img.shields.io/badge/HealthTech-10B981?style=for-the-badge)
![Agentic AI](https://img.shields.io/badge/Agentic_AI-047857?style=for-the-badge)

**Smarter medication management. Better adherence. Healthier lives.**

</div>

---

## Overview

**MediLife AI** is an AI-powered medication management platform designed to help patients take their medications on time, monitor medication availability, and prevent unexpected medication shortages.

At its core is **Şəfa**, an intelligent Azerbaijani-language AI assistant that enables users to manage their daily medication routines through voice, text, and image-based interactions.

By combining multimodal AI, contextual intelligence, and automated medication management workflows, MediLife transforms traditional medication reminders into a proactive healthcare experience.

---

<img width="1354" height="965" alt="image" src="https://github.com/user-attachments/assets/58fa765e-83b0-4494-a8c3-cbae74715a8d" />


## Problem & Solution

Managing multiple medications can be challenging, particularly for elderly patients and individuals with chronic conditions.

| Problem | MediLife Solution |
|---|---|
| Forgotten medication doses | Smart medication reminders |
| Complex medication schedules | Interactive medication calendar |
| Unexpected medication shortages | Intelligent inventory monitoring |
| Difficult manual data entry | AI-powered medication scanner |
| Limited digital accessibility | Azerbaijani voice assistant |
| Delayed medication purchases | Smart refill and Auto-Pay workflows |

Our mission is to improve medication adherence while making everyday healthcare management simpler, smarter, and more accessible.

---

## Key Features

| Feature | Description |
|---|---|
| **Şəfa AI Assistant** | Natural voice and text interaction in Azerbaijani |
| **Smart Calendar** | Daily medication scheduling and tracking |
| **Medication Management** | Medication intake confirmation and progress tracking |
| **Smart Inventory** | Remaining medication quantity monitoring |
| **AI Scanner** | Image-based medication information extraction |
| **Mini RAG** | Context-aware AI responses |
| **Function Calling** | AI-driven application actions |
| **Smart Reminders** | Medication intake and refill notifications |
| **Pharmacy Integration** | Simulated medication purchasing workflow |
| **Auto-Pay** | Simulated automated medication purchases |

---

## Meet Şəfa

Şəfa is an action-oriented AI assistant designed to simplify medication management through natural conversations.

Users can interact with Şəfa in Azerbaijani:

> "Bu gün hansı dərmanlarımı qəbul etməliyəm?"

> "Amlodipin dərmanımı qəbul etdim."

> "Dərmanımdan neçə dənə qalıb?"

> "Növbəti dərmanımı nə vaxt qəbul etməliyəm?"

Unlike conventional chatbots, Şəfa is designed to understand user intentions, retrieve relevant contextual information, and trigger supported backend operations.

### Core Capabilities

- Natural language understanding
- Voice-based interaction
- Medication intake confirmation
- Context-aware responses
- Structured function execution
- Medication inventory queries
- Text-to-speech responses

---

## System Architecture

```mermaid
flowchart TD
    U[Patient] --> F[MediLife Web Application]
    F --> B[FastAPI Backend]
    B --> A[AI Orchestration Layer]

    A --> G[Google Gemini AI]
    A --> R[Mini RAG]
    A --> T[Function Calling]

    T --> M[Medication Management]
    T --> I[Inventory Monitoring]
    T --> P[Refill Management]

    M --> D[(Application Database)]
    I --> D
    P --> D

    G --> V[Voice and Text Response]
    V --> B

    classDef dark fill:#065F46,color:#ffffff,stroke:#047857
    classDef green fill:#059669,color:#ffffff,stroke:#047857
    classDef light fill:#D1FAE5,color:#064E3B,stroke:#10B981

    class U,F dark
    class B,A,G green
    class R,T,M,I,P,D,V light

    linkStyle default stroke:#059669,stroke-width:2px
```

The modular client-server architecture separates user interaction, AI orchestration, business logic, and application data, enabling independent improvements to each component.

---

## AI Intelligence Layer

### Multimodal AI

MediLife leverages Google Gemini's multimodal capabilities to process:

- Natural language text
- Voice recordings
- Medication packaging images
- Contextual medication information

### Mini Retrieval-Augmented Generation

A lightweight retrieval mechanism provides relevant knowledge to the AI assistant before response generation.

This approach improves contextual relevance and helps reduce unsupported AI responses.

### Function Calling

Structured function calling connects conversational intelligence with backend operations.

```mermaid
flowchart LR
    A[User Request] --> B[Gemini AI]
    B --> C{Action Required?}
    C -->|Yes| D[Backend Function]
    C -->|No| F[AI Response]
    D --> E[Data Update]
    E --> F
    F --> G[User Interface]

    classDef green fill:#059669,color:#ffffff,stroke:#047857
    classDef light fill:#D1FAE5,color:#064E3B,stroke:#10B981

    class A,B,G green
    class C,D,E,F light

    linkStyle default stroke:#059669,stroke-width:2px
```

### AI Model Strategy

The architecture supports configurable AI models and fallback mechanisms to improve service availability.

Alternative models can be selected when the primary model is unavailable or encounters service limitations.

Model availability depends on the configured Gemini API account.

---

## Voice Processing Pipeline

```mermaid
flowchart TD
    A[Microphone Input] --> B[Audio Processing]
    B --> C[Speech Understanding]
    C --> D[Intent Recognition]
    D --> E{Action Required?}
    E -->|Yes| F[Function Calling]
    E -->|No| G[Response Generation]
    F --> G
    G --> H[Text-to-Speech]
    H --> I[Şəfa Voice Response]

    classDef green fill:#059669,color:#ffffff,stroke:#047857
    classDef light fill:#D1FAE5,color:#064E3B,stroke:#10B981

    class A,D,I green
    class B,C,E,F,G,H light

    linkStyle default stroke:#059669,stroke-width:2px
```

The voice pipeline is designed to enable hands-free medication management and improve accessibility for users who may struggle with traditional digital interfaces.

---

## Technology Stack

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-065F46?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-047857?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-059669?style=for-the-badge&logo=javascript&logoColor=white)
![Python](https://img.shields.io/badge/Python-065F46?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-047857?style=for-the-badge&logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-059669?style=for-the-badge&logo=googlegemini&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-065F46?style=for-the-badge&logo=github&logoColor=white)
![Render](https://img.shields.io/badge/Render-047857?style=for-the-badge&logo=render&logoColor=white)

</div>

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, FastAPI, Uvicorn |
| AI Engine | Google Gemini API |
| AI Architecture | Multimodal AI, Mini RAG, Function Calling |
| Voice Processing | Speech Recognition, Text-to-Speech |
| Image Processing | Multimodal OCR |
| Communication | REST API, Browser Media APIs |
| Deployment | Render, GitHub |

---

## Getting Started

### Prerequisites

- Python
- Git
- Google Gemini API key
- Modern web browser
- Microphone access for voice interaction

### 1. Clone the repository

```bash
git clone <repository-url>
cd medilife-ai
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root.

```env
GEMINI_API_KEY=your_api_key_here
```

Obtain an API key from [Google AI Studio](https://aistudio.google.com/apikey).

Never commit API keys or sensitive credentials to GitHub.

### 5. Run the application

```bash
uvicorn main:app --reload
```

| Resource | URL |
|---|---|
| Web Application | http://localhost:8000 |
| Swagger API Documentation | http://localhost:8000/docs |
| ReDoc | http://localhost:8000/redoc |

---

## Deployment

The application can be deployed as a full-stack web service on Render.

**Build command:**

```bash
pip install -r requirements.txt
```

**Start command:**

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

Configure `GEMINI_API_KEY` in Render's Environment Variables section.

---

## Success Metrics

MediLife's primary success indicators focus on medication adherence and timely medication availability.

| KPI | Measurement |
|---|---|
| Medication Adherence Rate | Percentage of scheduled doses taken on time |
| Refill Completion Rate | Percentage of refills completed before depletion |
| Missed Dose Rate | Percentage of scheduled doses missed |
| Medication Shortage Rate | Frequency of unexpected medication shortages |
| Voice Task Success Rate | Percentage of successfully completed voice interactions |
| OCR Accuracy | Accuracy of extracted medication information |
| AI Response Latency | Time required to process user requests |

### Primary Success Metrics

```text
Medication Adherence Rate =
(On-time doses / Scheduled doses) × 100

Refill Completion Rate =
(Refills completed before depletion / Required refills) × 100
```

These metrics represent the proposed evaluation framework. Clinical effectiveness has not yet been independently validated.

---

## Innovation & Competitive Advantage

| Traditional Medication Apps | MediLife AI |
|---|---|
| Passive reminders | Action-oriented AI assistance |
| Manual medication tracking | Voice-assisted medication management |
| Fixed interaction methods | Voice, text, and image interaction |
| Manual refill planning | Proactive inventory monitoring |
| Generic chatbot responses | Context-aware AI responses |
| Limited local accessibility | Azerbaijani-language AI assistant |

MediLife aims to actively support the complete medication management journey rather than simply reminding users to take their medications.

---

## Future Roadmap

```mermaid
flowchart LR
    A[V0: Hackathon MVP] --> B[V1: Enhanced AI]
    B --> C[V2: Connected Healthcare]
    C --> D[V3: Intelligent Ecosystem]

    classDef green fill:#059669,color:#ffffff,stroke:#047857
    classDef light fill:#D1FAE5,color:#064E3B,stroke:#10B981

    class A green
    class B,C,D light

    linkStyle default stroke:#059669,stroke-width:2px
```

| Version | Development Focus |
|---|---|
| **V0 — Hackathon MVP** | Medication tracking, Şəfa, OCR, AI workflows and refill simulation |
| **V1 — Enhanced AI** | Improved voice accuracy, robust model fallback, secure authentication and personalized profiles |
| **V2 — Connected Healthcare** | Real pharmacy integrations, caregiver dashboards, advanced RAG and mobile application |
| **V3 — Intelligent Ecosystem** | Predictive adherence analytics, personalized healthcare intelligence and clinical evaluation |

---

## Responsible AI & Privacy

MediLife is designed as a medication management assistant, not a replacement for healthcare professionals.

- AI does not independently diagnose medical conditions or prescribe medications.
- Medication information extracted by AI requires user verification.
- Pharmacy and payment workflows are simulated in the current MVP.
- API credentials should be stored securely in backend environment variables.
- Real patient data requires production-level security and privacy controls.
- Clinical validation is required before real-world healthcare deployment.

---

## Team

**Project:** MediLife AI

**AI Assistant:** Şəfa

**Domain:** HealthTech, Artificial Intelligence, Digital Healthcare

**Development Stage:** Hackathon MVP

Developed with the vision of making intelligent healthcare accessible to everyone.

---

## References

- [Google Gemini API](https://ai.google.dev/gemini-api/docs)
- [Gemini Function Calling](https://ai.google.dev/gemini-api/docs/function-calling)
- [Gemini Audio Understanding](https://ai.google.dev/gemini-api/docs/audio)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Render Documentation](https://render.com/docs)

---

<div align="center">

## MediLife AI

**Because every dose matters.**

*Powered by Artificial Intelligence. Designed for Humans.*

![Healthcare](https://img.shields.io/badge/Healthcare_for_Everyone-065F46?style=for-the-badge)
![Made in Azerbaijan](https://img.shields.io/badge/Made_in-Azerbaijan-059669?style=for-the-badge)

</div>
