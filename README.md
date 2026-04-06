# 🫁 Chest X-Ray Pneumonia Detection

A deep learning project that classifies chest X-ray images as **Normal** or **Pneumonia** using a Custom CNN model, with an interactive **Tkinter GUI** for real-time predictions.

---

## 🖥️ Demo

### Prediction: Pneumonia (72.83%)
![Demo 1](screenshots/demo1.png)

### Prediction: Pneumonia (99.36%)
![Demo 2](screenshots/demo2.png)

---

## 📌 About

This project trains multiple deep learning models on a chest X-ray dataset and provides a desktop GUI app where users can:
- Upload any chest X-ray image
- Get instant prediction: **Normal** or **Pneumonia**
- See confidence probabilities for each class
- Automatically selects the best saved model (`best_*.h5`)

---

## 🗂️ Project Structure

```
chest-xray-pneumonia-detection/
│
├── chest_xray_prediction.ipynb   ← Full notebook (training + GUI)
├── screenshots/
│   ├── demo1.png                 ← GUI demo - Pneumonia 72.83%
│   └── demo2.png                 ← GUI demo - Pneumonia 99.36%
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/chest-xray-pneumonia-detection.git
   cd chest-xray-pneumonia-detection
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook:**
   Open `chest_xray_prediction.ipynb` in Jupyter or VS Code and run all cells.

---

## 🧠 Models Used

| Model            | Type              |
|------------------|-------------------|
| Custom CNN       | Built from scratch |
| EfficientNet     | Transfer Learning  |
| VGG16            | Transfer Learning  |

The GUI **auto-selects** the best available model (files named `best_*.h5` or `best_*.keras`).

---

## 🕹️ How to Use the GUI

1. Run the last cell in the notebook
2. A window will open — click **"اختر صورة"** to upload a chest X-ray
3. Click **"تنبؤ"** to get the prediction
4. Results show: predicted class + confidence percentages

---

## 📦 Requirements

- Python 3.8+
- TensorFlow / Keras
- OpenCV
- Pillow
- NumPy, Pandas
- Matplotlib, Seaborn
- scikit-learn
- tkinter (built-in with Python)
- gdown (for dataset download)

---

## 📊 Dataset

The dataset is automatically downloaded from Google Drive when you run the notebook.  
It contains chest X-ray images split into:
- `train/` — NORMAL & PNEUMONIA
- `val/` — NORMAL & PNEUMONIA
- `test/` — NORMAL & PNEUMONIA

---

## 📝 Notes

- The model may show a bias warning toward Pneumonia if training data is imbalanced
- Images are resized to **224×224** before prediction
- Softmax normalization is applied automatically if needed
