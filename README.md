<div align="center">

# Varad Parab

**Data Science · Machine Learning · Big Data Engineering**

[![Portfolio](https://img.shields.io/badge/Portfolio-varadparabportfolio.netlify.app-CAA378?style=flat-square&labelColor=0C0805&logo=netlify&logoColor=CAA378)](https://varadparabportfolio.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Varad_Parab-CAA378?style=flat-square&labelColor=0C0805&logo=linkedin&logoColor=CAA378)](https://www.linkedin.com/in/varad-parab-611198392/)
[![Email](https://img.shields.io/badge/Email-parabvarad017@gmail.com-CAA378?style=flat-square&labelColor=0C0805&logo=gmail&logoColor=CAA378)](mailto:parabvarad017@gmail.com)
[![IEEE](https://img.shields.io/badge/IEEE_Xplore-MoSICom_2025-CAA378?style=flat-square&labelColor=0C0805&logo=ieee&logoColor=CAA378)](https://ieeexplore.ieee.org/document/11398314)

</div>

I build real-time data and AI systems that turn raw signals into decisions — streaming ingestion with Kafka, distributed processing with PySpark and Airflow, and LLM/RAG applications layered on top. Currently pursuing **PG-DBDA at CDAC KNOW-IT** with a **BE in IT (Hons. Data Science)** from PCCE. Open to **Data Engineering, Data Science, ML & Applied AI** roles — remote or relocation.

---

## 🧰 Tech Stack

| Category | Tools |
| :--- | :--- |
| **Languages & Core** | Python · R · SQL · C · C++ · Flask · Data Structures |
| **Big Data & Streaming** | Apache Spark · PySpark · Kafka · Apache Airflow · Parquet data lakes |
| **Databases & DevOps** | PostgreSQL · MySQL · Docker Compose · AWS · Google Cloud · DevOps basics |
| **ML / NLP / GenAI** | PyTorch · XGBoost · scikit-learn · TF-IDF + Stylometry · Sentence-Transformers · FAISS · RAG · Multi-agent LLMs · LLaMA-3 · DeepSeek · Groq API |
| **Visualization & Analytics** | Streamlit · Power BI · Tableau · Folium |

---

## 🚀 Featured Projects

### 1 · TinyStories SLM Chatbot
*Aug 2026 · Small Language Model · Local PyTorch Transformer*

- Local **decoder-only Transformer** with a **GPT-2 BPE tokenizer** and a browser chat UI on localhost — **50,257-token** vocabulary, **128-token** context window, **6** Transformer blocks, **120** new tokens per reply.
- Flexible checkpoint loading, a lightweight smoke-test trainer, and optional **Gemini-generated** story illustrations saved as PNGs.
- Stack: `PyTorch` · `Tiktoken` · `Google GenAI SDK` · `HTML/CSS/JS`

[Repository](https://github.com/Varad017/SLM-TinyStories) · [Case Study](https://varadparabportfolio.netlify.app/projects/tinystories-slm)

### 2 · Product Review Authenticity Checker
*Jul 2026 · Machine Learning · Explainable AI · OCR*

- Three-way classifier — **Genuine / Fake / Bot-Generated** — fusing TF-IDF content features with stylometric signals via **XGBoost / Logistic Regression**.
- **89.6% accuracy · 0.845 macro F1 · 99.9% OCR word recall**, trained on 62,496 balanced rows from 213,928 raw labelled reviews; validated with 1,163 synthetic screenshot cards.
- Screenshots read via OCR (Tesseract + EasyOCR fallback); **Groq LLaMA 3.1** explains verdicts and arbitrates low-confidence cases; LLaMA-3/Ollama synthesizes training data offline.
- Stack: `XGBoost` · `TF-IDF + Stylometry` · `Tesseract / EasyOCR` · `LLaMA-3 + Ollama` · `Groq API` · `Streamlit` · `Tableau`

[Repository](https://github.com/Varad017/Machine-Learning-CDAC-BDA-Project) · [Case Study](https://varadparabportfolio.netlify.app/projects/authenticity-checker)

### 3 · Farmer Distress Early Warning System
*May 2026 · Big Data · Real-Time Analytics*

- Real-time risk-intelligence platform with a **60-second scoring cycle**, **<5 min ingestion latency**, and a **48–72 hour** early warning horizon.
- Fuses **WSI / MSI / FSI** stress indices into a single [0,1] distress score; fires SMS alerts via Twilio; live **Streamlit + Folium** geospatial dashboard.
- Lambda architecture: Python speed layer → PostgreSQL, plus a Bronze → Silver → Gold **Parquet lake** orchestrated by **6 Airflow DAGs**, with **GradientBoosting** retraining gated on 5-fold CV **AUC ≥ 0.80**.
- Stack: `Apache Kafka` · `PySpark 3.5` · `Airflow` · `PostgreSQL` · `Streamlit + Folium` · `scikit-learn` · `Twilio` · `Docker Compose`

[Repository](https://github.com/Varad017/Big-Data-CDAC-BDA-Project) · [Case Study](https://varadparabportfolio.netlify.app/projects/farmer-ews)

### 4 · Application for Identifying False Information in Social Media Chats
*Jun 2025 · Multi-Agent LLM · RAG · Final-Year B.E. Project*

- Fake-news detector staged as a **courtroom debate**: **Prosecutor, Defender and Judge** agents powered by locally-run **DeepSeek** LLMs deliver an explainable SCAM / LEGITIMATE verdict.
- **3 AI agents · 2 debate rounds · 15–20 second verdict latency**; web-scraped evidence, **RAG + FAISS** case memory with Sentence-Transformers (`all-MiniLM-L6-v2`, 384-dim).
- Flask backend + cross-platform Flutter courtroom UI.
- Stack: `DeepSeek LLM` · `RAG + FAISS` · `Sentence-Transformers` · `Flask` · `Flutter`

[Repository](https://github.com/Varad017/Final_Year_Project) · [Case Study](https://varadparabportfolio.netlify.app/projects/ai-courtroom)

---

## 📄 Research & Publications

**Application for Identifying False Information in Social Media Chats** — *IEEE MoSICom 2025*

- Conference paper on a real-time mobile app that exposes misinformation in private chats through multi-agent LLM debate verdicts: two agents argue truthfulness, a judge agent delivers the verdict, and a one-day RAG vector cache cuts response latency while keeping reasoning transparent.
- Multi-agent LLM debate · RAG caching · 15–20s verdicts → [Read on IEEE Xplore](https://ieeexplore.ieee.org/document/11398314)

---

## 🎓 Education & Certifications

| | |
| :--- | :--- |
| **PG-DBDA** | CDAC KNOW-IT — *pursuing* |
| **B.E. Information Technology (Hons. Data Science)** | Padre Conceição College of Engineering (PCCE), Goa University · 2021–2025 |
| **AWS Cloud Practitioner Essentials** | Amazon Web Services · 2024 |
| **Google Cloud Computing Foundations** | NPTEL · 2023 |

---

## 💼 Experience

| Role | Organization | Highlights |
| :--- | :--- | :--- |
| **Cyber Security Intern** | Grit City · *2 months* | Discovered vulnerabilities and reported them to developers; worked with Burp Suite, MobSF and OWASP ZAP on Kali Linux to harden the "HIVE" app. |
| **Web Development Intern** | Gyrono Tech · *2 months* | Built and hosted an online learning platform with a PHP backend and MySQL database; handled backend logic, DB integration and page design. |

---

## 📊 GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Varad017&show_icons=true&include_all_commits=true&bg_color=0C0805&title_color=CAA378&text_color=DFD1C2&icon_color=CAA378&border_color=3D2417" alt="Varad017's GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Varad017&layout=compact&langs_count=8&bg_color=0C0805&title_color=CAA378&text_color=DFD1C2&border_color=3D2417" alt="Top languages" />

</div>

---

<div align="center">

📍 Ponda, Goa, India · Open to remote & relocation
&nbsp;·&nbsp; [Portfolio](https://varadparabportfolio.netlify.app/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/varad-parab-611198392/) &nbsp;·&nbsp; [Email](mailto:parabvarad017@gmail.com)

</div>
