
# Customer Churn Prediction (ANN + Streamlit)

This project predicts **customer churn** using an Artificial Neural Network (ANN) built with TensorFlow/Keras.  
The interactive web application is built with **Streamlit**.

---

## 📂 Project Structure
```

├── app.py                         # Streamlit web app
├── churn modelling \_ann.ipynb     # Model training notebook
├── prediction.ipynb               # Model testing notebook
├── Churn\_Modelling - Churn\_Modelling.csv  # Dataset
├── model.h5                       # Trained ANN model
├── scaler.pkl                     # Scaler for numerical features
├── label\_encoder\_gender.pkl       # LabelEncoder for Gender
├── onehot\_encoder\_geo.pkl         # OneHotEncoder for Geography
├── requirements.txt               # Dependencies

````

---

## ⚙️ Features
- User-friendly **Streamlit interface**
- Encoders & scaler applied automatically
- Neural Network (`model.h5`) predicts churn probability
- Output includes:
  - **Probability of churn**
  - **Alert message** (🚨 Likely to churn / ✅ Not likely)

---

## 🚀 Installation & Setup

### 1️⃣ Clone Repository
```bash
git clone https://github.com/<your-username>/customer-churn-ann.git
cd customer-churn-ann
````

### 2️⃣ Create Virtual Environment (optional but recommended)

```bash
python -m venv venv
source venv/bin/activate   # On Mac/Linux
venv\Scripts\activate      # On Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Run Streamlit App

```bash
streamlit run app.py
```

---

## 🎯 Usage

* Select **Geography** and **Gender** from dropdowns
* Enter values for **Age, Balance, Credit Score, Salary, etc.**
* Click **Predict Churn**
* Get prediction with:

  * Churn Probability
  * Visual alert 🚨 ✅
## Streamlit app link : https://bhuman-17-churn-model-ann-app-zvljoy.streamlit.app/

## Screenshot
<img width="1347" height="739" alt="image" src="https://github.com/user-attachments/assets/8f6d851c-87e4-451e-bc6f-63f57068ad35" />

