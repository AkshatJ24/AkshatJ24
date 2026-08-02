# 👋 Hi, I'm Akshat Jha
### Data Science & AI Enthusiast | Machine Learning Developer

<a href="mailto:akshatn1008@gmail.com" target="_blank" style="text-decoration: none;">
  <img src="https://api.iconify.design/mdi/email.svg?color=%23D14836" alt="Email" width="40" height="40"/>
</a>
&nbsp; 
<a href="https://www.linkedin.com/in/akshat-jha-8742bb37b/" target="_blank" style="text-decoration: none;">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linkedin/linkedin-original.svg" alt="LinkedIn" width="40" height="40"/>
</a>
&nbsp; 
<a href="https://leetcode.com/u/10g75cLnJG/" target="_blank" style="text-decoration: none;">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/leetcode/leetcode-original.svg" alt="LeetCode" width="40" height="40"/>
</a>

## 🚀 About Me

- 🔭 **Currently worked on:** Customer Segmentation & Retention Analysis
- 🌱 **Learning:** LangChain, LLMs, NLP
- 👯 **Looking to collaborate on:** Innovative AI/ML projects
- 💬 **Ask me about:** Deep Learning, Data Science, or Machine Learning
- ⚡ **Fun fact:** I can spend hours even on silly things ^_^

## 🛠️ Technical Skills

* **Programming Languages:** Python, Java, SQL
* **Generative AI & NLP:** Retrieval-Augmented Generation (RAG), Large Language Models (LLMs), Prompt Engineering, Text Embeddings
* **Machine Learning & Deep Learning:** Supervised & Unsupervised Learning, CNNs, Anomaly Detection (Isolation Forest), Computer Vision, Feature Engineering, Model Evaluation, Explainable AI (SHAP)
* **AI/ML Libraries:** LangChain, FAISS, Hugging Face, RAGAS, TensorFlow, Keras, Scikit-learn, XGBoost, SMOTE, Pandas, NumPy
* **Web Frameworks & Deployment:** Streamlit, Flask, Vercel, Hugging Face Spaces
* **Developer Tools & Cloud:** Git, GitHub, AWS (EC2, Elastic Beanstalk), Groq Cloud, ONNX Runtime, MITRE ATT&CK Mapping

## 🔥 Featured Projects

### [MedQA: Healthcare RAG Assistant](https://github.com/AkshatJ24/MedQA-RAG) | [Live Demo](https://huggingface.co/spaces/iamAkshat/MedQA-RAG-assistant)
*Python, LangChain, FAISS, Groq, Streamlit, RAGAS*
* Architected a Retrieval-Augmented Generation (RAG) system to deliver factually grounded medical answers, indexing 16,400+ NIH-verified QA pairs using local Hugging Face embeddings.
* Engineered a custom safety layer using a FAISS cosine-similarity confidence threshold of 0.70, cutting LLM hallucinations by triggering hard fallbacks whenever retrieved context was unverified.
* Validated system reliability with the RAGAS evaluation framework, demonstrating a 26% relative improvement in answer faithfulness over a baseline LLM, and deployed the full-stack Streamlit UI to Hugging Face Spaces for 5,000+ user queries.

### [RetainAI: Churn Prediction Engine](https://github.com/AkshatJ24/RetainAI-Customer-Segmentation-Churn-Prediction-Platform) | [Live Demo](https://retainai-churn-prediction-platform-3glvq.streamlit.app/)
*Python, Scikit-learn, XGBoost, SHAP, Pandas*
* Segmented 7,043 customers into 3 behavioral clusters using K-Means (silhouette score: 0.42), isolating an at-risk segment that represented 53% of customers but accounted for 84.2% of predicted churn.
* Built an end-to-end churn prediction pipeline achieving 0.84 AUC-ROC and 0.63 F1-score, then applied SHAP explainability to surface and rank the top 5 drivers of customer churn.
* Increased churner recall from 69.8% to 81.6% by combining SMOTE oversampling with decision-threshold optimization, outperforming a logistic regression baseline by 16.9 percentage points.
* Designed and shipped an interactive Streamlit dashboard with animated KPIs and a custom SVG gauge to communicate model outputs to non-technical stakeholders.

### [Sentinel AI: Behavioral Anomaly Detection](https://github.com/AkshatJ24/Sentinel-AI-SOC) | [Live Demo](https://akshat-sentinel-ai-soc.streamlit.app/)
*Python, XGBoost, Isolation Forest, SHAP, Streamlit*
* Built an anomaly detection pipeline synthesizing 66,282 access-log sessions across 250 entities and 7 attack types, engineering 10 leak-proof deviation features via a single chronological pass, and flagging threats with an Isolation Forest + XGBoost/SMOTE ensemble at a SOC-realistic top-1% alert budget.
* Trained a multiclass XGBoost classifier achieving 97% attack-type accuracy across 7 classes despite extreme per-class imbalance (25–630 samples/class), using balanced class weighting instead of synthetic oversampling.
* Built a SHAP-driven explainability layer translating per-alert feature attributions into natural-language summaries mapped to MITRE ATT&CK techniques for analyst-readable triage.
* Designed a production-styled 7-page Streamlit SOC dashboard with severity-routed alert queues, per-session SHAP waterfall views, model health monitoring, and a dynamic 0.1–10% alert-budget control.
