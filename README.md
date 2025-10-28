# 🧠 Text Summarizer using PEGASUS (Hugging Face Transformers)

An **end-to-end NLP project** that automatically generates concise summaries from long texts using the **PEGASUS model from the Hugging Face Transformers library**.  
The project follows a **production-grade, modular ML pipeline** that covers all stages — data ingestion, transformation, model training, evaluation, and deployment — ensuring full reproducibility and containerized execution via Docker.

---

## 🚀 Features
- 🤖 **Transformer-based Summarization** — Built on the **PEGASUS model (`google/pegasus-cnn_dailymail`)**, fine-tuned for abstractive summarization.  
- ⚙️ **End-to-End ML Pipeline** — Automated pipeline for ingestion → transformation → training → evaluation.  
- 🧩 **Modular Architecture** — Each component (data, model, evaluation) is cleanly separated and reusable.  
- 🧠 **Fine-tuned PEGASUS Model** — Custom fine-tuning on the **SAMSum dataset** using Hugging Face `Trainer`.  
- 📊 **Evaluation Metrics** — Uses ROUGE metrics for model assessment.  
- 🐳 **Dockerized Deployment** — Fully containerized and production-ready.  
- 🧾 **Integrated Logging & Exception Handling** — Ensures reliable training and debugging.  

---

## 🏗️ Project Structure
```
Text-Summarizer-Project/
│
├── config/
│   └── config.yaml                 # Configuration for data, model, and training
│
├── research/                       # Jupyter notebooks for experimentation
│   ├── 1_data_ingestion.ipynb
│   ├── 2_data_transformation.ipynb
│   ├── 3_model_trainer.ipynb
│   ├── 4_model_evaluation.ipynb
│   └── textsummarizer.ipynb
│
├── src/textSummarizer/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   ├── model_trainer.py
│   │   └── model_evaluation.py
│   │
│   ├── pipeline/
│   │   ├── stage_1_data_ingestion.py
│   │   ├── stage_2_data_transformation.py
│   │   ├── stage_3_model_trainer.py
│   │   ├── stage_4_model_evaluation.py
│   │   └── prediction_pipeline.py
│   │
│   ├── config/configuration.py
│   ├── constants/
│   ├── entity/
│   ├── logging/
│   └── utils/common.py
│
├── app.py                          # Entry point for API/UI
├── main.py                         # Orchestrates the ML pipeline
├── params.yaml                     # Model and training parameters
├── requirements.txt                # Dependencies
├── Dockerfile                      # Docker setup for deployment
├── setup.py                        # Package installer
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Ayush9p8/Text-Summarizer-Project.git
cd Text-Summarizer-Project
```

### 2️⃣ Create a Virtual Environment
```bash
python -m venv venv
source venv/bin/activate       # Linux/Mac
venv\Scripts\activate          # Windows
```

### 3️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Run the Pipeline
```bash
python main.py
```

### 5️⃣ (Optional) Run via Docker
```bash
docker build -t text-summarizer .
docker run -p 8080:8080 text-summarizer
```

---

## 🧠 Model Details
This project fine-tunes the **PEGASUS model (`google/pegasus-cnn_dailymail`) from Hugging Face Transformers** on the **SAMSum dataset** to perform **abstractive text summarization** on dialogues and articles.

### Model Highlights:
- **Base Model:** `google/pegasus-cnn_dailymail`  
- **Fine-tuned Model:** `pegasus-samsum-model` (saved locally after training)  
- **Framework:** PyTorch with Hugging Face Transformers  
- **Training API:** Hugging Face `Trainer` & `TrainingArguments`  
- **Tokenizer:** PEGASUS tokenizer (BPE-based)  
- **Dataset:** SAMSum — dialogue summarization dataset  

---

## 🧩 Workflow Overview
1. **Data Ingestion** — Downloads and extracts the SAMSum dataset automatically.  
2. **Data Transformation** — Tokenizes and preprocesses text using PEGASUS tokenizer.  
3. **Model Training** — Fine-tunes `google/pegasus-cnn_dailymail` on the dataset.  
4. **Model Evaluation** — Computes ROUGE metrics to assess summarization performance.  
5. **Prediction Pipeline** — Generates summaries for new or unseen text.

---

## 💻 Example Usage
**Input Text:**  
> The COVID-19 pandemic has significantly impacted global travel, leading to a sharp decline in tourism and airline revenues worldwide.

**Generated Summary:**  
> The pandemic caused a massive drop in global tourism and airline income.

---

## 📊 Results

### 🧮 Evaluation Metrics (on Validation Set)
| Metric | Score |
|:-------|------:|
| **ROUGE-1** | 0.47 |
| **ROUGE-2** | 0.28 |
| **ROUGE-L** | 0.44 |

> These results indicate that the fine-tuned PEGASUS model generates fluent and contextually accurate summaries, maintaining strong overlap with reference summaries.

---

### 🧾 Sample Comparison

| Type | Text |
|------|------|
| **Original Text** | Sarah told Mike she would call him later. Mike reminded her about the meeting at 5 PM. They both agreed to discuss the report afterward. |
| **Generated Summary** | Sarah and Mike plan to discuss the report after their 5 PM meeting. |

---

## 🧰 Technologies Used
- **Python 3.9+**  
- **Hugging Face Transformers**  
- **PyTorch**  
- **Pandas, NumPy, Scikit-learn**  
- **YAML** for configuration management  
- **Docker** for containerization  
- **Logging & Exception Handling** for production reliability  

---

## 📈 Future Enhancements
- 🖥️ Add **Streamlit or Flask UI** for interactive summarization  
- 🌩️ Integrate **MLOps tools** like MLflow or DVC for model tracking  
- 🧮 Extend support for **multi-document summarization**  
- 🔗 Provide **REST API endpoints** for production inference  

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!  
Feel free to fork the repository and submit a pull request.

---

## 👨‍💻 Author
**Ayush Raj**  
🎓 B.Tech in Information Technology  
🌐 [Portfolio](https://v0-portfolio-website-from-resume-gamma.vercel.app/)  
🔗 [LinkedIn](https://www.linkedin.com/in/ayush-raj-68b248246/) | [GitHub](https://github.com/Ayush9p8)

---

⭐ **If you found this project helpful, please give it a star!**
