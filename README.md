# Plant Disease Prediction using CNN

A deep learning project that uses Convolutional Neural Networks (CNN) to predict and classify plant diseases from leaf images.

## 📋 Overview

This project implements a CNN-based model to detect diseases in plants by analyzing images of their leaves. It helps farmers and agricultural experts identify plant diseases early, enabling timely intervention and treatment.

## 🌟 Features

- Image-based plant disease detection
- Multi-class classification of various plant diseases
- Deep learning using CNN architecture
- High accuracy disease prediction
- User-friendly interface for predictions

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- OpenCV
- Jupyter Notebook

## 📁 Project Structure

```
plant-disease-prediction-cnn-deep-leanring-project/
│
├── data/                   # Dataset folder
├── models/                 # Saved models
├── notebooks/              # Jupyter notebooks
├── src/                    # Source code
├── requirements.txt        # Dependencies
└── README.md              # Project documentation
```

## 🚀 Installation

1. Clone the repository:

```bash
git clone https://github.com/prachiPanchal23/Plant-disease-prediction.git
cd Plant-disease-prediction
```

2. Create a virtual environment:

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

## 💻 Usage

1. Prepare your dataset in the `data/` folder
2. Train the model:

```bash
python train.py
```

3. Make predictions:

```bash
python predict.py --image path/to/leaf/image.jpg
```

## 📊 Model Performance

- Training Accuracy: XX%
- Validation Accuracy: XX%
- Test Accuracy: XX%

## 🎯 Supported Plant Diseases

- [List the diseases your model can detect]
- Example: Tomato Late Blight
- Example: Potato Early Blight
- Example: Corn Common Rust
- etc.


## 👥 Authors

- Prachi Panchal - [@prachiPanchal23](https://github.com/prachiPanchal23)


