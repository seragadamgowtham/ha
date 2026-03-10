

---

# MedMap AI: Intelligent Medical Triage & Prescription System

MedMap AI is a full-stack Flask application designed to bridge the gap between patients and doctors using Local LLMs (Ollama). It automates symptom analysis, medicine extraction from documents, and intelligent prescription generation.

## 🚀 Features

* **AI Symptom Analysis:** Uses `llama3.2` to define medical conditions based on patient-provided symptoms.
* **OCR & Document Parsing:** Extract medicine details directly from PDFs or Images (JPG/PNG) using `pytesseract` and AI.
* **Intelligent Prescriptions:** Doctors can generate prescriptions with AI-verified safety checks and automated dosage instructions.
* **Dynamic Database:** Tracks patients, doctors, consultations, and a comprehensive medicine inventory using SQLite.
* **PDF Generation:** Automatically generates professional medical prescription reports with cost calculations and patient instructions.
* **Knowledge Base Integration:** Supports a training database to ground AI responses in specific medical documents.

---

## 🛠️ Tech Stack

* **Backend:** Python (Flask)
* **Database:** SQLite3
* **AI Engine:** Ollama (`llama3.2`)
* **OCR:** Tesseract OCR
* **PDF Handling:** PyPDF2 (Reading) & ReportLab (Generating)
* **Image Processing:** Pillow (PIL)

---

## 📋 Prerequisites

1. **Python 3.8+** installed.
2. **Ollama** installed and running locally.
* Pull the model: `ollama pull llama3.2`


3. **Tesseract OCR** installed on your system.
* *Windows:* Install via [UB-Mannheim](https://www.google.com/search?q=https://github.com/UB-Mannheim/tesseract/wiki).
* *Linux:* `sudo apt install tesseract-ocr`



---

## 🔧 Installation & Setup

1. **Clone the repository:**
```bash
git clone <your-repo-url>
cd medmap-ai

```


2. **Install Python dependencies:**
```bash
pip install flask requests PyPDF2 Pillow pytesseract reportlab

```


3. **Initialize Databases:**
The script automatically creates `medmap_ai.db` and `medmap_training.db` upon the first run.
4. **Run the Application:**
```bash
python app.py

```


The server will start at `http://127.0.0.1:5000`.

---

## 📁 Project Structure

```text
├── app.py                # Main Flask Application & API Routes
├── medmap_ai.db          # Primary Database (Patients, Meds, Rx)
├── medmap_training.db    # AI Training Context Database
├── static/
│   ├── medicine_photos/  # Uploaded medicine images
│   └── (CSS/JS files)
├── templates/
│   └── index.html        # Main Frontend UI
└── README.md             # Project Documentation

```

---

## 🔌 API Endpoints (Highlights)

| Endpoint | Method | Description |
| --- | --- | --- |
| `/api/patient/ask` | `POST` | Analyzes symptoms and returns a condition. |
| `/api/medicines/extract` | `POST` | Extracts medicine data from uploaded PDF/Images. |
| `/api/doctor/auto_fill` | `POST` | AI matches meds to condition with safety verification. |
To help you visualize the architecture of **MedMap AI**, here is a breakdown of the database schemas. Your code uses two SQLite databases: `medmap_ai.db` (for core operations) and `medmap_training.db` (for RAG/knowledge context).

---

## 📊 MedMap AI Database Schema (`medmap_ai.db`)

This database handles the relational data between patients, doctors, and the AI-driven prescription logic.

### 1. Patients & Doctors

These tables store basic profile information.

| Table | Columns | Purpose |
| --- | --- | --- |
| **`patients`** | `pid` (PK), `name` | Stores unique patient records. |
| **`doctors`** | `did` (PK), `name`, `specialization` | Stores healthcare provider details. |

### 2. Consultations & Prescriptions

The core workflow where symptoms are analyzed and converted into orders.

| Table | Columns | Relationship |
| --- | --- | --- |
| **`consultations`** | `cid` (PK), `pid` (FK), `symptoms`, `ai_situation`, `timestamp` | Links a patient to their specific medical complaint. |
| **`prescriptions`** | `id` (PK), `cid` (FK), `did` (FK), `doctor_notes`, `timestamp` | Links the consultation to the final doctor approval. |

### 3. Medicines & Inventory

The "Medical Brain" of the system.

| Table | Columns | Feature |
| --- | --- | --- |
| **`medicines`** | `mid` (PK), `disease`, `brand_name`, `generic_name`, `form`, `strength`, `cost`, `photo_path`, `count` | Global catalog of known drugs and their uses. |
| **`prescription_medicines`** | `id` (PK), `prescription_id` (FK), `mid` (FK), `frequency`, `duration_days`, `quantity`, `ai_report` | Junction table allowing multiple meds per prescription. |

---

## 🧠 Training Database (`medmap_training.db`)

This database acts as a **Vector-like Knowledge Store** for your AI. Before the AI answers a query, it pulls content from here to ensure it follows specific medical guidelines you've provided.

| Table | Columns | Description |
| --- | --- | --- |
| **`knowledge`** | `id` (PK), `filename`, `content`, `timestamp` | Stores raw text from uploaded medical PDFs or manuals to be used as LLM context. |

---

## 🛠️ Data Flow Visualization

1. **Patient** enters `symptoms` $\rightarrow$ Saved in `consultations`.
2. **AI** analyzes `symptoms` + `knowledge` $\rightarrow$ Generates `ai_situation`.
3. **Doctor** selects `medicines` $\rightarrow$ System checks `medicines` table for matches.
4. **AI** calculates `total_quantity` $\rightarrow$ Saved in `prescription_medicines`.
5. **Output** $\rightarrow$ A joined query fetches data from all tables to generate the **Prescription PDF**.

Would you like me to write a **SQL script** you can use to pre-populate the `medicines` table with some common data?
| `/api/prescriptions/<id>/pdf` | `GET` | Generates a downloadable PDF prescription. |

---

