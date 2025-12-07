🌿 Leaf Disease Detection using EfficientNet & TensorFlow

A Proprietary Machine Learning Project by Ameer Sohail Aurnab

This project detects plant leaf diseases using a deep learning model built on EfficientNetB0.
It includes a Streamlit web interface, TensorFlow-based prediction pipeline, and useful disease details for end-users.

This repository contains only the source code.
Large files (dataset, models, virtual environments) are excluded to keep the repo lightweight.

🚀 Features

🌱 Detects multiple plant leaf diseases (Tomato, Potato, Rice & more)

🔍 Uses EfficientNetB0 for high-accuracy predictions

⚡ Fast inference pipeline optimized for real-time use

🖥️ Interactive Streamlit web app interface

📱 Includes a TFLite model for mobile deployment (ignored in Git)

📘 Displays disease causes, symptoms, treatment advice

📂 Project Structure
leaf-disease-detect/
│
├── app.py                     # Streamlit main UI
├── predict.py                 # Model prediction logic
├── disease_info.py            # Disease information dictionary
├── convert_to_tflite.py       # Convert .h5 model to .tflite
├── train_efficientnet.py      # Training script for EfficientNet
├── labels.json                # Class label mapping
│
├── best_model.h5              # Large trained model (ignored)
├── leaf_model.tflite          # TFLite model for deployment (ignored)
│
├── PlantVillage/              # Dataset (ignored)
├── venv/                      # Python virtual environment (ignored)
├── .gitignore                 # Git ignore rules
└── README.md                  # Project documentation

🧪 Model Development

The model is trained using:

EfficientNetB0 (transfer learning)

Image size: 224 × 224

Optimizer: Adam

Loss: Categorical Crossentropy

Metrics: Accuracy

To train:

python train_efficientnet.py


To convert to TFLite:

python convert_to_tflite.py

🖥️ Running the Streamlit App

Install required packages:

pip install -r requirements.txt


Run the web app:

streamlit run app.py


Upload a leaf image → get instant prediction + disease information.

📦 Requirements

Create a requirements.txt with:

tensorflow
numpy
opencv-python
pillow
streamlit
efficientnet

📊 Prediction Output Includes:

Predicted disease name

Confidence percentage

Disease details:

Symptoms

Causes

Treatment

📌 Notes

The dataset and trained models (.h5, .tflite) are too large for GitHub and are excluded via .gitignore.

Only source code is included in this repository.

🔐 License (Proprietary)
This project is proprietary and all rights are reserved.

Unauthorized copying, modification, distribution, or use of this software,
in whole or in part, is strictly prohibited.

© 2025 Ameer Sohail Aurnab — All Rights Reserved.

🤝 Contact

For permission requests or inquiries:

Ameer Sohail Aurnab
📧 Email: aurnabar209@gmail.com
