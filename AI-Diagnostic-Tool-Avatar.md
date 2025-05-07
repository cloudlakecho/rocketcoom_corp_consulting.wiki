From Diabetes

-----

# 1. AI Usage of Diagnostic History

1970s  
CASNET (Causal-Associational Network) model developed at Rutgers University in 1976  
glaucoma diagnosis and treatment  
[Categorical and Probabilistic Reasoning in Medical Diagnosis Peter Szolovits, Ph.D. and Stephen G. Pauker, M.D.](https://groups.csail.mit.edu/medg/ftp/psz/Szolovits-Pauker78/Szolovits-Pauker78.html)


# 2. Existing Algorithm  

1    OpenAPS (Open Artificial Pancreas System)  
    ◦    GitHub Link: https://github.com/openaps  
    ◦    Details: The main OpenAPS organization on GitHub hosts multiple repositories, including core utilities and documentation for building DIY artificial pancreas systems. Note that the primary repository (https://github.com/openaps/openaps) is deprecated for modern builds, and current instructions are at https://openaps.readthedocs.io/en/latest/. Additional relevant repositories include:  
    ▪    https://github.com/openaps/openaps-predict (Tools for predicting glucose trends)  
    ▪    https://github.com/Artificial-Pancreas/iAPS (iOS-based implementation using OpenAPS algorithms)  
    ◦    Note: Check the OpenAPS documentation for the latest active repositories, as some older ones are no longer maintained.  

2 Tidepool    
    ◦    GitHub Link: https://github.com/tidepool-org  
    ◦    Details: Tidepool’s organization on GitHub includes repositories for Tidepool Loop (e.g., https://github.com/tidepool-org/Loop) and data management tools like Tidepool Uploader. The Loop repository contains code for the FDA-reviewed hybrid closed-loop system.  
    ◦    Note: Not all components are fully open-source, as some integrations rely on proprietary device SDKs.  

3    iGM (IoT-enabled Glucose Monitoring Framework)  
    ◦    GitHub Link: Not explicitly provided in sources.  
    ◦    Details: The iGM framework is described as open-source, but no specific GitHub repository is cited in the referenced materials. It’s likely hosted under a research or community-driven project, possibly not yet centralized.  
    ◦    Recommendation: Search GitHub for “iGM glucose monitoring” or check related IoT/healthcare repositories (e.g., under TTGOT-ESP32 projects). Alternatively, contact the authors of the study for the repository, or check platforms like IEEE or Springer for supplementary materials.  

4    ML/DL Glucose Forecasting Models  
    ◦    GitHub Link: https://github.com/ahtshamzafar1/ML-and-DL-for-Diabetes-Datasets  
    ◦    Details: This repository contains machine learning and deep learning models (e.g., LSTM, ARIMA) for glucose forecasting, trained on datasets like the OpenAPS Data Commons. It includes scripts for data preparation, model training, and evaluation, designed for reproducibility.   
    ◦    Note: Ensure you have access to the OpenAPS Data Commons dataset for training, available via the Open Humans platform (https://openhumans.org/).  

5    General AI/ML Diabetes Prediction Tools  
    ◦    GitHub Link: No single centralized repository; multiple projects exist.  
    ◦    Examples:  
    ▪    https://github.com/topics/diabetes-prediction (Explore repositories tagged with “diabetes-prediction” for models using datasets like Pima Indian Diabetes Dataset).  
    ▪    Example project: https://github.com/HealthCheckML/HealthCheck (A Flask-based ML web app for predicting diabetes, heart disease, and cancer).   
    ◦    Details: These tools often use algorithms like Random Forest, SVM, or CNN-LSTM for diabetes risk prediction. Search GitHub with keywords like “diabetes prediction” or “glucose forecasting” to find community-driven projects. Many are based on open-access datasets or papers with shared code.  
    ◦    Note: Verify the dataset and model suitability for your use case, as some repositories may lack clinical validation.  

Additional Notes  
    •    Missing Repositories: For iGM, the lack of a specific GitHub link may require further research. You can search GitHub for keywords like “IoT glucose monitoring” or “TTGOT-ESP32 glucose” or check academic platforms for code supplements.  
    •    Community Contributions: OpenAPS and Tidepool encourage community contributions. If you’re developing or extending these tools, consider forking the repositories and submitting pull requests.  
    •    Regulatory Caution: Tools like OpenAPS and iGM are unregulated and carry a “use at your own risk” disclaimer. Ensure compliance with lo  