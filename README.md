# Market Regime Classifier with Deep Learning

## Overview
This project is an advanced Streamlit application for classifying market regimes using deep learning. It analyzes multi-asset price data, computes financial features, and applies a deep sequence model (LSTM) to detect and visualize market regimes interactively.

### Features
- **Data Ingestion**: Upload CSV or fetch live data from Yahoo Finance (AAPL, MSFT, GOOG, etc.).
- **Feature Engineering**: Computes log returns, rolling volatility, and rolling correlation matrices.
- **Deep Learning Architecture**: Utilizes an LSTM (Long Short-Term Memory) network for regime classification.
- **Advanced Visualization**: Interactive, animated 3D regime surfaces, timeline analysis, correlation heatmaps, and price charts (Plotly, dark institutional theme).
- **Interactive Controls**: Sidebar for adjusting lookback windows, number of regimes, LSTM units, and learning rates.
- **Real-time Metrics**: Quant-style metric panels for average regime probabilities.

## How to Run
1. Clone the repository:
   ```sh
   git clone https://github.com/alwaysprince05/Market-Regime-Classifier-with-Deep-Learning.git
   ```
2. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```
3. Run the application:
   ```sh
   streamlit run market_regime_classifier_app.py
   ```

## Technology Stack
- **Backend**: Python, NumPy, Pandas, Scikit-Learn
- **Deep Learning**: TensorFlow / Keras
- **Frontend**: Streamlit
- **Visuals**: Plotly, Plotly Express
- **Data Source**: Yahoo Finance (yfinance)

## Developer
**alwaysprince05**

---
For questions or contributions, feel free to reach out.
