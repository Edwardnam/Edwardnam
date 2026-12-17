<h1 align="center">Nam Ngo</h1>

<p align="center">
  <b>Data Science @ UC San Diego</b> · ML, data engineering &amp; honest evaluation<br/>
  <sub>I build models, then try hard to break them before anyone else does.</sub>
</p>

<p align="center">
  <a href="https://edwardnam.github.io/portfolio-/"><img src="https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/namno"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://edwardnam.github.io/portfolio-/resume/"><img src="https://img.shields.io/badge/Resume-444444?style=flat-square&logo=readthedocs&logoColor=white" alt="Resume"/></a>
  <a href="https://huggingface.co/spaces/EdwardNam/covid-ct-classifier"><img src="https://img.shields.io/badge/Live%20demo-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Live demo"/></a>
</p>

```yaml
name: Nam Ngo
school: UC San Diego, B.S. Data Science (expected 2028)
focus: [machine learning, medical imaging, data pipelines, model evaluation]
recently:
  - Data Engineering Intern @ YPI: Python/SQL pipelines for messy, semi-structured data
  - AI Research Assistant @ Halıcıoğlu Data Science Institute: data prep for deep learning
  - Research Assistant @ UCSD Cognition Brain Lab: stats + dashboards on brain/MRI-derived data
open_to: data science, ML and data engineering roles and internships (open to relocation)
languages: [English, Vietnamese]
```

---

### 🔬 Featured: COVID-19 chest CT classifier

**[covid-ct-classifier-](https://github.com/Edwardnam/covid-ct-classifier-)** · PyTorch · EfficientNet-B0 / ResNet50 · Grad-CAM · ONNX · [try it in your browser →](https://huggingface.co/spaces/EdwardNam/covid-ct-classifier)

An end-to-end medical imaging pipeline, from patient-grouped splits to a browser demo where images never leave the device. The interesting part is what happened after the good number:

| Step | What I found |
|---|---|
| Transfer learning vs. a CNN from scratch | ROC-AUC **0.996 vs 0.935**, with ~70% fewer missed COVID slices |
| Tuned threshold on validation (≥95% sensitivity) | Missed cases fell **32 → 4** of 197, bootstrap 95% CIs reported |
| Grad-CAM on predictions | Some decisions leaned on the chest wall and image borders: likely shortcut features |
| Tested on hospitals it never saw (COVIDx-CT) | AUC held at **0.983** in China, but sensitivity dropped to **0.19** in Iran |

> Takeaway: a 0.996 AUC can hide a model that doesn't travel. Report sensitivity, calibrate, and validate out of distribution.

---

### 📂 More work

| Project | What it is | Stack |
|---|---|---|
| [**Bikewatching**](https://github.com/Edwardnam/bikewatching) | Interactive map of Boston Bluebikes traffic: stations sized by volume, colored by arrivals vs. departures, filterable by time of day | JavaScript · D3 · Mapbox |
| [**Hospital KPI & EDA**](https://github.com/Edwardnam/Hospital-KPI-EDA-Report-1999-2008-) | KPI dashboard on 101,766 diabetes encounters across 130 US hospitals: readmissions, length of stay, coverage | Python · EDA · dashboards |
| [**Walmart sales forecasting**](https://github.com/Edwardnam/Walmart-Sales-Forecasting-) | 6,445 store-weeks of sales vs. fuel price, CPI, unemployment and holidays | Python · SQL · Excel · Tableau |
| [**Portfolio site**](https://edwardnam.github.io/portfolio-/) | My site, built from scratch with a JSON-driven projects page and live GitHub stats | HTML · CSS · JavaScript |

---

### 🧰 Toolbox

**ML & modeling** &nbsp; PyTorch · scikit-learn · Grad-CAM · ONNX · Gradio · Hugging Face<br/>
**Data** &nbsp; Python · pandas · NumPy · SQL · R · ETL pipelines · data validation<br/>
**Visualization** &nbsp; D3 · Mapbox · matplotlib · Tableau · Power BI<br/>
**Workflow** &nbsp; Git · Jupyter · Colab · pytest · YAML-configured experiments

---

### 🧭 How I work

- **Metrics that match the cost of being wrong.** Sensitivity and specificity, not just accuracy.
- **Break it before shipping it.** External validation, confidence intervals, explainability.
- **Make it usable.** A demo or dashboard someone can open beats a notebook nobody runs.

<p align="center"><sub>Always up for talking about ML evaluation, medical AI, or a good dataset: <a href="https://linkedin.com/in/namno">say hi on LinkedIn</a>.</sub></p>
