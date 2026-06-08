# 🌸 Iris Flower Classification AI
**DecodeLabs Industrial Training — Batch 2026 · Project 2**

A full supervised-learning pipeline that classifies Iris flowers into three species
(*Setosa*, *Versicolor*, *Virginica*) using a K-Nearest Neighbours model, served
through a Flask web application.

---

## 📁 Project Structure

```
IRIS-CLASSIFICATION-AI/        ← THIS must be your GitHub repo ROOT
│
├── model/
│   ├── iris_knn.pkl
│   └── scaler.pkl
│
├── static/
│   ├── images/
│   │   ├── confusion_matrix.png
│   │   └── dataset_viz.png
│   └── style.css
│
├── templates/
│   ├── index.html
│   └── about.html
│
├── app.py
├── train_model.py
├── render.yaml                ← Render deployment config
├── requirements.txt           ← must be at repo ROOT
├── .gitignore
└── README.md
```

> ⚠️ **Critical for Render:** `requirements.txt`, `app.py`, and `render.yaml`
> must all be at the **root** of your GitHub repository — NOT inside a subfolder.

---

## ⚙️ Local Setup & Run

```bash
# 1. Clone
git clone <your-repo-url>
cd IRIS-CLASSIFICATION-AI

# 2. Virtual environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# 3. Install
pip install -r requirements.txt

# 4. Train (run once — generates model files + images)
python train_model.py

# 5. Start server
python app.py
# → http://127.0.0.1:5000
```

---

## 🚀 Deploy to Render.com (Free)

### Step-by-step — no mistakes:

1. **Push your repo to GitHub.**
   Make sure the repo root contains `requirements.txt`, `app.py`, `render.yaml`.
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```

2. **Go to [render.com](https://render.com) → New → Web Service**

3. **Connect your GitHub repo**

4. **Render auto-detects `render.yaml`** and fills in:
   - Build Command: `pip install -r requirements.txt && python train_model.py`
   - Start Command: `gunicorn app:app`

5. **Click "Create Web Service"** — done ✅

The `render.yaml` in this repo handles everything automatically.

---

## 🧠 How It Works

| Stage | Details |
|---|---|
| **Dataset** | Fisher's Iris — 150 samples, 3 classes, 4 features |
| **Split** | 80% train / 20% test (stratified, shuffled) |
| **Scaling** | `StandardScaler` — zero mean, unit variance |
| **Algorithm** | K-Nearest Neighbours |
| **K-tuning** | Odd values 1–20 tested; best test-accuracy K selected |
| **Evaluation** | Confusion matrix · Classification report · Weighted F1 |
| **Serving** | Flask + Gunicorn, `/predict` POST endpoint |

---

## 🌐 Pages

| URL | Description |
|---|---|
| `/` | Input form + live prediction with probability bars |
| `/predict` | POST endpoint — returns JSON |
| `/about` | Project documentation, pipeline, model config |

---

## 📊 Sample Inputs

| Species | Sepal L | Sepal W | Petal L | Petal W |
|---|---|---|---|---|
| Setosa | 5.1 | 3.5 | 1.4 | 0.2 |
| Versicolor | 6.0 | 2.7 | 4.2 | 1.3 |
| Virginica | 6.7 | 3.1 | 5.6 | 2.4 |

---

## 🛠️ Tech Stack

`Python` · `Flask` · `Gunicorn` · `Scikit-Learn` · `NumPy` · `Matplotlib` · `Seaborn` · `Joblib` · `HTML5` · `CSS3` · `Vanilla JS`
