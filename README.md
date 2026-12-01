<div align="center">

# Akshat Jha

<a href="https://akshatjha-portfolio.vercel.app/" target="_blank">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3200&pause=1000&color=FF5A5F&center=true&vCenter=true&width=680&lines=AI+%2F+ML+Engineer;Production+RAG+%E2%80%A2+Explainable+AI+%E2%80%A2+Anomaly+Detection;Building+Evaluated%2C+End-to-End+Machine+Learning+Systems" alt="AI/ML Engineer Typing Banner" />
</a>

<br/>

<a href="https://akshatjha-portfolio.vercel.app/" target="_blank">
  <img src="https://img.shields.io/badge/Portfolio-akshatjha--portfolio.vercel.app-FF5A5F?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
</a>
<a href="https://www.linkedin.com/in/akshat-jha-8742bb37b/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-161B22?style=for-the-badge&logoColor=white" alt="LinkedIn" />
</a>
<a href="https://huggingface.co/iamAkshat" target="_blank">
  <img src="https://img.shields.io/badge/Hugging_Face-161B22?style=for-the-badge&logo=huggingface&logoColor=FFD21E" alt="Hugging Face" />
</a>
<a href="https://leetcode.com/u/10g75cLnJG/" target="_blank">
  <img src="https://img.shields.io/badge/LeetCode-161B22?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="LeetCode" />
</a>
<a href="mailto:akshatn1008@gmail.com">
  <img src="https://img.shields.io/badge/Email-161B22?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email" />
</a>

</div>

---

### Overview

AI/ML Engineer focused on building **evaluated, explainable, and production-ready machine learning systems**—from grounded RAG pipelines with hallucination guardrails to imbalanced threat-detection ensembles and interactive decision dashboards. Explore live case studies and system architectures on my **[Portfolio](https://akshatjha-portfolio.vercel.app/)**.

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Generative AI &amp; RAG</b><br/>
      <sub>Retrieval pipelines, dense vector indexing (FAISS), similarity guardrails, and RAGAS evaluation.</sub>
    </td>
    <td width="33%" valign="top">
      <b>Applied ML &amp; Anomaly Detection</b><br/>
      <sub>Imbalanced classification, leak-proof feature engineering, threshold tuning, and SHAP attribution.</sub>
    </td>
    <td width="33%" valign="top">
      <b>End-to-End Deployment</b><br/>
      <sub>Serving inference pipelines and analyst-ready UIs across Streamlit, Flask, Vercel, AWS, and HF Spaces.</sub>
    </td>
  </tr>
</table>

---

### Featured Systems

#### 1. MedQA — Healthcare RAG Assistant
[![GitHub](https://img.shields.io/badge/Repository-161B22?style=flat-square&logo=github&logoColor=white)](https://github.com/AkshatJ24/MedQA-RAG)
[![Live Demo](https://img.shields.io/badge/Live_Demo-FF5A5F?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/spaces/iamAkshat/MedQA-RAG-assistant)

`Python` · `LangChain` · `FAISS` · `Hugging Face` · `Groq` · `RAGAS` · `Streamlit`

> **Impact:** `16,400+` indexed NIH QA pairs &nbsp;|&nbsp; `+26%` RAGAS faithfulness gain &nbsp;|&nbsp; `0.70` cosine safety threshold &nbsp;|&nbsp; `5,000+` queries served

- **Grounded Retrieval Architecture:** Built an end-to-end RAG system indexing 16,400+ NIH-verified medical QA pairs with local Hugging Face embeddings and FAISS vector search.
- **Hallucination Guardrails:** Engineered a cosine-similarity confidence threshold (`0.70`) that enforces hard fallbacks whenever retrieved evidence is insufficient.
- **Quantitative Evaluation:** Validated pipeline reliability with RAGAS, demonstrating a 26% relative improvement in answer faithfulness over a baseline LLM, and shipped the live interface on Hugging Face Spaces.

<br/>

#### 2. Sentinel AI — Behavioral Anomaly Detection (SOC)
[![GitHub](https://img.shields.io/badge/Repository-161B22?style=flat-square&logo=github&logoColor=white)](https://github.com/AkshatJ24/Sentinel-AI-SOC)
[![Live Demo](https://img.shields.io/badge/Live_Demo-FF5A5F?style=flat-square&logo=streamlit&logoColor=white)](https://akshat-sentinel-ai-soc.streamlit.app/)

`Python` · `XGBoost` · `Isolation Forest` · `SMOTE` · `SHAP` · `MITRE ATT&CK` · `Streamlit`

> **Impact:** `66,282` synthesized sessions &nbsp;|&nbsp; `97%` 7-class attack accuracy &nbsp;|&nbsp; `Top-1%` SOC alert budget &nbsp;|&nbsp; `7-page` SOC dashboard

- **Leak-Proof Feature Engineering:** Synthesized 66,282 access-log sessions across 250 entities and 7 attack types, computing 10 chronological deviation features in a single pass for an Isolation Forest + XGBoost/SMOTE ensemble.
- **Extreme Imbalance Handling:** Trained a multiclass XGBoost classifier reaching 97% accuracy across classes ranging from 25 to 630 samples using balanced class weighting instead of synthetic oversampling.
- **Analyst-Ready Triage:** Mapped per-alert SHAP attributions into natural-language summaries linked to MITRE ATT&CK techniques inside a 7-page dashboard featuring waterfall charts and a dynamic `0.1–10%` alert-budget slider.

<br/>

#### 3. RetainAI — Churn Prediction & Segmentation Engine
[![GitHub](https://img.shields.io/badge/Repository-161B22?style=flat-square&logo=github&logoColor=white)](https://github.com/AkshatJ24/RetainAI-Customer-Segmentation-Churn-Prediction-Platform)
[![Live Demo](https://img.shields.io/badge/Live_Demo-FF5A5F?style=flat-square&logo=streamlit&logoColor=white)](https://retainai-churn-prediction-platform-3glvq.streamlit.app/)

`Python` · `Scikit-learn` · `XGBoost` · `SMOTE` · `SHAP` · `Pandas` · `Streamlit`

> **Impact:** `0.84` AUC-ROC &nbsp;|&nbsp; `81.6%` churn recall (`+16.9pp` vs. baseline) &nbsp;|&nbsp; `84.2%` churn isolated in 1 cluster

- **Behavioral Segmentation:** Clustered 7,043 customers via K-Means (`0.42` silhouette score), isolating a high-risk cohort representing 53% of users but 84.2% of predicted churn.
- **Recall-Optimized Modeling:** Combined SMOTE oversampling with decision-threshold optimization to lift churner recall from 69.8% to 81.6% (`0.84` AUC-ROC, `0.63` F1), beating a logistic regression baseline by 16.9 percentage points.
- **Executive Explainability:** Surfaced the top 5 churn drivers per prediction using SHAP inside an interactive Streamlit dashboard with live KPIs and a custom SVG risk gauge.

---

### Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=3776AB) ![Java](https://img.shields.io/badge/Java-161B22?style=flat-square&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-161B22?style=flat-square&logoColor=white) |
| **GenAI & NLP** | ![LangChain](https://img.shields.io/badge/LangChain-161B22?style=flat-square&logo=langchain&logoColor=1C3C3C) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-161B22?style=flat-square&logo=huggingface&logoColor=FFD21E) ![FAISS](https://img.shields.io/badge/FAISS-161B22?style=flat-square) ![RAGAS](https://img.shields.io/badge/RAGAS-161B22?style=flat-square) ![RAG & LLMs](https://img.shields.io/badge/RAG_%2F_LLMs-161B22?style=flat-square) ![Embeddings](https://img.shields.io/badge/Text_Embeddings-161B22?style=flat-square) |
| **ML & Deep Learning** | ![TensorFlow](https://img.shields.io/badge/TensorFlow-161B22?style=flat-square&logo=tensorflow&logoColor=FF6F00) ![Keras](https://img.shields.io/badge/Keras-161B22?style=flat-square&logo=keras&logoColor=D00000) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-161B22?style=flat-square&logo=scikitlearn&logoColor=F7931E) ![XGBoost](https://img.shields.io/badge/XGBoost-161B22?style=flat-square) ![SHAP](https://img.shields.io/badge/SHAP-161B22?style=flat-square) ![SMOTE](https://img.shields.io/badge/SMOTE-161B22?style=flat-square) ![Pandas](https://img.shields.io/badge/Pandas-161B22?style=flat-square&logo=pandas&logoColor=150458) ![NumPy](https://img.shields.io/badge/NumPy-161B22?style=flat-square&logo=numpy&logoColor=013243) |
| **Core Specialties** | ![Anomaly Detection](https://img.shields.io/badge/Anomaly_Detection-161B22?style=flat-square) ![Computer Vision](https://img.shields.io/badge/Computer_Vision_&_CNNs-161B22?style=flat-square) ![Explainable AI](https://img.shields.io/badge/Explainable_AI-161B22?style=flat-square) ![Feature Engineering](https://img.shields.io/badge/Feature_Engineering-161B22?style=flat-square) |
| **Serving & Cloud** | ![Streamlit](https://img.shields.io/badge/Streamlit-161B22?style=flat-square&logo=streamlit&logoColor=FF4B4B) ![Flask](https://img.shields.io/badge/Flask-161B22?style=flat-square&logo=flask&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-161B22?style=flat-square&logo=vercel&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-161B22?style=flat-square&logo=onnx&logoColor=005CED) ![AWS](https://img.shields.io/badge/AWS_EC2_%2F_EB-161B22?style=flat-square) ![Groq](https://img.shields.io/badge/Groq_Cloud-161B22?style=flat-square) ![Git](https://img.shields.io/badge/Git-161B22?style=flat-square&logo=git&logoColor=F05032) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-161B22?style=flat-square) |

---

### GitHub Activity

<div align="center">
  <img height="165" src="https://github-stats-extended.vercel.app/api?username=AkshatJ24&show_icons=true&theme=transparent&title_color=FF5A5F&icon_color=FF5A5F&text_color=8B949E&hide_border=true" alt="Akshat Jha GitHub Stats" />
  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=AkshatJ24&layout=compact&theme=transparent&title_color=FF5A5F&text_color=8B949E&hide_border=true" alt="Top Languages" />
</div>

---

<div align="center">
  <sub>Full project walkthroughs &amp; demos at <a href="https://akshatjha-portfolio.vercel.app/"><b>akshatjha-portfolio.vercel.app</b></a></sub>
</div>
