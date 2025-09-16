# Auto-Tagging-Support-Tickets
LLM-powered system for auto-tagging customer support tickets (Zero-Shot + Few-Shot).

## 📌 Project Overview

This project demonstrates how to **automatically classify support tickets** into categories using Large Language Models (LLMs). It compares **Zero-Shot Classification** and **Few-Shot Learning** approaches.

## 🗂️ Dataset

* **Zero-Shot:** Works without labeled data
* **Few-Shot:** Custom CSV `tickets_train.csv` with columns `text,label`

## ⚙️ Methodology

1. **Zero-Shot Classification**

   * Used `facebook/bart-large-mnli`
   * Input ticket text + candidate labels
   * Returned top-3 predicted tags with confidence

2. **Few-Shot Classification (SetFit)**

   * Trained on small labeled dataset (8–16 samples per class)
   * Used Sentence Transformers backbone (`MiniLM`)
   * Evaluated using Accuracy and F1-score

## 📊 Results

* Zero-Shot: Works well without training, good baseline
* Few-Shot: Improved accuracy with small labeled dataset
* Outputs top-3 most likely categories per ticket

## 🚀 How to Run

```bash
pip install transformers torch datasets setfit
```

Run the notebook → test Zero-Shot directly → upload small dataset for Few-Shot.

## 🧰 Skills Learned

* Prompt engineering with LLMs
* Zero-Shot vs Few-Shot learning comparison
* Multi-class prediction and ranking
* Using Hugging Face pipelines and SetFit
* Practical use of LLMs in real-world support automation
