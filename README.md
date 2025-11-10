# 🩺 Mediscan – Smart Medical Report Analyzer

**AI-powered medical report analysis with multi-specialty insights**  

Turn patient medical reports into actionable health insights using specialized AI agents for heart, mind, and lungs!  

---

## 🚀 Project Overview

**Mediscan** is a Python project that automatically analyzes patient reports using AI agents simulating healthcare professionals:

- **Cardiologist** – Detects subtle cardiac issues from ECG, blood tests, and echocardiograms.  
- **Psychologist** – Assesses mental health, identifying anxiety, depression, or trauma.  
- **Pulmonologist** – Evaluates respiratory health and lung function.  
- **Multidisciplinary Team (MDT)** – Combines all specialist reports for a comprehensive assessment.  

**Purpose:** Quickly provide doctors and healthcare professionals structured insights from complex patient data.

---

## 🛠 Tech Stack

| Layer | Technology / Library |
|-------|--------------------|
| Programming Language | Python 3.x |
| AI / LLM Framework | LangChain, ChatGroq |
| Model | LLaMA 3.3 70B Versatile |
| Environment Management | venv / Python virtual environment |
| Config & Secrets | python-dotenv |
| Deployment | Flask (optional for web interface) |

---

## 📁 Project Structure

mediscan/
│
├── Utils/
│ └── Agent.py # Core AI agent classes
├── Main.py # Entry point to run the analysis
├── Medical_Report.txt # Sample patient report
├── README.md # Project documentation
└── .gitignore # Ignored files (env, pycache, secrets)


---

## ⚡ Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/AyeshaAndleeb/smart-medical-report-analyzer.git
cd smart-medical-report-analyzer

## Set up Python environment
