# 🌤️ Multi-Horizon Solar Forecasting: Window Size vs Learning Strategy

## Overview
This repository accompanies the paper:

**Are Larger Windows and Horizon-Specific Models Necessary in Multi-Horizon Solar Forecasting**

Solar irradiance forecasting is essential for reliable smart grid operation under high photovoltaic penetration. This work investigates how **historical input window size** and **learning strategy (single-task vs multi-task)** influence forecasting performance using lightweight recurrent models.

---

## Key Questions
- Do larger input windows improve forecasting performance?
- Are separate models per horizon (single-task) necessary?
- Can a single multi-task model achieve comparable accuracy with lower redundancy?

---

## Methodology
- **Models:** RNN, LSTM, GRU  
- **Learning Strategies:**
  - **Single-task:** One model per forecasting horizon  
  - **Multi-task:** One model predicts multiple horizons jointly  
- **Window Sizes:** 10, 30, 60 minutes  
- **Forecast Horizons:** 10, 30, 60 minutes  
- **Evaluation Metric:** RMSE  

---

## Repository Structure
```
├── Single_Task.ipynb        # Single-task models (per horizon)
├── Multitask_RNN.ipynb     # Multi-task RNN
├── Multitask_LSTM.ipynb    # Multi-task LSTM
├── Multitask_GRU.ipynb     # Multi-task GRU
├── Multi_Task_ALL.ipynb    # Combined multi-task experiments
```

---

## Key Findings
- GRU performs best in single-task settings across window sizes and horizons  
- Increasing window size provides limited and inconsistent gains  
- A simple multi-task RNN achieves comparable RMSE while reducing model redundancy  

---

## Why This Matters
A single lightweight multi-task model can:
- Reduce the need for multiple horizon-specific models  
- Lower memory and deployment complexity  
- Maintain competitive forecasting performance  

---

## How to Use
1. Run `Single_Task.ipynb` for horizon-specific models  
2. Run multitask notebooks for joint prediction  
3. Compare RMSE across:
   - Window sizes  
   - Model types  
   - Learning strategies  

---

## Future Work
- Extend experiments to multiple datasets  
- Explore CNN and Transformer-based models  
- Incorporate multimodal data (e.g., images, weather variables)  
- Evaluate additional performance and deployment metrics  

---

## Authors
- Ifran Rahman Nijhum – University College Dublin, ADAPT  
- Soumyabrata Dev – UCD, ADAPT, Trinity College Dublin  

---
