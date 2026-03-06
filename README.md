# clip-vlm-robustness
 Vision-Language Model Robustness Study — CLIP Zero-Shot Retrieval
# 🔍 Vision-Language Model Robustness Study — CLIP Zero-Shot Retrieval

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![HuggingFace](https://img.shields.io/badge/HuggingFace-CLIP-FFD21E?style=flat-square&logo=huggingface)
![Dataset](https://img.shields.io/badge/Dataset-CIFAR--10-orange?style=flat-square)
![Recall](https://img.shields.io/badge/Macro%20Recall%401-88.5%25-brightgreen?style=flat-square)
![Module](https://img.shields.io/badge/Module-Advanced%20AI%20Methods%20%26%20Tools-purple?style=flat-square)

> **University of Bradford** — Advanced AI Methods and Tools | Sep 2025 – Jan 2026

A technical study investigating the **reliability and robustness of Vision-Language Models (VLMs)** — specifically `openai/clip-vit-base-patch32` — for zero-shot text-to-image retrieval, with a focus on overcoming **prompt sensitivity**.

---

## 🧠 The Problem: Prompt Sensitivity

Large VLMs like CLIP are powerful — but fragile. Minor changes to how you phrase a query can cause dramatic swings in performance. This is called **prompt sensitivity**, and it's a serious barrier to production deployment.

**Example:**
```
"a dog"          → 72% recall
"a photo of a dog" → 81% recall  
"a blurry photo of a dog" → 84% recall
```
The model — same image, same class — behaves very differently based on wording alone.

---

## 🎯 Solution: Template Ensembling

Instead of relying on a single prompt, this project implemented a **Template Ensemble** strategy using 7 diverse linguistic templates to create more stable, robust class centroids.

### Templates Used
```python
templates = [
    "a photo of a {}",
    "a blurry photo of a {}",
    "a pixelated photo of a {}",
    "a bright photo of a {}",
    "a dark photo of a {}",
    "a cropped photo of a {}",
    "a rendering of a {}"
]
```

---

## 📊 Results

| Method | Macro Recall@1 |
|--------|---------------|
| Single Prompt Baseline | 83.3% |
| **Template Ensemble (7 templates)** | **88.5%** |
| **Improvement** | **+5.2%** |

- **Dataset**: CIFAR-10 (Fixed Gallery: 1,000 images, seed=0)
- **Protocol**: Fixed Gallery Protocol for deterministic, reproducible results

---

## 🧪 Key Contributions

### 1. Prompt Efficiency Index (PEI) — Custom Metric
Introduced a novel metric to quantify the **accuracy-vs-compute trade-off**:

```
PEI = ΔRecall@1 / ΔComputeCost
```

This helps production teams decide how many templates are worth encoding before marginal returns diminish.

### 2. Responsible AI Audit
- Identified **Western-centric label bias** (e.g., US-style pickup trucks classified differently from European lorries)
- Flagged **GDPR and EU AI Act dataset provenance risks** in CIFAR-10
- Recommended bias mitigation strategies for global deployment

### 3. Production Roadmap
Proposed a scalable deployment architecture:
- **Vector Database** with HNSW indexing for fast nearest-neighbour retrieval
- **"Confidence Alarm"** monitoring system for embedding drift detection
- Batch prompt encoding pipeline for efficiency at scale

---

## 🛠️ Tech Stack

| Tool | Usage |
|------|-------|
| Python 3.10+ | Core implementation |
| HuggingFace Transformers | CLIP model (`openai/clip-vit-base-patch32`) |
| CIFAR-10 | Evaluation dataset |
| NumPy / PyTorch | Tensor operations & similarity scoring |
| Matplotlib | Results visualisation |

---

## 📁 Repository Structure

```
clip-vlm-robustness/
├── notebooks/
│   └── clip_ensemble_study.ipynb   # Main experiment notebook
├── src/
│   ├── templates.py                # Prompt template definitions
│   ├── ensemble.py                 # Template ensembling logic
│   ├── metrics.py                  # Recall@1, PEI calculations
│   └── audit.py                    # Responsible AI audit utilities
├── results/
│   └── recall_comparison.png       # Results visualisation
├── report/
│   └── ADVANCE_AI_METHODS_REPORT.pdf
└── README.md
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/ayushacharya/clip-vlm-robustness
cd clip-vlm-robustness
pip install -r requirements.txt
jupyter notebook notebooks/clip_ensemble_study.ipynb
```

---

## 📬 Contact

**Ayush Acharya** | ayush15acharya@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/ayushacharya-96ab09243) | 🌐 [Portfolio](https://gamma.app/docs/Ayush-Acharyauy2x9ksx9a2o771)
