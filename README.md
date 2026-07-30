# 🎨 Agentic AI Document Processing System for Artwork Catalogue

## System Design Exercise

This repository presents the design of an **Agentic AI Document Processing System** capable of processing large artwork catalogue PDFs and extracting structured artwork information using a modular **Agentic AI architecture**.

Instead of relying on a single AI model, the proposed solution separates workflow orchestration from AI computation by introducing autonomous **Agents** and reusable **AI Skills**. The system also integrates **Human-in-the-Loop (HITL)** validation to improve the accuracy of extracted artwork information before storing approved records.

---

# 📌 Problem Statement

Artwork catalogues often contain dozens of pages consisting of artwork images, artist information, dimensions, medium, estimates, and descriptive text.

Manual extraction of this information is time-consuming, repetitive, and error-prone.

The proposed system automates this workflow while allowing a human reviewer to validate extracted information before it is stored in PostgreSQL.

---

# 🎯 Objectives

- Process large artwork catalogue PDFs
- Detect pages containing artwork entries
- Extract artwork images
- Extract artwork metadata
- Perform Human-in-the-Loop validation
- Store approved artwork records in PostgreSQL
- Maintain a modular and scalable Agentic AI architecture

---

# 🏗️ High-Level Architecture

![Architecture Diagram](diagrams/Architecture_Diagram.png)

**Figure 1:** High-Level Architecture of the Proposed Agentic AI System

---

# 🔄 Workflow

![Workflow Diagram](diagrams/Workflow_Diagram.png)

**Figure 2:** End-to-End Artwork Catalogue Processing Workflow

---

# 🧩 Overall Architecture

The system is organised into five logical layers.

| Layer | Responsibility |
|--------|----------------|
| User Layer | Upload artwork catalogue PDF |
| Agent Orchestration Layer | Coordinate complete workflow |
| AI Skills Layer | Execute reusable AI services |
| Human Review Layer | Review and approve extracted information |
| Storage Layer | Store PDFs, artwork images and approved metadata |

---

# 🤖 Agents

| Agent | Responsibility |
|--------|----------------|
| Document Intake Agent | Accept uploaded PDF and create processing job |
| Page Processing Agent | Split PDF and identify artwork pages |
| Extraction Agent | Coordinate OCR, metadata extraction and image extraction |
| Validation Agent | Validate extracted information |
| Human Review Agent | Present extracted information for review and approval |
| Persistence Agent | Store approved records in Amazon S3 and PostgreSQL |

---

# 🧠 AI Skills

| AI Skill | Purpose |
|----------|---------|
| OCR Skill | Extract text from artwork pages |
| Layout Detection Skill | Detect artwork regions |
| Metadata Extraction Skill | Extract artist, title, dimensions, medium and estimates |
| Image Extraction Skill | Crop artwork images |
| Entity Matching Skill | Standardise extracted entities |
| Confidence Scoring Skill | Evaluate extraction quality |

---

# 🔄 Processing Flow

```text
User Upload
      │
      ▼
Amazon S3
      │
      ▼
Document Intake Agent
      │
      ▼
Page Processing Agent
      │
      ▼
Extraction Agent
      │
      ▼
Validation Agent
      │
      ▼
Human Review (HITL)
      │
      ▼
Persistence Agent
      │
      ▼
Amazon S3 + PostgreSQL
```

---

# 💻 Technology Stack

| Component | Technology |
|------------|------------|
| Frontend | React |
| Backend | FastAPI |
| Agent Framework | LangGraph |
| OCR | Azure Document Intelligence |
| Metadata Extraction | GPT-4.1 (or equivalent) |
| Image Processing | OpenCV |
| Object Storage | Amazon S3 |
| Database | PostgreSQL |

---

# 📁 Repository Structure

```text
agentic-ai-document-processing/
│
├── diagrams/
│   ├── Architecture_Diagram.png
│   └── Workflow_Diagram.png
│
├── docs/
│   ├── Agentic_AI_Document_Processing_Design_Document.docx
│   └── Agentic_AI_Document_Processing_Design_Document.pdf
│
├── .gitignore
└── README.md
```

---

# 🚀 Future Enhancements

- Batch processing of multiple artwork catalogues
- Duplicate artwork detection
- Multilingual catalogue support
- Reviewer analytics dashboard
- Continuous learning from reviewer corrections
- Semantic artwork search using vector databases

---

# 📄 Documentation

The complete design document is available in the **docs** folder.

---

# 👨‍💻 Author

**Ashirvad Janardanan V**

B.Tech Computer Science Engineering (AI & ML)

System Design 