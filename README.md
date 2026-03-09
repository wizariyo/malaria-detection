# 🦟 Malaria Detection — AI-Powered Cell Classifier

> **By YATHAARTH BHARDWAJ**

An AI-powered web application that detects **malaria-infected blood cells** from microscopy images using multiple deep learning architectures served via a Flask backend.

---

## 🧠 Models Used

| Model | Type | Purpose |
|---|---|---|
| **CustomCNN** | Custom Architecture | Baseline CNN trained from scratch |
| **MobileNetV2** | Transfer Learning | Lightweight, fast inference |
| **EfficientNetB0** | Transfer Learning | High accuracy, efficient computation |

All models perform **binary classification**: `Parasitized` vs `Uninfected`

---

## 📁 Project Structure

```
malaria-detection/
├── app.py                    # Flask web application
├── src/
│   └── train_malaria_models.py  # Multi-model training script
├── templates/
│   └── index.html            # 3D animated web UI
├── static/
│   └── style.css             # Styles
├── models/                   # Saved trained models (not included, train first)
├── uploads/                  # Temporary uploaded images
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Prerequisites
- Python 3.9+ (recommended via [Anaconda](https://anaconda.org/anaconda/anaconda-navigator))

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Or individually:
```bash
pip install numpy pandas scikit-learn matplotlib scipy seaborn tensorflow Flask Pillow
```

---

## 🚀 Train the Models

Download the [Malaria Cell Images Dataset](https://www.kaggle.com/iarunava/cell-images-for-detecting-malaria) and place it inside a `data/` folder.

Then run:

```bash
python src/train_malaria_models.py
```

This trains **3 models** (CustomCNN, MobileNetV2, EfficientNetB0) and saves the best checkpoints to the `models/` directory.

---

## 🌐 Run the Web App

```bash
python app.py
```

Then open your browser at:
```
http://127.0.0.1:5000
```

Upload a blood cell image (`.jpg`, `.png`, `.jpeg`) and the app will:
1. Preprocess the image
2. Run inference across all available models
3. Display the prediction result with confidence

---

## 📦 Requirements

```
numpy
pandas
scikit-learn
matplotlib
scipy
seaborn
tensorflow
Flask
Pillow
```

---

## 📊 Model Performance

| Model | Notes |
|---|---|
| CustomCNN | Trained from scratch on cell images |
| MobileNetV2 | Transfer learning, fast & lightweight |
| EfficientNetB0 | Best trade-off between speed and accuracy |

---

## 🔬 About the Dataset

The [Malaria Cell Images Dataset](https://www.kaggle.com/iarunava/cell-images-for-detecting-malaria) contains:
- **27,558** cell images
- Two classes: `Parasitized` and `Uninfected`
- Sourced from the NIH

---

## 👤 Author

**YATHAARTH BHARDWAJ**  
GitHub: [@wizariyo](https://github.com/wizariyo)

---

## 📄 License

MIT License
