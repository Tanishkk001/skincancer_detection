# 🩺 ISIC 2024 – Skin Cancer Detection with 3D-TBP

## 📌 Project Overview

This project is developed as part of the **ISIC 2024 Skin Cancer Detection Challenge**, an international competition focused on building reliable AI systems for the early detection of **malignant skin lesions**.

The objective is to develop a robust machine learning pipeline capable of distinguishing **malignant** from **benign** skin lesions using images captured in real-world conditions, similar to those taken with smartphones in primary healthcare settings.

Unlike traditional dermoscopic datasets collected under controlled clinical environments, the ISIC 2024 dataset contains images with varying lighting conditions, backgrounds, and image quality, making the classification task significantly more challenging and realistic.

---

## 🎯 Objectives

- Detect malignant skin lesions from skin images.
- Improve early skin cancer screening using AI.
- Build robust models that generalize well to real-world images.
- Combine image information with patient metadata for better predictions.

---

## 📂 Dataset

The project uses the **ISIC 2024 Skin Cancer Detection Dataset**, which includes:

- High-resolution skin lesion images
- Patient metadata
- Thousands of patients across three continents
- Highly imbalanced class distribution (benign vs malignant)

---

## 🛠️ Methodology

### 1. Exploratory Data Analysis (EDA)

Performed extensive analysis to understand:

- Class distribution
- Missing values
- Metadata relationships
- Image characteristics
- Feature correlations

---

### 2. Image Classification

Deep Learning models were trained to extract meaningful visual features from lesion images.

Models explored include:

- EfficientNet
- ResNet

Techniques used:

- Image preprocessing
- Data augmentation
- Transfer learning
- Fine-tuning

---

### 3. Tabular Machine Learning

Patient metadata was modeled separately using Gradient Boosted Decision Tree algorithms.

Models used:

- XGBoost
- LightGBM
- CatBoost

These models effectively capture structured clinical information and complement image-based predictions.

---

### 4. Handling Class Imbalance

Since malignant cases are much fewer than benign samples, several balancing techniques were applied:

- Focal Loss
- Stratified Sampling
- Faiss-based Undersampling

These methods help reduce model bias and improve minority class detection.

---

### 5. Multimodal Learning

Image features extracted from CNN models were combined with patient metadata to build a multimodal prediction pipeline.

This approach improves performance by leveraging both visual and clinical information.

---

### 6. Ensemble Learning

Predictions from multiple models were combined using ensemble techniques to improve overall robustness and accuracy.

---

## 📁 Repository Structure

```
├── EDA.ipynb
├── Faiss_Balanced_Dataset.ipynb
├── Tabular_Model.ipynb
├── Image_Model.ipynb
├── Multimodal_Model.ipynb
├── Ensemble_Model.ipynb
├── README.md
```

---

## 🚀 Key Features

- Comprehensive Exploratory Data Analysis
- Deep Learning image classification
- Tabular machine learning models
- Multimodal learning pipeline
- Faiss-based dataset balancing
- Ensemble learning
- Class imbalance handling
- Transfer learning with pretrained CNNs

---

## 🧰 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- PyTorch
- EfficientNet
- ResNet
- XGBoost
- LightGBM
- CatBoost
- FAISS

---

## 📊 Workflow

1. Load and preprocess the dataset
2. Perform exploratory data analysis
3. Train CNN models on lesion images
4. Train GBDT models on patient metadata
5. Handle class imbalance
6. Combine image and metadata predictions
7. Build ensemble models
8. Evaluate model performance

---

## 📈 Results

The multimodal learning approach demonstrated improved predictive performance compared to using image or metadata models individually.

Key improvements include:

- Better detection of malignant lesions
- Improved robustness on real-world images
- Enhanced performance through ensemble learning
- More balanced predictions on imbalanced data

---

## 📚 Learning Outcomes

Through this project, the following concepts were explored:

- Medical image classification
- Transfer learning
- Convolutional Neural Networks (CNNs)
- Gradient Boosted Decision Trees
- Feature engineering
- Multimodal AI
- Ensemble learning
- Imbalanced dataset handling
- Healthcare AI applications

---

## 🔮 Future Improvements

- Vision Transformer (ViT) models
- Self-supervised pretraining
- Explainable AI (Grad-CAM, SHAP)
- Hyperparameter optimization
- Deployment as a web application
- Real-time skin lesion prediction

---

## 👨‍💻 Author

**Tanishk Agarwal**

- GitHub: https://github.com/Tanishkk001
- LinkedIn: https://www.linkedin.com/in/tanishk-agarwal-b0874731a/

---

## ⭐ Acknowledgements

- ISIC 2024 Challenge
- International Skin Imaging Collaboration (ISIC)
- Kaggle
- Open-source machine learning community

---

If you found this project helpful, consider giving it a ⭐ on GitHub!
