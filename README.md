
# 🌿 Bean Leaf Disease Detection using DenseNet121

This project implements a **Deep Learning model for detecting bean leaf diseases** using the **DenseNet121 Convolutional Neural Network architecture**.

The model classifies bean leaf images into three categories:
- Angular Leaf Spot
- Bean Rust
- Healthy

---

# 📌 Project Overview

Bean crops are important for agriculture, but leaf diseases can significantly reduce crop yield.  
This project uses **Deep Learning and Computer Vision** to automatically detect diseases in bean leaves.

The model is trained on a dataset of **990 images** and achieves an accuracy of approximately **90%**.

---

# 🧠 Model Architecture

The project uses the **DenseNet121 CNN architecture**.

Pipeline:

1. Data Collection
2. Image Preprocessing
3. Dataset Splitting
4. DenseNet121 Model
5. Model Training
6. Performance Evaluation

---

# 📊 Dataset Information

Dataset Source:
Kaggle Bean Disease Dataset

Total Images: **990**

Classes:
- Angular Leaf Spot (330 images)
- Bean Rust (330 images)
- Healthy (330 images)

Image Size: **224 × 224**

---

# ⚙️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# 📈 Model Performance

Accuracy: **~90%**

Evaluation Metrics:
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

# 🚀 How to Run the Project

### Install Dependencies

pip install -r requirements.txt

### Run Prediction

python prediction.py

---

# 📂 Project Structure

Bean-Leaf-Disease-Detection

notebook/
    bean_leaf_disease_detection.ipynb

model/
    bean_leaf_model.h5

prediction.py
requirements.txt
README.md

---

# 📷 Sample Results

The model successfully detects diseases from bean leaf images.

Example Output:

Prediction: Bean Rust

---

# 🔮 Future Improvements

- Real-time disease detection
- Mobile application integration
- Larger dataset training
- Field deployment for farmers

---

# 👨‍💻 Author

Aditya Sain

B.Tech Final Year Student  
Artificial Intelligence & Machine Learning Enthusiast

---

# ⭐ If you like this project

Please ⭐ star this repository.
