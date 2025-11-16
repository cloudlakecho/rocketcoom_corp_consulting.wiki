From Diabetes

-----

# 1. AI Usage of Diagnostic History

1970s  

  <ul> 

CASNET (Causal-Associational Network) model developed at Rutgers University in 1976  
glaucoma diagnosis and treatment  
(Categorical and Probabilistic Reasoning in Medical Diagnosis Peter Szolovits, Ph.D. and Stephen G. Pauker, M.D.)[https://groups.csail.mit.edu/medg/ftp/psz/Szolovits-Pauker78/Szolovits-Pauker78.html]   

  </ul>

# 2. Existing Algorithm  

1    OpenAPS (Open Artificial Pancreas System)  
    ◦    GitHub Link: https://github.com/openaps  
    ◦    Details: multiple repositories, including core utilities and documentation for building DIY artificial pancreas systems. Note that the primary repository (https://github.com/openaps/openaps) is deprecated for modern builds, and current instructions are at https://openaps.readthedocs.io/en/latest/. Additional relevant repositories include:  
    ▪    https://github.com/openaps/openaps-predict (Tools for predicting glucose trends)  
    ▪    https://github.com/Artificial-Pancreas/iAPS (iOS-based implementation using OpenAPS algorithms)  
    ◦    Note: Check the OpenAPS documentation for the latest active repositories, as some older ones are no longer maintained.  

2 Tidepool    
    ◦    GitHub Link: https://github.com/tidepool-org  
    ◦    Details: Tidepool Loop (e.g., https://github.com/tidepool-org/Loop) and data management tools like Tidepool Uploader. The Loop repository contains code for the FDA-reviewed hybrid closed-loop system.  
    ◦    Note: Not all components are fully open-source, as some integrations rely on proprietary device SDKs.  

3    iGM (IoT-enabled Glucose Monitoring Framework)  
    ◦    GitHub Link: not exist  
    ◦    similar code base: https://github.com/Phirat-Passi/Synapse-AI-IoT-CGM-Continuous-Glucose-Monitory-System   
    ◦    desktop version: https://github.com/nightscout/cgm-remote-monitor  
    ◦    TTGOT-ESP32   

4    ML/DL Glucose Forecasting Models  
    ◦    GitHub Link: https://github.com/ahtshamzafar1/ML-and-DL-for-Diabetes-Datasets  
    ◦    Details: LSTM, ARIMA for glucose forecasting, trained on datasets like the OpenAPS Data Commons. It includes scripts for data preparation, model training, and evaluation, designed for reproducibility.   
    ◦    Note: OpenAPS Data Commons dataset for training, available via the Open Humans platform (https://openhumans.org/).  

5    General AI/ML Diabetes Prediction Tools  
    ◦    GitHub Link: No   
    ◦    Examples:  
    ▪    https://github.com/topics/diabetes-prediction (Explore repositories tagged with “diabetes-prediction” for models using datasets like Pima Indian Diabetes Dataset).  
    ▪    Example project: https://github.com/HealthCheckML/HealthCheck (A Flask-based ML web app for predicting diabetes, heart disease, and cancer).   
    ◦    Details: Random Forest, SVM, or CNN-LSTM for diabetes risk prediction
    ◦    dataset, model suitability, clinical validation  

Additional Notes  
    •    Regulatory Caution: OpenAPS and iGM are unregulated