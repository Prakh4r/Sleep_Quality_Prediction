💤 Sleep Quality Prediction

📌 Project Overview
This project aims to predict sleep quality (Good/Bad) based on various lifestyle and health factors using Logistic Regression. The model is trained on the Sleep Health and Lifestyle Dataset, and it is deployed using Streamlit for an interactive user experience.

🎯 Objective

The goal of this project is to analyze the impact of different lifestyle habits (such as physical activity, stress level, and sleep duration) on sleep quality and build a predictive model to classify sleep quality as Good or Bad.

📂 Dataset Used

Dataset Name: Sleep Health and Lifestyle Dataset

Features:

Age

Gender

Occupation

Sleep Duration

Physical Activity Level

Stress Level

BMI Category

Heart Rate

Daily Steps

Sleep Disorder

Target Variable: Sleep Quality (Good/Bad)

🏆 Model Chosen

Logistic Regression: Selected due to its efficiency in binary classification tasks.

🔬 Data Preprocessing

Handling Missing Values

Encoding Categorical Variables using LabelEncoder

Feature Scaling using MinMaxScaler

Train-Test Split (80% training, 20% testing)

📊 Performance Metrics
Accuracy Score

Confusion Matrix

Classification Report (Precision, Recall, F1-score)

🚀 Deployment
The model is deployed using Streamlit for a user-friendly interface where users can input their parameters and get sleep quality predictions.

## 🌍 Live Demo  

🚀 Check out the live Streamlit app: [Sleep Quality Prediction](https://zcqzufcqezejcaphes3pze.streamlit.app/)


## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Prakh4r/Sleep_Quality_Prediction.git
   cd Sleep_Quality_Prediction
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Streamlit application:**
   ```bash
   streamlit run app.py
   ```

5. **Open your browser:**
   Navigate to `http://localhost:8501` to use the application.
