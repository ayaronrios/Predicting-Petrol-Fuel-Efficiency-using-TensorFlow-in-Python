# 🚗 Fuel Efficiency Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-red)

A deep learning-based application that predicts vehicle fuel efficiency (MPG) using TensorFlow and provides real-time predictions through a Streamlit interface.

## Key Features

- Predicts vehicle fuel efficiency (MPG) using a TensorFlow neural network
- Interactive Streamlit web application for real-time predictions
- Trained using the Auto MPG dataset
- Includes model evaluation with MAE and MAPE metrics
- Demonstrates predictions through multiple test cases

## Overview

This project focuses on predicting the fuel efficiency of petrol vehicles using deep learning techniques. A neural network model is trained using vehicle specifications such as horsepower, weight, acceleration, cylinders, model year, and origin to estimate the expected **Miles Per Gallon (MPG)**.

The trained model is integrated into a Streamlit application where users can enter vehicle details and receive an instant fuel efficiency prediction.

## How It Works

The application follows this machine learning workflow:

1. **Data Collection**
   - Uses the Auto MPG dataset containing vehicle specifications.

2. **Data Preprocessing**
   - Handles missing values.
   - Converts categorical values into numerical form.
   - Applies feature scaling using StandardScaler.

3. **Model Training**
   - Trains a neural network using TensorFlow and Keras.
   - Uses vehicle features to learn patterns affecting fuel efficiency.

4. **Prediction**
   - Users enter vehicle details through the Streamlit interface.
   - The trained model predicts the estimated MPG value.

## Objectives

* Develop a deep learning model to predict vehicle fuel efficiency
* Perform data cleaning, preprocessing, and exploratory data analysis
* Train a neural network using TensorFlow and Keras
* Evaluate model performance using machine learning metrics
* Build an interactive web application for real-time MPG prediction

## Dataset

This project uses the **Auto MPG dataset**, which contains vehicle specifications and fuel efficiency information. The dataset is stored in the `data/` directory and is used for data preprocessing, model training, and evaluation.

### Input Features

The model uses the following features:

* Cylinders
* Horsepower
* Weight
* Acceleration
* Model Year
* Origin

### Target Variable

* **MPG (Miles Per Gallon)**

## Technologies Used

* **Python** - Programming language
* **TensorFlow & Keras** - Deep learning framework
* **Streamlit** - Web application development
* **Pandas** - Data manipulation
* **NumPy** - Numerical operations
* **Matplotlib & Seaborn** - Data visualization
* **Scikit-learn** - Data preprocessing and evaluation
* **Pickle** - Model and scaler serialization

## Project Structure

```text
fuel-efficiency-prediction/
│
├── app.py                         # Streamlit application
├── fuel_efficiency.ipynb          # Data preprocessing, model training, and evaluation
├── requirements.txt               # Project dependencies
├── README.md                      # Project documentation
│
├── model/
│   ├── model.keras                # Trained TensorFlow model
│   └── scaler.pkl                 # Feature scaler
│
├── data/
│   └── auto-mpg.csv               # Dataset
│
├── demo/
│   └── homepage.png               # Application homepage screenshot
│
└── test_cases/
    ├── test_case_1.png             # Test case output
    ├── test_case_2.png
    ├── test_case_3.png
    ├── test_case_4.png
    └── test_case_5.png
```

## Model Architecture

The fuel efficiency prediction model is built using a neural network with the following components:

* **Input Layer** – Receives vehicle feature values.
* **Dense Layers** – Fully connected layers with ReLU activation.
* **Batch Normalization Layers** – Improve training stability.
* **Dropout Layer** – Helps reduce overfitting.
* **Output Layer** – Predicts the MPG value.

### Training Configuration

* Optimizer: Adam
* Loss Function: Mean Absolute Error (MAE)
* Evaluation Metric: Mean Absolute Percentage Error (MAPE)

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/ayaronrios/fuel-efficiency-prediction.git

cd fuel-efficiency-prediction
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Application

Start the Streamlit application:

```bash
streamlit run app.py
```

The application will open in your browser. Enter vehicle details using the sidebar and click **Predict MPG** to get the estimated fuel efficiency.

## Model Development

The complete machine learning workflow is available in:

```text
fuel_efficiency.ipynb
```

The notebook includes:

* Data loading and exploration
* Data preprocessing
* Feature analysis
* Neural network model creation
* Model training
* Performance evaluation
* Saving the trained model and scaler

The trained model (`model.keras`) and preprocessing scaler (`scaler.pkl`) are saved in the `model/` directory and loaded by the Streamlit application to generate real-time fuel efficiency predictions.

## Application Demo

### Homepage

The Streamlit application provides a user-friendly interface for entering vehicle specifications and predicting fuel efficiency.

![Fuel Efficiency Prediction App Homepage](demo/homepage.png)

The application provides an intuitive interface where users can enter vehicle specifications and instantly receive the predicted fuel efficiency (MPG).

## Test Cases

The following screenshots demonstrate the application's predictions for different vehicle configurations. Each test case validates the model using a unique set of input features.

### Test Case 1

![Test Case 1](test_cases/test_case_1.png)

### Test Case 2

![Test Case 2](test_cases/test_case_2.png)

### Test Case 3

![Test Case 3](test_cases/test_case_3.png)

### Test Case 4

![Test Case 4](test_cases/test_case_4.png)

### Test Case 5

![Test Case 5](test_cases/test_case_5.png)

## Results

The trained neural network model predicts vehicle fuel efficiency using six vehicle features:

- Cylinders
- Horsepower
- Weight
- Acceleration
- Model Year
- Origin

### Model Performance

- **Mean Absolute Error (MAE):** **3.44 MPG**
- **Validation Mean Absolute Percentage Error (MAPE):** **15.93%**

The model achieved a **Mean Absolute Error (MAE) of 3.44 MPG**, indicating that the predicted fuel efficiency values differ from the actual values by approximately **3.44 MPG on average**. The **validation MAPE of 15.93%** provides an additional measure of prediction accuracy on unseen validation data. Training and validation loss curves were also analyzed to monitor learning progress throughout the training process.

## Future Improvements

Possible improvements include:

* Adding more recent and diverse vehicle datasets
* Improving model accuracy through hyperparameter tuning and advanced neural network architectures
* Deploying the application online for wider accessibility
* Adding interactive visualizations to better understand fuel efficiency factors
* Implementing vehicle comparison features based on predicted MPG values

## License

This project is open source and available under the MIT License.

## Author

**Akshaya Karanam**

GitHub: [@ayaronrios](https://github.com/ayaronrios)

## Acknowledgments

- TensorFlow and Keras communities for providing deep learning frameworks
- UCI Machine Learning Repository for the Auto MPG dataset
- The open-source Python community for libraries including Pandas, NumPy, Matplotlib, Scikit-learn, and Streamlit
