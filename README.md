# 🧠 NeuroTrace
### Explainable Multimodal Deep Learning for Early Screening and Severity Assessment of Parkinson's Disease

NeuroTrace is an academic research project that explores the use of multimodal artificial intelligence to support the early screening and severity assessment of Parkinson's disease.

The system analyzes three key modalities — **handwriting, speech, and gait** — to identify patterns associated with Parkinson's disease. It aims to combine these individual analyses through adaptive multimodal fusion while providing interpretable results.

NeuroTrace also aims to make neuroscience easier to understand through interactive 3D brain visualization, explaining how Parkinson's disease affects dopamine-producing neurons and brain pathways involved in movement control.

---

## 🎯 Project Objectives

- Explore early screening of Parkinson's disease using multiple data modalities.
- Develop deep learning models for handwriting, speech, and gait analysis.
- Implement adaptive multimodal fusion to combine available modality information.
- Incorporate explainable AI techniques to improve model interpretability.
- Explore severity-related patterns and their impact on daily activities.
- Provide an interactive educational visualization of Parkinson's-related changes in the brain.

## ✨ Key Features

### 1. Handwriting Analysis
Analyzes handwriting patterns, including spiral and wave drawings, to identify motor-related characteristics.

### 2. Speech Analysis
Examines speech and voice features to identify patterns potentially associated with Parkinson's disease.

### 3. Gait Analysis
Studies walking patterns and movement-related characteristics using gait data.

### 4. Adaptive Multimodal Fusion
Combines information from available modalities while considering input quality, modality availability, and prediction uncertainty.

### 5. Explainable AI
Aims to make model outputs more understandable by showing modality contributions and relevant input features.

### 6. Interactive 3D Brain Visualization
Provides an educational exploration of:
- Brain anatomy and movement-control pathways.
- Substantia nigra and dopamine-producing neurons.
- Dopamine signalling in healthy and Parkinson's-affected brains.
- How neurological changes relate to motor symptoms.

### 7. Severity Assessment
Explores indicators associated with symptom severity and functional impact. Model-estimated results are distinguished from clinical assessments.

---

## 🧠 Understanding Parkinson's Disease

Parkinson's disease is a progressive neurological disorder associated with the degeneration of dopamine-producing neurons, particularly in a brain region called the substantia nigra.

Reduced dopamine availability affects the basal ganglia circuits involved in movement regulation. This can contribute to symptoms such as:

- Resting tremor
- Bradykinesia (slowness of movement)
- Muscle rigidity
- Balance and gait difficulties
- Changes in handwriting and speech

NeuroTrace aims to connect these neurological concepts with its multimodal analysis through an interactive educational experience.

---

## ⚙️ System Overview

The proposed system follows a multimodal analysis pipeline:

1. Input collection — handwriting, speech, and gait data.
2. Preprocessing — modality-specific data preparation and quality checks.
3. Modality analysis — individual deep learning models process available inputs.
4. Adaptive fusion — available modality information is combined according to the implemented fusion strategy.
5. Explainability — interpretable information about model outputs is generated.
6. Result presentation — screening-related predictions, uncertainty and severity-related insights are displayed.

---

## 🛠️ Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Machine Learning | Scikit-learn |
| Deep Learning | Modality-specific deep learning frameworks |
| Backend | FastAPI |
| Frontend | React |
| Data Processing | NumPy, Pandas |
| Visualization | Three.js / React Three Fiber |
| Development | VS Code, Git, GitHub |

*The final technology list should reflect the libraries and frameworks actually used in the implementation.*

---

## 📂 Project Structure

The project is organized around modality-specific data processing and model development, a backend for inference, and a frontend for user interaction.

The exact directory structure will be documented as the implementation evolves.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11 or compatible version
- Node.js and npm
- Git
- VS Code (recommended)

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/NeuroTrace.git
cd NeuroTrace
```

Install the backend dependencies using the project's requirements file:

```bash
pip install -r requirements.txt
```

Install frontend dependencies from the frontend directory:

```bash
cd frontend
npm install
```

### Running the Application

Start the backend using the actual FastAPI application entry point configured in the project.

Start the frontend:

```bash
npm run dev
```

*Note: Update the commands above to match the actual folder names, application entry point, and scripts in the repository.*

---

## 🔬 Research Focus

NeuroTrace focuses on exploring:

- Quality-aware multimodal learning.
- Adaptive fusion of heterogeneous data.
- Handling missing or unavailable modalities.
- Explainability of multimodal predictions.
- Uncertainty-aware screening support.
- The relationship between neurological changes and observable motor symptoms.

The research aims to distinguish model predictions from clinically established diagnosis and severity assessment.

---

## ⚠️ Disclaimer

NeuroTrace is an academic research prototype intended for educational and research purposes.

It is not a medical diagnostic system and must not be used as a replacement for professional medical evaluation, diagnosis, or treatment. Model outputs are experimental and require appropriate validation before any clinical application.

---
