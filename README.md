# 🧠 Brain Tumor Detection using VGG16

This project is a **Deep Learning-based Brain Tumor Detection System** built with **Flask** as a web application.  
It uses a **pre-trained VGG16 model** (fine-tuned on MRI images) to classify brain MRI scans into different categories of tumors.

---

## 🚀 Features
- Upload an MRI image and get an instant prediction.
- Detects **4 classes**:
  - Glioma
  - Meningioma
  - Pituitary
  - No Tumor
- Displays **prediction confidence** in percentage.
- User-friendly **Flask web interface**.

---

## 🏗️ Project Architecture
1. **Dataset Preprocessing**
   - MRI Images resized to `128x128`.
   - Normalization applied (pixel values scaled to `[0, 1]`).
   - Train-Test split for evaluation.

2. **Model**
   - **Transfer Learning with VGG16**
   - Pre-trained weights from **ImageNet**.
   - Custom fully connected layers added for classification.
   - Optimized with Adam optimizer and categorical cross-entropy.

3. **Web App**
   - Built with **Flask**.
   - Users can upload MRI scans.
   - Model predicts tumor type + confidence score.
   - Uploaded image + results displayed on webpage.

---

## ⚙️ Installation


Clone the repository:
```bash
git clone https://github.com/Anshulnamdev07/Brain_tumor_detection.git 


pip install -r requirements.txt