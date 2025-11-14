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

The objective of this platform is to provide a unified, extensible environment to:

• Visualize river forecasts from multiple modelling paradigms  
• Experiment with new ML-based forecasting approaches  
• Compare traditional conceptual models (e.g. FEWS) with data-driven methods  
• Provide actionable hydrological insights for flood and water resource management  
• Serve as a sandbox for prototyping AI-integrated hydrological tools

The platform is designed to grow:
today it displays data from Google Flood Hub and FEWS,
and in the future it will incorporate local neural models trained on national datasets.
