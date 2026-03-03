# 🌍 Tanzania Tourism Expenditure Prediction

## 📌 Project Description
This is a Machine Learning web application built using Streamlit.
The application predicts how much money a tourist is expected to spend when visiting Tanzania.

---

## 🚀 Features
- User-friendly input form
- Data preprocessing using OneHotEncoder and StandardScaler
- Trained HistGradientBoosting model
- Real-time prediction using Streamlit
- Clean and interactive UI

---

## 🛠 Tech Stack
- Python
- Streamlit
- Scikit-learn
- Pandas
- NumPy
- Joblib

---

## 📂 Project Structure
Tanzania-Tourism-Prediction-App/
│
├── app.py
├── model/
│ └── histgradient-tanzania-tourism-model.pkl
├── preprocessing/
│ ├── scaler.pkl
│ └── one-hot-encoder.pkl
├── images/
│ └── tanzania-mount-kilimanjaro.jpg
└── README.md

---

## ⚙️ Installation Steps

### 1️⃣ Clone the Repository
git clone https://github.com/dhanashri9294/Tanzania-Tourism-Prediction-App.git

### 2️⃣ Create Virtual Environment
python -m venv venv


### 3️⃣ Activate Environment
Windows:

venv\Scripts\activate


### 4️⃣ Install Requirements

pip install -r requirements.txt


---

## ▶️ Run the Application

python -m streamlit run app.py


---

## 📊 Output
The model predicts expected tourism expenditure range in Indian Rupees.

---

## 👩‍💻 Author
Dhanashree Kamble
