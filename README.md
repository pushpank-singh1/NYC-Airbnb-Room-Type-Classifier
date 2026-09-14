# 🏠 NYC Airbnb Room Type Classifier

> A machine learning web application that predicts whether an Airbnb listing in New York City is an **Entire Home/Apt, Private Room, or Shared Room** based on listing, location, pricing, availability, and host-related features.

---

## 🚀 Live Demo

🌐 **Try the application:**

https://nyc-airbnb-room-type-classifier.onrender.com/

Enter the details of an Airbnb listing and the application predicts the most likely room type along with prediction probabilities.

---

## 📌 Overview

**NYC Airbnb Room Type Classifier** is a machine learning classification project built using NYC Airbnb listing data.

The application analyzes characteristics such as:

* 📍 Geographic location
* 💰 Price per night
* 🌙 Minimum nights
* ⭐ Number of reviews
* 📈 Reviews per month
* 👤 Number of listings managed by the host
* 📅 Availability throughout the year
* 🏙️ Borough / neighbourhood group
* 📌 Specific neighbourhood

Based on these features, the trained machine learning pipeline predicts the room type of an Airbnb listing.

The trained model is served through a **FastAPI REST API**, while a lightweight web interface allows users to enter listing information and interact with the prediction system.

---

## ✨ Features

* 🏠 Predicts Airbnb room type
* 📍 Uses NYC location information
* 💰 Considers listing price and minimum stay
* ⭐ Uses review-related features
* 👤 Considers host listing count
* 📅 Considers annual availability
* 📊 Returns prediction probabilities
* ⚡ Fast predictions through FastAPI
* ✅ Input validation using Pydantic
* 🌐 Deployed online using Render
* 🖥️ Simple and interactive web interface
* 🧪 Includes an example input option

---

## 🎯 Prediction Classes

The model predicts one of the following Airbnb room types:

| Class                  | Description                                    |
| ---------------------- | ---------------------------------------------- |
| 🏡 **Entire Home/Apt** | The guest has the entire property              |
| 🚪 **Private Room**    | The guest has a private room within a property |
| 🤝 **Shared Room**     | The guest shares the room/property space       |

---

## 🧠 Machine Learning

### Problem Type

**Multi-class Classification**

The objective is to classify an Airbnb listing into one of three room-type categories.

```text
Listing Features
       ↓
Data Preprocessing
       ↓
Trained ML Pipeline
       ↓
Classification
       ↓
Room Type + Probabilities
```

The trained model is stored as:

```text
Model_Pipeline.pkl
```

The application loads this serialized pipeline using `joblib` and directly uses it for predictions.

---

## 📊 Input Features

The prediction API accepts the following features:

| Feature                          | Description                                       |
| -------------------------------- | ------------------------------------------------- |
| `latitude`                       | Geographic latitude of the listing                |
| `longitude`                      | Geographic longitude of the listing               |
| `price`                          | Price per night in USD                            |
| `minimum_nights`                 | Minimum number of nights required                 |
| `number_of_reviews`              | Total number of reviews                           |
| `reviews_per_month`              | Average reviews received per month                |
| `calculated_host_listings_count` | Number of listings managed by the host            |
| `availability_365`               | Number of days the listing is available in a year |
| `neighbourhood_group`            | NYC borough / neighbourhood group                 |
| `neighbourhood`                  | Specific NYC neighbourhood                        |

These are the same features defined in the FastAPI backend.

---

## 🔄 Prediction Workflow

```text
User Input
    │
    ▼
Web Interface
    │
    ▼
FastAPI /predict Endpoint
    │
    ▼
Pydantic Input Validation
    │
    ▼
Pandas DataFrame
    │
    ▼
Model_Pipeline.pkl
    │
    ├───────────────┐
    ▼               ▼
Prediction      Probability
    │               │
    └───────┬───────┘
            ▼
      Result Display
```

The API converts the validated input into a Pandas DataFrame and passes it to the trained pipeline. It then returns both the predicted class and probability values.

---

## 🔌 API

The backend is built using **FastAPI**.

### Prediction Endpoint

```http
POST /predict
```

### Example Request

```json
{
  "latitude": 40.7128,
  "longitude": -74.0060,
  "price": 150,
  "minimum_nights": 3,
  "number_of_reviews": 24,
  "reviews_per_month": 1.2,
  "calculated_host_listings_count": 1,
  "availability_365": 180,
  "neighbourhood_group": "Manhattan",
  "neighbourhood": "Williamsburg"
}
```

### Example Response

```json
{
  "Predicted_room_type": "Entire home/apt",
  "Probability": [
    0.87,
    0.10,
    0.03
  ]
}
```

The actual probability ordering corresponds to the class ordering learned by the trained scikit-learn model.

---

## ✅ Input Validation

The API uses **Pydantic** to validate incoming data.

Examples of validation rules include:

* Latitude must be between `-90` and `90`
* Longitude must be between `-180` and `180`
* Price must be greater than `0`
* Minimum nights must be between `1` and `365`
* Number of reviews cannot be negative
* Reviews per month cannot be negative
* Availability must be between `0` and `365`
* Neighbourhood fields cannot be empty

These validation rules are implemented directly in the FastAPI request model.

---

## 🛠️ Tech Stack

### Machine Learning

* Python
* Pandas
* Scikit-learn
* Joblib

### Backend

* FastAPI
* Uvicorn
* Pydantic

### Frontend

* HTML
* CSS
* JavaScript

### Deployment

* Render

The current project requirements include FastAPI `0.115.6`, Uvicorn `0.34.0`, Pydantic `2.10.4`, Pandas `2.2.3`, Scikit-learn `1.6.1`, and Joblib `1.4.2`.

---

## 🏗️ Application Architecture

```text
                  ┌─────────────────────┐
                  │     Web Frontend    │
                  │    HTML/CSS/JS      │
                  └──────────┬──────────┘
                             │
                             │ POST /predict
                             ▼
                  ┌─────────────────────┐
                  │       FastAPI       │
                  │      main.py        │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │  Pydantic Validation│
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │  Model_Pipeline.pkl│
                  │   Scikit-learn     │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │   Room Type +       │
                  │   Probabilities     │
                  └─────────────────────┘
```

---

## 📂 Project Structure

```text
NYC-Airbnb-Room-Type-Classifier/
│
├── .vscode/
│
├── Model_Pipeline.pkl
│   └── Trained machine learning pipeline
│
├── main.py
│   └── FastAPI backend and prediction API
│
├── index.html
│   └── Web interface
│
├── style.css
│   └── Application styling
│
├── script.js
│   └── Frontend logic and API interaction
│
├── requirements.txt
│   └── Python dependencies
│
├── runtime.txt
│   └── Runtime configuration
│
└── README.md
```

This structure reflects the files currently present in the GitHub repository.

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/pushpank-singh1/NYC-Airbnb-Room-Type-Classifier.git
```

### 2. Navigate to the project directory

```bash
cd NYC-Airbnb-Room-Type-Classifier
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Locally

Start the FastAPI server:

```bash
uvicorn main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

FastAPI's interactive API documentation will be available at:

```text
http://127.0.0.1:8000/docs
```

The prediction endpoint can be accessed at:

```text
http://127.0.0.1:8000/predict
```

---

## 🖥️ Using the Application

1. Open the web application.
2. Enter the Airbnb listing's location.
3. Enter pricing and stay information.
4. Enter review information.
5. Enter host and availability details.
6. Click **Predict Room Type**.
7. View the predicted room type and prediction probabilities.

The deployed interface currently includes fields for latitude, longitude, borough, neighbourhood, price, minimum nights, availability, reviews, and host listing count.

---

## 📸 Screenshots

You can add screenshots of the deployed application here.

Recommended screenshots:

### 🏠 Prediction Form

![NYC Airbnb Room Type Predictor](screenshots/home.png)

### 📊 Prediction Result

![Prediction Result](screenshots/result.png)

Recommended repository structure:

```text
screenshots/
├── home.png
└── result.png
```

---

## 📈 Model Output

The application returns two important pieces of information:

### Predicted Room Type

The most likely room category predicted by the classifier.

### Prediction Probability

The model also returns the probability distribution across the available classes.

This provides more information than simply returning a single class label and allows the application to communicate how strongly the model favors each class.

The FastAPI implementation uses both `model.predict()` and `model.predict_proba()` to generate these outputs.

---

## 🔮 Future Improvements

* 📊 Add model performance metrics to the application
* 📈 Display probability distributions as charts
* 🗺️ Add an interactive NYC map
* 📍 Automatically derive neighbourhood information from coordinates
* 🧠 Compare multiple classification algorithms
* 🔍 Add feature importance / explainability
* 📱 Improve mobile responsiveness
* 🎨 Add more interactive visualizations
* 🧪 Add automated API and model tests
* 🔄 Add continuous deployment through GitHub Actions

---

## ⚠️ Limitations

* Predictions depend on the quality and distribution of the training data.
* The model is specifically designed around NYC Airbnb listing characteristics.
* Predictions should not be interpreted as guaranteed Airbnb room classifications.
* Probability values represent model confidence, not certainty.
* Model performance may change when presented with listings that differ significantly from the training data.

---

## 📚 Key Concepts Demonstrated

This project demonstrates practical experience with:

* Multi-class Classification
* Machine Learning Pipelines
* Scikit-learn
* Feature Preprocessing
* Model Serialization
* Joblib
* FastAPI
* REST APIs
* Pydantic Validation
* Pandas
* HTML/CSS/JavaScript
* Model Deployment
* Git & GitHub

---

## 👨‍💻 Author

**Pushpank Singh**

AI/ML Engineer | Machine Learning & Data Science Enthusiast

* GitHub: https://github.com/pushpank-singh1
* LinkedIn: https://www.linkedin.com/in/pushpanksingh/

---

## ⭐ Support

If you found this project interesting, consider giving the repository a ⭐ on GitHub.

**GitHub Repository:**
https://github.com/pushpank-singh1/NYC-Airbnb-Room-Type-Classifier

**Live Demo:**
https://nyc-airbnb-room-type-classifier.onrender.com/

---

## 📄 License

This project is intended for educational and demonstration purposes.
