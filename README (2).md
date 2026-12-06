# Used Vehicle Price Predictor

**ARTI-405 Final Project | Ferris State University**\
**Team** Dylan, Eddie, Brandon, and Caden

## Project Overview and Problem Definition

The Used Vehicle Price Predictor estimates a used vehicle's price in U.S. dollars from details such as its manufacturer, model year, mileage, miles per gallon, and accident history. This is a regression problem because the model predicts a dollar amount. The Streamlit app lets users enter information for one vehicle at a time and receive an estimate from a trained Random Forest model.

## System Features

- Users enter vehicle details through a form that checks inputs such as model year, mileage, and MPG
- Based on the user's input, the app provides an estimated value in dollars.
- Users can clear results and make another prediction.

## AI System Architecture

1. **Load the trained model and preprocessing bundle.** The app loads the Random Forest regressor from `final_project_model_ARTI_405.pkl` and the fitted Min-Max scaler, numerical feature list, and feature order from `deployment_bundle.pkl`.
2. **Prepare the inputs.** The app validates the form, one-hot encodes the dropdown selections, and applies the saved scaler to the numerical inputs and binary history flags. It arranges the resulting 57 features in the order used during training.
3. **Generate the estimate.** The model predicts a price from the prepared inputs. Streamlit displays the estimate along with a summary of the submitted vehicle details.

## Installation Instructions

### 1. Install Python

Install Python 3.12 or later. To clone the repository, also install Git and Git LFS.

### 2. Get the Application Files

Keep these four files together in a folder named `deployedApp`.

| File | Purpose |
| --- | --- |
| [`app.py`](https://github.com/DylanDykeFerris/ARTI-405-FinalProject-Group1/blob/main/deployedApp/app.py) | Streamlit entry point |
| [`requirements.txt`](https://github.com/DylanDykeFerris/ARTI-405-FinalProject-Group1/blob/main/deployedApp/requirements.txt) | Python dependencies with pinned versions |
| [`deployment_bundle.pkl`](https://media.githubusercontent.com/media/DylanDykeFerris/ARTI-405-FinalProject-Group1/main/deployedApp/deployment_bundle.pkl) | Fitted scaler and feature definitions |
| [`final_project_model_ARTI_405.pkl`](https://media.githubusercontent.com/media/DylanDykeFerris/ARTI-405-FinalProject-Group1/main/deployedApp/final_project_model_ARTI_405.pkl) | Trained Random Forest model, about 885 MB |

Use GitHub's **Download raw file** button for the first two files. The two `.pkl` links download the Git LFS files directly. The following commands clone the repository and fetch only the app's LFS files.

```bash
git clone --no-checkout https://github.com/DylanDykeFerris/ARTI-405-FinalProject-Group1.git
cd ARTI-405-FinalProject-Group1
git lfs install --local --skip-smudge
git checkout main
git lfs pull --include="deployedApp/*.pkl" --exclude=""
```

### 3. Install the Dependencies and Run the App

Open a terminal in the folder containing `deployedApp`. Use these commands on macOS or Linux.

```bash
cd deployedApp
python3 -m pip install -r requirements.txt
python3 -m streamlit run app.py
```

Use these commands on Windows.

```powershell
cd deployedApp
py -m pip install -r requirements.txt
py -m streamlit run app.py
```

Open the **Local URL** printed by Streamlit. If the app reports that it cannot load the model or deployment bundle, confirm that both `.pkl` files are beside `app.py` and that Git LFS downloaded their contents.

## Application Usage

1. Select **Continue** on the welcome screen.
2. Enter a four-digit model year later than 1900, mileage as a non-negative whole number, and MPG as a non-negative number.
3. Check the accident or damage and one-owner boxes as applicable. Select the model, engine type, transmission, drivetrain and fuel type. For an electric engine, select **Electric** as the fuel type.
4. Select **Predict Used Vehicle Price** to view the estimated value and the vehicle information summary.
5. Select **Enter Another Vehicle** to clear the result and enter details for another vehicle.

The app is an educational demonstration. Treat the predicted value as an estimate.

## Evaluation Summary

The team compared five regression models on a validation set of 110,522 used-vehicle records. The Random Forest had the highest R² and the lowest errors across the three reported metrics, so it was selected for deployment.

| Model | Validation R² | Validation MAE | Validation RMSE |
| --- | ---: | ---: | ---: |
| Multiple Linear Regression | 0.7026 | $6,194.42 | $8,943.81 |
| Multilayer Perceptron | 0.9013 | $3,344.93 | $5,151.80 |
| **Random Forest** | **0.9226** | **$2,881.02** | **$4,562.51** |
| CatBoost | 0.8891 | $3,376.62 | $5,460.78 |
| XGBoost | 0.9156 | $2,957.29 | $4,764.88 |

The Random Forest's mean absolute error (MAE) means its predictions differed from the recorded prices by about $2,881 on average on the validation set. Root mean squared error (RMSE) gives larger prediction errors more weight. [Model development notebook](https://github.com/DylanDykeFerris/ARTI-405-FinalProject-Group1/blob/main/ARTI405-FinalProject-Group1-ModelDevelopment.ipynb)

## Deployment Link

[Open the Used Vehicle Price Predictor on Streamlit](https://arti-405-finalproject-group1-nbkgb72k7zkm6zs3c3nyrv.streamlit.app/)
