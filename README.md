💻 Laptop Price Predictor
A Machine Learning web app built with Streamlit that predicts laptop prices based on user-provided specifications like brand, RAM, storage, CPU, GPU, and display features.

🚀 Features
User-friendly Streamlit interface

Real-time price prediction

Supports multiple laptop configurations

Automatic feature processing (e.g., PPI calculation)

Trained ML pipeline for accurate predictions

🧠 Tech Stack
Python

Pandas, NumPy

Scikit-learn

Streamlit

Pickle

📂 Project Structure
￼
├── app.py # Streamlit app (your code)
├── pipe.pkl # Trained ML model pipeline
├── df.pkl # Dataset for input options
└── README.md

⚙️ Installation & Setup
Clone the repository:

Bash
￼
git clone https://github.com/palakbhati/laptop-price-predictor.git
cd laptop-price-predictor
Install dependencies:

Bash
￼
pip install -r requirements.txt
Run the app:

Bash
￼
streamlit run app.py

📊 How It Works
User inputs laptop specifications

App processes features (e.g., converts categorical data, calculates PPI)

Model predicts the log price

Final price is obtained using exponential transformation

📸 Demo
https://laptop-pricing-predictor-ml.onrender.com/

📌 Future Improvements
Improve model accuracy
Add more laptop features

Deployed on Render
