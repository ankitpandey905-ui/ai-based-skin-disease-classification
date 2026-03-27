# ai-based-skin-disease-classification
Machine learning-based skin lesion classification system for early detection of benign and malignant tumors using image processing techniques.
# 🧠 Skin Lesion Classification using Deep Learning (ResNet50)

## 📌 Overview

This project focuses on classifying skin lesions into benign and malignant categories using deep learning techniques. A pre-trained ResNet50 model is used with transfer learning to improve accuracy and performance on medical image data.

---

## 🎯 Objective

* To detect and classify skin lesions as benign or malignant
* To assist early diagnosis of skin cancer using AI
* To leverage transfer learning for improved model performance

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* Deep Learning (CNN)
* ResNet50 (Transfer Learning)
* NumPy, Matplotlib

---

## 📊 Dataset

* Image dataset of skin lesions
* Organized into training and validation sets
* Images resized to 224x224 for model input

---

## ⚙️ Workflow

1. **Data Loading**

   * Loaded dataset using `image_dataset_from_directory`

2. **Data Preprocessing**

   * Rescaling (Normalization)
   * Data Augmentation (Flip, Rotation, Zoom)

3. **Model Building**

   * Used pre-trained **ResNet50 (ImageNet weights)**
   * Frozen base layers
   * Added custom dense layers + dropout

4. **Model Compilation**

   * Optimizer: Adam
   * Loss: Binary Crossentropy
   * Metric: Accuracy

5. **Training**

   * Applied class weights to handle imbalance
   * Trained on augmented dataset

---

## 📈 Results

* Successfully classified skin lesions using deep learning
* Improved performance using transfer learning and augmentation
* (👉 Add accuracy here if available)

---

## 🚀 Key Features

* Transfer Learning with ResNet50
* Data Augmentation for better generalization
* Binary Classification (Benign vs Malignant)
* Optimized using Adam optimizer

---

## 🔮 Future Improvements

* Fine-tune ResNet50 layers for better accuracy
* Use larger dataset (ISIC dataset)
* Deploy model as web application
* Add real-time image prediction

---

## 📌 Conclusion

This project demonstrates the effectiveness of deep learning and transfer learning in medical image classification. It highlights how AI can support early detection of skin cancer and improve healthcare decision-making.

---

## 🔗 Author

**Ankit Kumar Pandey**
