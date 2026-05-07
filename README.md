# Stock Price Prediction using Deep Learning (GRU)

This repository contains a professional-grade machine learning project focused on predicting stock price movements using historical data from the New York Stock Exchange (NYSE). The model leverages **Gated Recurrent Units (GRU)**, a powerful type of Recurrent Neural Network (RNN), to capture complex temporal dependencies in financial time-series data.

## 📌 Project Overview
Stock price prediction is a high-stakes time-series forecasting problem. This project provides a comprehensive pipeline that covers:
- **Exploratory Data Analysis (EDA):** Deep dive into the NYSE dataset to understand stock trends and company distributions.
- **Data Preprocessing:** Implementation of `MinMaxScaler` for normalization and a sliding window approach to create supervised learning features.
- **Deep Learning Architecture:** A robust model built with Keras and TensorFlow.
- **Evaluation:** Quantitative assessment using $R^2$ scores and qualitative assessment through visual trend analysis.

## 📊 Dataset
The analysis is performed using two primary datasets from the NYSE:
1. `prices.csv`: Contains daily stock metrics including Open, Close, Low, High, and Volume for hundreds of symbols.
2. `securities.csv`: Mapping file for ticker symbols and company sector information.

## 🛠️ Tech Stack
- **Language:** Python 3.x
- **Libraries:**
  - `Pandas` & `NumPy`: For data manipulation and cleanup.
  - `Matplotlib`: For generating high-quality visualizations.
  - `Scikit-Learn`: For data scaling and regression metrics.
  - `Keras` / `TensorFlow`: For building and training the GRU network.

## 🏗️ Model Architecture
The neural network is designed with the following layers:
- **Input Layer:** Accepts 3D input (Samples, Time Steps, Features).
- **GRU Layer:** 256 units configured to learn long-term dependencies without the vanishing gradient issues common in standard RNNs.
- **Dense Layer:** A fully connected output layer to predict the continuous price value.
- **Optimization:** Compiled using the **Adam** optimizer with a specific learning rate and **Mean Squared Error (MSE)** as the loss function.

## 🚀 How to Run
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/stock-price-prediction.git](https://github.com/your-username/stock-price-prediction.git)
