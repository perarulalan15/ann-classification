# ANN-Classification  
> Artificial Neural Network-based classification using the Churn Modeling dataset.

## 🧠 Overview  
This project demonstrates how to build and deploy a Neural Network classifier to predict whether a customer is likely to churn.  
It covers:
- Data preprocessing (scaling + encoding)
- ANN model building and training
- Hyperparameter tuning
- Saving/loading models and encoders
- Making predictions from new inputs
- Simple web app interface for prediction


## ✅ Key Features
- Complete ML pipeline from raw dataset to deployable model
- Proper handling of categorical and numerical features
- ANN built using **Keras / TensorFlow**
- Ready-to-use prediction flow for new customer records
- Simple UI/app integration (`app.py`)

## 🛠️ Setup & Installation
```bash
git clone https://github.com/perarulalan15/ann-classification.git
cd ann-classification

# optional - create virtual env
python3 -m venv venv
source venv/bin/activate     # Windows: venv\Scripts\activate

pip install -r requirements.txt
