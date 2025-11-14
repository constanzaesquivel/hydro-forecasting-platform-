Hydro Forecasting Platform is a modular system designed to compare and visualize hydrological forecasts from different sources:

• Google’s Flood Forecasting API  
• Existing FEWS-based forecasts used operationally in Uruguay  
• Future AI/ML hydrological models (MLP-ANN, LSTM, NOWANN, hybrid models)

The project is structured as:
- A React frontend with multiple map views
- A FastAPI backend prepared to integrate machine learning models later  
- Clean separation between visualization, data access, and computation

This repository currently includes the full architecture skeleton (frontend + backend), 
with dummy endpoints so development can proceed even without Python/Anaconda installed.

The goal is to create a unified forecasting portal that allows comparison, experimentation, 
and operational visualization of multiple modelling approaches.
