# 🧪 Detection and Diagnosis of Hepatitis Virus Using Machine Learning

This project applies **machine learning algorithms** to detect and diagnose **Hepatitis virus infections** using blood tests and patient data. The goal is to identify the most accurate model for medical diagnosis, helping improve early detection and patient care.

---

## 📌 Project Overview
Hepatitis is a viral infection that affects the liver, with five major types (A, B, C, D, and E). Accurate and early diagnosis is crucial to prevent long-term complications like cirrhosis and liver cancer.  
This project compares multiple **supervised learning models** to predict Hepatitis infection status from clinical data and evaluates their performance.

---

## 🔧 Models Implemented
- **Logistic Regression** – Achieved 100% accuracy on dataset:contentReference[oaicite:0]{index=0}  
- **K-Nearest Neighbors (KNN)** – 94.06% accuracy:contentReference[oaicite:1]{index=1}  
- **Support Vector Machine (SVM, Linear)** – 100% accuracy:contentReference[oaicite:2]{index=2}  
- **Support Vector Machine (SVM, RBF Kernel)** – 98.30% accuracy:contentReference[oaicite:3]{index=3}  
- **Random Forest Classifier** – 95.76% accuracy:contentReference[oaicite:4]{index=4}  

---

## 📊 Results
| Model                  | Accuracy |
|-------------------------|----------|
| Logistic Regression     | **100%** |
| KNN                     | 94.06%   |
| SVM (Linear)            | **100%** |
| SVM (RBF Kernel)        | 98.30%   |
| Random Forest           | 95.76%   |

➡️ **Best Performers:** Logistic Regression and Linear SVM achieved perfect classification on the dataset.  

---

## 🚀 How It Works
1. **Data Collection** – Blood test & patient history data.  
2. **Preprocessing** – Cleaning, feature extraction, normalisation.  
3. **Model Training** – Each ML algorithm is trained on labelled data.  
4. **Evaluation** – Accuracy, precision, and error metrics are compared.  
5. **Prediction** – New patient data can be classified as Hepatitis positive or negative.  

---

## 📂 Repository Structure
├── data/ # Blood test dataset
├── notebooks/ # Jupyter notebooks for experiments
├── models/ # Saved ML models
├── src/ # Training & evaluation scripts
├── results/ # Accuracy reports & plots
└── README.md


---

## 📈 Future Work
- Collect larger, more diverse datasets for generalization.  
- Explore **deep learning** approaches (ANNs, CNNs) for improved accuracy.  
- Integrate with healthcare decision-support systems for real-world deployment.  

---

## 📚 References
Key references from Hepatitis research and ML applications are provided in the [paper]:contentReference[oaicite:5]{index=5}.

---

## 📝 License
MIT License

