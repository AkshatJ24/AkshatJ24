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

* **Programming Languages:** Python, Java
* **Generative AI & NLP:** Retrieval-Augmented Generation (RAG), Large Language Models (LLMs), Prompt Engineering, Text Embeddings
* **Machine/Deep Learning:** Supervised & Unsupervised Learning, CNNs, Computer Vision, Feature Engineering
* **AI/ML Libraries:** LangChain, FAISS, HuggingFace, RAGAS, TensorFlow, Keras, Scikit-learn, Pandas, NumPy
* **Web Frameworks & Deployment:** Streamlit, Flask, Vercel, Hugging Face Spaces
* **Developer Tools & Cloud:** GitHub, AWS (EC2, Beanstalk), Groq Cloud

## 🔥 Featured Projects

### [MedQA: RAG-powered medical Q&A grounded in NIH MedQuAD sources](https://huggingface.co/spaces/iamAkshat/MedQA-RAG-assistant)
* Architected a Retrieval-Augmented Generation (RAG) system to deliver factually grounded medical answers, indexing over 16,400 NIH-verified QA pairs using local HuggingFace embeddings.
* Engineered a custom "zero-guessing" safety layer utilizing a FAISS cosine similarity threshold of 0.70, successfully mitigating LLM hallucinations by triggering hard fallbacks on unverified context.
* Quantified system reliability via the RAGAS evaluation framework, proving a 26% relative improvement in answer faithfulness over a baseline LLM, and deployed the full-stack Streamlit UI to Hugging Face Spaces.

### [Customer Segmentation & Retention Analysis](https://telco-data-customer-analysis.streamlit.app/)
* Segmented 7,043 customers into 3 behavioral clusters using K-Means (silhouette = 0.42); identified at-risk segment representing 53% of customers but 84.2% of predicted churn.
* Built end-to-end churn prediction pipeline using Random Forest, achieving AUC-ROC of 0.84 and F1-score of 0.63; applied SHAP explainability to surface top 5 churn drivers.
* Boosted churner recall from 69.8% → 81.6% by combining SMOTE oversampling with threshold optimization, outperforming Logistic Regression baseline by 16.9pp.

### [fashion-mnist-classifier-cnn: End-to-End AI Web App classifying Fashion MNIST images using a custom CNN, ONNX Runtime, and Flask.](https://fashion-mnist-classifier-cnn.vercel.app/)
*  Developed a full-stack AI web application to classify clothing images in real-time, deploying a custom CNN model via a serverless Flask backend on Vercel.
*  Optimized model portability and inference speed by converting the raw TensorFlow artifact to ONNX Runtime, successfully stripping training-specific layers for deterministic production results.
*  Engineered a robust preprocessing pipeline with dynamic pixel inversion logic to resolve domain adaptation issues, ensuring high accuracy on real-world, white-background user uploads.

### [Bulldozer Regression: Predicting the Sale Price of Bulldozers using Machine Learning](https://github.com/AkshatJ24/Bulldozer-Price-Prediction)
* Engineered and trained a Random Forest Regressor model to predict bulldozer sale prices, achieving a low Root Mean Squared Log Error (RMSLE) of 0.2473.
* Utilized RandomizedSearchCV for hyperparameter tuning and conducted feature importance analysis to identify key price drivers.
* Validated the model's practical utility by making accurate predictions on custom, real-world data from July 2024.
