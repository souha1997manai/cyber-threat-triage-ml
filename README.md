# cyber-threat-triage-ml
# Cybersecurity Threat & SOC Triage
 **Live Interactive App:** [Launch Dashboard on Streamlit](https://cyber-threat-triage-ml-9xvoyhaf64tczagakxhfnl.streamlit.app)
---

## Project Overview

Security Operations Centers face high alert volumes and must rapidly determine both **what type of attack** is occurring and **how urgently** it requires Tier-3 incident response. Using a dataset of 3,000 global cybersecurity incidents, this project implements a leakage-free preprocessing pipeline, domain-specific feature engineering, and a dual-model inference engine deployed as an interactive Streamlit dashboard.

---

## 📊 Dataset Summary

* **Source:** Global Cybersecurity Threats Dataset (2015–2024)
* **Volume:** 3,000 incident records across 10 core attributes (0 missing values, 0 duplicates)
* **Features:** `Country`, `Year`, `Attack Type`, `Target Industry`, `Financial Loss (in Million $)`, `Number of Affected Users`, `Attack Source`, `Security Vulnerability Type`, `Defense Mechanism Used`, and `Incident Resolution Time (Hours)`.
 ---
##  Dual-Model Architecture

The deployed artifact (`cyber_threat_classifier.joblib`) bundles two independent classification pipelines and their fitted `StandardScaler` and schema alignment encoders:
1. **Experiment 1 — Attack Vector Classification**
   * **Objective:** Predict the probable cyber attack category ( Ransomware, Phishing, DDoS, Malware, Man-in-the-Middle, SQL Injection) from incident metadata.
   * **Feature Engineering:** Incorporates financial impact velocity and per-capita severity ratios (`Loss_Per_User` and `Loss_Per_Hour`) alongside one-hot encoded categorical telemetry.
     → Random Forest (Why : It achieved the highest weighted F1-score (18.50%) and 18.67% accuracy across the 6 attack classes)
   * **Output:** Predicted attack class and full probability distribution across all threat vectors.
     
2. **Experiment 2 — Automated SOC Severity Triage**
   * **Objective:** Classify incoming incidents into **Standard (0)** routine handling vs. **Critical (1)** Tier-3 escalation.
   * **Leakage Prevention:** Excludes post-incident outcome metrics (financial loss and resolution time) during training so predictions reflect real-time triage conditions.
      → K-Nearest Neighbors (Why: Even though Logistic Regression had the highest accuracy (62.67%), it got 0.00% F1-score and 0.00% Recall on Critical incidents—meaning it predicted everything as Standard (0). KNN won because it actually caught some Critical incidents, getting the highest F1-score (22.42%) and 17.04% Recall (56.17% accuracy))

 ## Notes 
 In Experiment 1 (6 classes, random guessing = 16.7%): All 6 models scored between 15% and 19%. That means the dataset used is synthetic/near-uniformly      distributed, there is very little real mathematical correlation between Country/Industry/Financial Loss and Attack Type.

 In Experiment 2 (Binary, majority class = 62.8%): Because I properly dropped Financial Loss and Resolution Time to prevent data leakage, the remaining features (Country, Year, Attack Type, Affected Users..) carry very weak signal for predicting severity. That’s why Logistic Regression collapsed to predicting only class 0 (getting 62.67% accuracy simply by matching the 1,885/3,000 Standard class ratio). The metrics that define the model's credibility and precision are still low.

 As I searched, I found out that in order to improve Experiment 2's Recall/F1, it's needed to apply hyperparameter tuning, class balancing 
 ( add class_weight='balanced' to Random Forest / Logistic Regression) or running SMOTE on X_train_s_scaled is a good upgrade to do next to get better metrics and  prediction performance.
 
---
## 📂 Repository Structure
```text
cyber-threat-triage-ml/
├── app.py                                      # Streamlit web application & inference UI
├── cyber_threat_classifier.joblib              # Compressed dual-model artifact & scalers
├── Global_Cybersecurity_Threats_2015-2024.csv  # Raw incident dataset (3,000 records)
├── threat_triage_training.ipynb                # Full EDA, feature engineering & model training notebook
├── requirements.txt                            # Python dependencies for cloud deployment
└── README.md                                   # Project documentation

## 💻 Run locally/on the Cloud
1. **Clone the repository:**
   ```bash
   git clone https://github.com/souha1997manai/cyber-threat-triage-ml.git
   cd cyber-threat-triage-ml
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Launch the Streamlit app:**
   ```bash
   streamlit run app.py
   ```
   
## 🛠️ Tech Stack
* **Language:** Python
* **Machine Learning & Data:** Scikit-Learn, Pandas, NumPy, Joblib
* **Visualization & Deployment:** Matplotlib, Seaborn, Streamlit Community Cloud
---
## screenshots 
<img width="1357" height="496" alt="Capture d’écran 2026-12-23 003950" src="https://github.com/user-attachments/assets/f19807dd-2de7-44f6-ad59-03104b487582" />
<img width="1330" height="485" alt="Capture d’écran 2026-12-23 004042" src="https://github.com/user-attachments/assets/2d362591-fa12-42df-8d53-6cae83667159" />
<img width="1350" height="482" alt="Capture d’écran 2026-12-23 004106" src="https://github.com/user-attachments/assets/f294a27d-8243-45e3-ad08-ace4742411f4" />

difference between experiment 1 & experiment2
<img width="1342" height="742" alt="Capture d’écran 2026-12-23 004234" src="https://github.com/user-attachments/assets/6e7c5a8b-5645-416c-a5fc-d0f6000cd0d1" />
<img width="1335" height="766" alt="Capture d’écran 2026-12-23 004342" src="https://github.com/user-attachments/assets/f3aa6c0c-3d42-48a6-8281-b775d6cc6f9c" />

the Web app
<img width="1482" height="957" alt="image" src="https://github.com/user-attachments/assets/b018902c-ad0c-4680-b8d3-fff3cf57630f" />
with the information on the new attack input , the application ( thanks to the trained model) outputs the prediction classifying it and rating its priority level

<img width="1397" height="847" alt="image" src="https://github.com/user-attachments/assets/f3bcd846-89ab-48d4-b42e-1255b3ebf6d3" />


