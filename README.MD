# 🎓 Student Performance Prediction using Support Vector Machine (SVM)

## 📌 Project Overview
This project predicts whether a student will pass or fail using a Support Vector Machine (SVM) classification model.

The model analyzes academic features such as study hours, attendance percentage, and previous exam scores to classify student performance.

This project demonstrates an end-to-end Machine Learning classification workflow.

---

## 🛠 Technologies Used
- Python
- Pandas
- Scikit-learn
- Matplotlib

---

## 📊 Dataset Features
The dataset contains the following columns:

- StudyHours
- Attendance
- PreviousScore
- Pass (Target Variable: 1 = Pass, 0 = Fail)

---

## 🤖 Machine Learning Model
The project uses **Support Vector Machine (SVM)** from Scikit-learn.

### Why SVM?
- Finds the optimal hyperplane to separate classes
- Maximizes margin between categories
- Effective for classification problems
- Works well with feature scaling

---

## ⚙ Model Workflow
1. Load dataset
2. Perform feature scaling using StandardScaler
3. Split data into training and testing sets
4. Train SVM model
5. Evaluate performance using:
   - Accuracy Score
   - Confusion Matrix
   - Classification Report
6. Predict new student outcome

---

## 📈 Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## ▶ How to Run the Project

### Step 1: Clone the repository
git clone https://github.com/yourusername/student-performance-svm.git

### Step 2: Navigate to project folder
cd student-performance-svm

### Step 3: Install dependencies
pip install -r requirements.txt

### Step 4: Run the project
python main.py

---

## 📷 Output
- Dataset preview
- Model accuracy
- Confusion matrix
- Classification report
- Student pass/fail prediction

---

## 🎯 Learning Outcomes
- Understanding Support Vector Machines
- Feature Scaling Importance
- Binary Classification
- Model Evaluation Techniques

---

## 🚀 Future Improvements
- Use RBF kernel for nonlinear classification
- Perform hyperparameter tuning
- Use larger real-world dataset
- Deploy using Streamlit or Flask

---

## 👤 Author
Your Name