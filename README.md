# Vision-Based Expiry Date Detection 🧾📷

A computer vision-based system to automatically detect **Expiry Date, Manufacturing Date (MFD), and MRP** from product labels using object detection and OCR.  
Designed for **FMCG quality assurance, retail automation, and inventory validation**.

---

## 🔍 Problem Statement
Manual inspection of expiry dates on packaged goods is:
- Time-consuming
- Error-prone
- Not scalable for warehouses or retail chains

This project automates the process using **deep learning + OCR**.

---

## 🚀 Solution Overview
The system follows a **two-stage pipeline**:

1. **Object Detection**
   - Detects regions containing expiry date, MFD, and MRP
   - Trained using YOLO on a custom dataset

2. **OCR Extraction**
   - Extracts text from detected regions
   - Parses date and price formats

---

##  Tech Stack
- **Python**
- **YOLO (via Roboflow)**
- **EasyOCR**
- **OpenCV**
- **Google Colab**

---

## Dataset
- Annotated using **Roboflow**
- Custom dataset with product label images

 Working Project link:  
👉 https://universe.roboflow.com/coolstuff-rfnc5/expiry-date-detection-i3bav

---

## 🧪 Model Performance
- Precision: **~88%**
- Handles:
  - Multiple date formats
  - Different lighting conditions
  - Varying font styles

---

