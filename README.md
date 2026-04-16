# 🤖 AI Resume Screening System (GenAI Assignment)

## 📌 Overview

This project is an **AI-powered Resume Screening System** built using **LangChain and LangSmith**.
It evaluates resumes against a job description and provides:

* Skill extraction
* Matching analysis
* Score (0–100)
* Explanation for the score

---

## 🎯 Objective

To simulate a recruiter’s screening process using AI:

* Input → Resume + Job Description
* Output → Fit Score + Explanation

---

## 🔄 Pipeline Flow

```text
Resume → Extract → Match → Score → Explain
```

### 🔹 Extract

Extracts:

* Skills
* Experience
* Tools

### 🔹 Match

Compares resume with job description:

* Matching skills
* Missing skills
* Match percentage

### 🔹 Score

Assigns score:

* 80+ → Strong
* 50–79 → Average
* Below 50 → Weak

### 🔹 Explain

Provides reasoning for the score.

---

## ⚙️ Technologies Used

* Python
* LangChain (LCEL)
* LangSmith (Tracing & Debugging)
* HuggingFace Transformers (GPT-2)
* Jupyter Notebook

---

## 🚀 How to Run (Jupyter Notebook)

1. Open the notebook
2. Run all cells step by step
3. View outputs for:

   * Strong Candidate
   * Average Candidate
   * Weak Candidate

---

## 📊 Sample Output

Strong Candidate
Score: 85
Explanation: Strong match with required skills like Python and ML

Average Candidate
Score: 65
Explanation: Partial match, missing some advanced skills

Weak Candidate
Score: 30
Explanation: Lacks required technical skills

---

## 🔍 LangSmith Tracing

LangSmith is used to:

* Track pipeline steps
* Debug incorrect outputs
* Monitor LLM responses

### 📌 Tracing Includes:

* Extract step
* Match step
* Score step
* Explanation step

---

## ⚠️ Observations

* Model may produce incorrect or incomplete outputs
* Prompt design improves accuracy
* Input size must be limited to avoid errors

---

## 🎓 Learning Outcomes

* Built modular AI pipeline using LangChain
* Implemented resume screening logic
* Used LangSmith for debugging and tracing
* Created explainable AI system

---

## 👨‍💻 Author

**Omkar Kiran Sharma**

---

## 🚀 Future Improvements

* Use advanced LLMs (GPT-4 / LLaMA)
* Build UI using Streamlit
* Improve scoring accuracy
* Add structured JSON outputs

---

⭐ This project demonstrates practical skills in GenAI and LLM-based system design.
