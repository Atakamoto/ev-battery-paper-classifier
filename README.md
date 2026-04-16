# EV Battery Paper Classifier

Automates the classification of academic papers on EV battery degradation using a local large language model (Qwen via Ollama).

---

## Overview

This project processes research papers (PDFs) and extracts structured information about:

* Battery types
* Failure mechanisms
* Inducing conditions
* Key degradation findings

The goal is to convert unstructured research literature into a structured dataset for analysis.

---

## How It Works

```
PDFs → Text Extraction → LLM (Qwen via Ollama) → Structured JSON Output
```

1. PDFs are read from a local folder
2. Text is extracted using PyMuPDF
3. The text is sent to a local LLM (Qwen)
4. The model returns structured JSON classifications
5. Results are saved per paper and combined into a dataset

---

## Project Structure

```
ev-battery-paper-classifier/
│
├── data/                # Input PDFs (not tracked)
│
├── outputs/             # Model outputs (not tracked)
│
├── classify_papers.py   # Main pipeline script
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Setup

### 1. Clone the repo

```
git clone https://github.com/Atakamoto/ev-battery-paper-classifier.git
cd ev-battery-paper-classifier
```

### 2. Create environment

```
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Install Ollama

Download Ollama from:
https://ollama.com

Then install the model:

```
ollama run qwen2.5:7b
```

---

## Running the Pipeline

1. Add PDFs to:

   data/

2. Run:

   python classify_papers.py

---

## Output

Individual results:

```
outputs/<paper_name>.json
```

Combined results:

```
results.json
```

---

## Output Format

Example structure:

```
{
  "battery_types": [],
  "failure_modes": [],
  "inducing_conditions": {
    "operational": [],
    "environmental": [],
    "mechanical": [],
    "extreme": []
  },
  "key_findings": [],
  "confidence": "high | medium | low",
  "notes": ""
}
```

---


