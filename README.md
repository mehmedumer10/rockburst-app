<p align="center"><img src="docs/images/banner.jpg" alt="RockburstAI banner" width="100%"></p>

# RockburstAI

A full-stack web app that predicts the dynamic tensile strength (Td) of rock from six laboratory measurements. Users sign up, enter the measurements, get a prediction in MPa, and keep a history of every prediction they have made.

<p align="center"><img src="docs/images/how-it-works.png" alt="How RockburstAI works" width="100%"></p>

## Parts

| Path | What it is |
| --- | --- |
| `frontend/` | React app: landing, sign-up and sign-in, prediction form, dashboard, history, profile and about pages |
| `backend/app.py`, `backend/predictor.py` | Flask API that loads the model and returns a prediction |
| `backend/lambda_handler.py`, `backend/Dockerfile` | Packaging for AWS Lambda as a container image |
| `production_model/` | Trained model and `feature_info.json` with the input names, units and training ranges |

## Model

Six inputs: rock density, specimen diameter, Young's modulus, static tensile strength, loading rate and test method (direct or indirect). The production model is a weighted blend, effectively 0.91 × LightGBM + 0.09 × CatBoost, trained on 196 laboratory tests.

| Evaluation | Result |
| --- | --- |
| Held-out 30% test set | R² 0.9848, RMSE 4.92 MPa |
| 5-fold cross-validation, 10 repeats | R² 0.919 |
| Leave one lithology out | RMSE 14.8 MPa |

## Results

<p align="center"><img src="docs/images/results.png" alt="RockburstAI results" width="100%"></p>

The last row is the important caveat: when a whole rock type is held out, error roughly triples. The model interpolates within rock types it has seen and should not be used on a new lithology without new tests. The prediction form shows the training range of every input for this reason.

## Run it

```bash
# backend
cd backend
pip install -r requirements.txt
python app.py

# frontend
cd frontend
npm install
npm start
```

The front end reads the API address from `REACT_APP_API_URL`. Firebase needs your own project: put the web config in `frontend/src/firebase/` and keep any service-account key out of the repository (it is listed in `.gitignore`).

## Author

Muhammad Umer Khan, [Neurals Solutions](https://neuralssolutions.com) · [Kaggle](https://www.kaggle.com/mehmedumer0028)
