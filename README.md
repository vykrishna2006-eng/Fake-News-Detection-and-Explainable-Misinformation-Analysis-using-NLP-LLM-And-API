# 📰 Fake News Detection and Explainable Misinformation Analysis

## 📌 Overview

This project presents an intelligent system for detecting fake news using **Natural Language Processing (NLP)** and **Deep Learning (BERT)**. The system classifies news articles as *Real* or *Fake* and provides **fact-based explanations** using the **Wikipedia API** to ensure reliability and transparency.

The goal is to combat misinformation by combining **high-accuracy classification** with **trusted knowledge-based verification**.

---

## 🚀 Key Features

* ✅ Fake vs Real News Classification using **BERT**
* 📊 High Accuracy (~99%)
* 🔍 **Fact-based Explanation** using Wikipedia API
* ⚡ Real-time prediction with **Gradio UI**
* 📈 Performance evaluation (Accuracy, Confusion Matrix, Graphs)
* 🧠 Context-aware NLP processing

---

## 🛠️ Technologies Used

* **Python**
* **Transformers (BERT)**
* **PyTorch**
* **Scikit-learn**
* **Pandas & NumPy**
* **Matplotlib**
* **Gradio (UI)**
* **Wikipedia API (Fact Verification)**

---

## 📂 Project Structure

```
Fake-News-Detection-Project/
│
├── Final_Report.pdf
├── Presentation.pptx
├── README.md
├── requirements.txt
│
├── Code/
│   └── main.ipynb
│
├── Dataset/
│   ├── Fake.csv
│   ├── True.csv
│
├── Outputs/
│   ├── accuracy_graph.png
│   ├── confusion_matrix.png
│
└── Screenshots/
    └── ui_output.png
```

---

## 📊 Dataset

* 📌 **Source:** Merged Fake & Real News Dataset
* 📄 **Total Records:** 44,898 articles
* 🏷️ Labels:

  * `0` → Fake News
  * `1` → Real News

---

## ⚙️ Methodology

1. Data Collection & Merging
2. Text Preprocessing (Tokenization, Stopword Removal, Lemmatization)
3. Train-Test Split
4. Tokenization using BERT
5. Model Training (BERT Fine-tuning)
6. Prediction (Real/Fake Classification)
7. **Fact Verification using Wikipedia API**

---

## 📈 Results

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | ~99.2% |
| Precision | ~99.1% |
| Recall    | ~99.3% |
| F1-Score  | ~99.2% |

✔ The model demonstrates high performance and strong generalization capability.

---

## ▶️ How to Run the Project

### 🔹 Step 1: Install Dependencies

```bash
pip install -r requirements.txt
```

### 🔹 Step 2: Open Notebook

* Open `Code/main.ipynb` in **Google Colab**

### 🔹 Step 3: Upload Dataset

* Upload:

  * `Fake.csv`
  * `True.csv`

### 🔹 Step 4: Run All Cells

### 🔹 Step 5: Launch UI

* Gradio interface will open automatically
* Enter any news text to test

---

## 🧪 Example

### ✅ Input:

```
India launched Chandrayaan-3 successfully.
```

### ✔ Output:

```
Real News (95%)
The statement is true.
```

---

### ❌ Input:

```
The Earth is flat.
```

### ✔ Output:

```
Fake News (99%)
The statement is false. Correct information: The Earth is an oblate spheroid...
```

---

## 🎯 Applications

* 📰 News Verification Platforms
* 📱 Social Media Monitoring
* 🛡️ Misinformation Detection Systems
* 📊 Public Awareness Tools

---

## ⚠️ Limitations

* Depends on availability of Wikipedia information
* May not verify very recent or niche topics
* Requires internet connection for fact-checking

---

## 🔮 Future Work

* Integration with real-time fact-check APIs (Google News, etc.)
* Multilingual fake news detection
* Improved explanation using hybrid models
* Deployment as a web/mobile application

---

## 👨‍💻 Author

**Yaswanth Krishna**
B.Tech Computer Science and Engineering
VIT-AP University

---

## 📚 References

* Devlin et al., *BERT: Pre-training of Deep Bidirectional Transformers*, 2019
* Shu et al., *Fake News Detection on Social Media*, 2017
* Zhou & Zafarani, *Fake News Survey*, 2020

---

## 🎉 Conclusion

This project successfully demonstrates the power of combining **deep learning (BERT)** with **knowledge-based verification (Wikipedia)** to build a reliable and accurate fake news detection system.

---
