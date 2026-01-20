# Plant Disease Recognition Mobile App 

A cross-platform **Plant Disease Recognition application** that uses **on-device Machine Learning** to detect plant diseases from leaf images.  
Designed to assist **farmers and researchers** with fast, accurate, and offline-capable disease identification.

---

## Key Features

-  Leaf image capture & upload
-  On-device disease detection using TensorFlow Lite
-  Real-time prediction with confidence score
-  Optional backend logging & analytics
-  Works offline (ML inference on device)
-  Cloud storage for images & metadata

---

## System Architecture

**Mobile App (Android / iOS)**
- Flutter (primary)
- Optional React Native client
- Camera / Gallery access
- TensorFlow Lite inference
- API client for backend sync

**Backend (Python)**
- FastAPI REST services
- Prediction logging
- Disease metadata APIs
- Image upload handling

**ML Pipeline**
- Model training (TensorFlow / Keras)
- Model evaluation
- TensorFlow Lite conversion
- Versioned model registry

---

## Project Structure

```text
plant-disease-recognition/
├── mobile/
│   ├── flutter_app/
│   └── react_native_app/
├── backend/
│   └── app/
├── ml/
│   ├── training/
│   ├── models/
│   └── notebooks/
├── datasets/
├── devops/
├── docs/
├── .gitignore
├── README.md
└── LICENSE
