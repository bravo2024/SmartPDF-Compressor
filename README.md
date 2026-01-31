# SmartPDF Compressor 📉
### AI-Powered Intelligent Document Optimization

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.32-red.svg)](https://streamlit.io/)
[![Machine Learning](https://img.shields.io/badge/ML-Random--Forest-orange.svg)](https://scikit-learn.org/)

**SmartPDF Compressor** is an intelligent tool that uses Machine Learning to optimize PDF file size without sacrificing quality.

---

## 🧠 How It Works
Instead of blindly compressing every file, this tool analyzes the document first:
1.  **Feature Extraction:** Extracts text density, image count, and vector complexity.
2.  **ML Prediction:** A **Random Forest Classifier** predicts the best strategy:
    *   **Lossless:** For text-heavy docs (preserving sharpness).
    *   **Rasterize:** For image-heavy scans (aggressive reduction).
3.  **Active Learning:** If you override the AI's choice, it **retrains itself instantly** on your data.

## 🚀 Usage
```bash
pip install -r requirements.txt
streamlit run app.py
```

## 📊 Tech Stack
- **Frontend:** Streamlit
- **PDF Engine:** PyMuPDF (Fitz)
- **Model:** Scikit-Learn (RandomForestClassifier)
- **Data:** Pandas/Numpy

---
*Developed for AI/ML Portfolio.*
