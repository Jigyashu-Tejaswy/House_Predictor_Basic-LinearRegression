# House Price Prediction using Linear Regression

This project uses machine learning to estimate house prices based on various numerical and categorical features. The model is trained using linear regression on the popular Ames Housing dataset.

## 📁 Project Structure

```
house-price-predictor/
├── data/               # Contains training CSV
├── notebook/           # Jupyter notebook or Python script
└── README.md
```

## 📊 Dataset

The dataset includes home sale prices and features such as:
- Living area (square feet)
- Overall quality
- Year built
- Number of garages, bathrooms, etc.

## 🧪 Technologies Used

- Python
- Pandas, NumPy
- scikit-learn
- Streamlit (for UI)

## ▶️ How to Use

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Use the notebook in `/notebook` to train the model.

3. Run the app:
```bash
cd app
streamlit run app.py
```

## 📌 Note

You must download the **train.csv** file from the [Ames Housing dataset on Kaggle](https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data) and place it inside the `/data` folder.

## 👨‍💻 Author

This project was created as a hands-on machine learning task using real-world housing data.
