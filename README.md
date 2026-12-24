# Delhi Metro Ridership Prediction

A Jupyter Notebook project that explores annual Delhi Metro ridership forecasting with multiple linear regression.

The notebook uses historical ridership data alongside population, fuel price, and metro network length to train a regression model, evaluate predictions, and estimate ridership for a user-specified future year.

## Repository contents

| File | Description |
| --- | --- |
| `Delhi_Metro_Ridership_prediction.ipynb` | Data exploration, model training, evaluation, and forecasting notebook |
| `Delhi_Metro_Ridership_Dataset.xlsx` | Dataset loaded by the notebook |
| `ridership_model.pkl` | Serialized model artifact included in the repository |

## Dataset fields

The notebook uses these columns from the Excel dataset:

- `Year`
- `Population_Million`
- `Fuel_Price_INR`
- `Network_Length_km`
- `Annual_Ridership_Billion` (prediction target)

## Tools and libraries

- Python
- Jupyter Notebook
- pandas and NumPy
- scikit-learn
- Matplotlib
- openpyxl (for reading the Excel workbook)

## Run the notebook

### 1. Clone the repository

```bash
git clone https://github.com/AnantSom/Metro-Ridership-prediction.git
cd Metro-Ridership-prediction
```

### 2. Create and activate a virtual environment (recommended)

Windows:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install the notebook dependencies

```bash
python -m pip install pandas numpy scikit-learn matplotlib openpyxl notebook
```

### 4. Start Jupyter

```bash
jupyter notebook
```

Open `Delhi_Metro_Ridership_prediction.ipynb` and run the cells. Keep the Excel dataset in the repository root, as the notebook reads it using the relative path `Delhi_Metro_Ridership_Dataset.xlsx`.

## Model workflow

1. Load the Excel dataset.
2. Select year, population, fuel price, and network length as input features.
3. Split the data into training and test sets.
4. Fit a scikit-learn `LinearRegression` model.
5. Evaluate predictions using RMSE and R².
6. Enter a future year to generate a forecast using the notebook's estimated input values.

## Important note

This is an educational forecasting exercise. Predictions depend on the small historical dataset and on the assumptions used to estimate future population, fuel prices, and network length. They should not be treated as official Delhi Metro forecasts or used as operational planning data.
