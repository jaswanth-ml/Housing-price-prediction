# Housing Price Prediction
**Project Type:** Machine Learning – Regression  
**Language/Tools:** Python, Pandas, NumPy, Scikit-learn, Matplotlib/Seaborn
## 🔹 Project Overview
This project predicts **housing prices** based on multiple features:  

- `longitude` – Geographic coordinate  
- `latitude` – Geographic coordinate  
- `housing_median_age` – Median age of the houses  
- `total_rooms` – Total number of rooms  
- `total_bedrooms` – Total number of bedrooms  
- `population` – Number of people in the area  
- `households` – Number of households  
- `median_income` – Median income of the area  
- `ocean_proximity` – Distance to the ocean  

The goal is to provide accurate price predictions (`median_house_value`) for houses based on these features.
## 🔹 Problem Statement
Housing prices vary based on multiple factors. Accurately predicting house prices helps:  
- Buyers make informed decisions  
- Sellers set competitive prices  
- Real estate businesses estimate market value
## 🔹 Dataset
- **File:** `housing.csv`  
- **Features include:**  
  - `longitude` – Geographic coordinate  
  - `latitude` – Geographic coordinate  
  - `housing_median_age` – Median age of the houses  
  - `total_rooms` – Total number of rooms  
  - `total_bedrooms` – Total number of bedrooms  
  - `population` – Number of people in the area  
  - `households` – Number of households  
  - `median_income` – Median income of the area  
  - `ocean_proximity` – Distance to the ocean  
- **Target variable:** `median_house_value` – Price of the house
## 🔹 Key Steps / Workflow
1. **Data Cleaning & Splitting**  
   - Load `housing.csv`  
   - Create `income_cat` to stratify data  
   - Split data into training and input (for inference) sets  

2. **Feature Engineering**  
   - Identify numeric attributes (`total_rooms`, `total_bedrooms`, etc.)  
   - Identify categorical attributes (`ocean_proximity`)  

3. **Data Preprocessing Pipeline**  
   - Numeric Pipeline: Impute missing values using median, scale features with StandardScaler  
   - Categorical Pipeline: Encode categorical feature using OneHotEncoder  
   - Combine pipelines using ColumnTransformer  

4. **Model Training**  
   - Train a `RandomForestRegressor` on preprocessed features  
   - Save trained model as `model.pkl` and pipeline as `pipeline.pkl`  

5. **Inference**  
   - Load `model.pkl` and `pipeline.pkl`  
   - Transform new input data (`input.csv`)  
   - Predict house prices and save results to `output.csv`
## 🔹 Results
- Best model: **Random Forest Regressor**  
- Root Mean Squared Error (RMSE): *example: 18420* (update with your actual results if you have them)  
- Insights: Median income, total rooms, and location (`ocean_proximity`) have the highest impact on housing prices.
## 🔹 How to Run
1. Clone the repo:  
   ```bash
   git clone https://github.com/jaswanth-ml/Housing-price-prediction.git
2. Install required libraries:
    pip install -r requirements.txt
3. Run the main script for training and inference:
    python finalproject.py
4. Check output.csv for predicted house prices

## 🔹 Folder / File Structure
Housing-price-prediction/
│
├── finalproject.py       # Main Python script
├── housing.csv           # Dataset
├── input.csv             # Sample input for inference
├── output.csv            # Predicted house prices
├── .gitignore            # Ignore large files
└── README.md             # Project overview and instructions

## 🔹 Author
**Jaswanth Ch**  
- GitHub: [https://github.com/jaswanth-ml](https://github.com/jaswanth-ml)  
- Email: chodimallajaswanth@gmail.com

    

