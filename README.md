# 🌸 Iris Classification · Perceptron from Scratch

> Perceptron implemented from scratch in Python to classify Iris flowers, served as an interactive Streamlit app.

A single-layer **perceptron written from scratch** (no ML library for the model itself) that predicts the Iris species
from flower measurements. The trained model is pickled and served through a small **Streamlit** app where you can
enter sepal and petal sizes and get an instant prediction.

## Highlights
- Perceptron class implemented manually: weight updates, learning rate and prediction logic
- Model trained in a Jupyter notebook, then saved with `pickle`
- Streamlit UI with numeric inputs for each flower measurement

## Tech
Python · NumPy · Jupyter · Streamlit

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

---

<sub>Built by [William Luvianus](https://liamsdev.github.io) · Informatics @ Universitas Atma Jaya Yogyakarta</sub>
