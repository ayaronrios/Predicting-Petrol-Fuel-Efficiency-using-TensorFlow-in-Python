# Predicting Petrol Fuel Efficiency using TensorFlow in Python

A machine learning project that predicts fuel efficiency for petrol vehicles using TensorFlow and neural networks.

## Overview

This project leverages deep learning techniques to build a predictive model for vehicle fuel efficiency (MPG). By analyzing various vehicle features, the model can accurately estimate how many miles per gallon a petrol-powered vehicle will achieve.

## Objectives

- Build a neural network model to predict vehicle fuel efficiency
- Explore and preprocess vehicle performance data
- Evaluate model performance using various metrics
- Provide insights into factors affecting fuel consumption

## Dataset

The project uses a comprehensive dataset containing vehicle specifications such as:
- Engine displacement
- Horsepower
- Weight
- Acceleration
- Model year
- Number of cylinders
- And more...

## Technologies and Libraries

- TensorFlow - Deep learning framework
- Keras - Neural network API
- Pandas - Data manipulation and analysis
- NumPy - Numerical computing
- Matplotlib & Seaborn - Data visualization
- Scikit-learn - Machine learning utilities and preprocessing

## Getting Started

### Prerequisites

```bash
pip install tensorflow pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Installation

1. Clone the repository
```bash
git clone https://github.com/ayaronrios/Predicting-Petrol-Fuel-Efficiency-using-TensorFlow-in-Python.git
cd Predicting-Petrol-Fuel-Efficiency-using-TensorFlow-in-Python
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Open the Jupyter notebook
```bash
jupyter notebook
```

## Project Structure

```
├── notebooks/
│   └── Petrol_Efficiency_Prediction.ipynb
├── data/
│   └── [dataset files]
├── README.md
└── requirements.txt
```

## Model Architecture

The neural network consists of:
- Input Layer - Features from vehicle specifications
- Hidden Layers - Dense layers with ReLU activation for feature learning
- Output Layer - Single neuron for MPG prediction
- Optimization - Adam optimizer with MSE loss function

## Key Results

- Model evaluation metrics (MAE, MSE, R² score)
- Performance visualizations
- Prediction vs. actual fuel efficiency plots

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Author

Akshaya Karanam

- GitHub: [@ayaronrios](https://github.com/ayaronrios)

## Acknowledgments

- TensorFlow and Keras communities
- Open source data science community
- Vehicle dataset providers

---

Note: This project is for educational purposes and demonstrates the application of neural networks to regression problems in the automotive industry.
