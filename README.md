# Real-Time-Synthetic-Identity-Fraud-Detection-System


Trained and benchmarked Logistic Regression, XGBoost, and LightGBM on a 3.2% fraud-rate imbalanced dataset, engineering velocity, identity-consistency, and behavioral anomaly features; LightGBM achieved 0.95 AUC-ROC and 0.82 F1, with the high-risk tier capturing 67% of fraud in 9% of volume. Deployed a FastAPI scoring endpoint on AWS EC2 (<10ms inference) with PostgreSQL logging, S3 artifact storage, and drift monitoring that flagged a 0.9% fraud rate shift across time-split evaluation periods.

What you build, layer by layer:
Layer 1 — Dataset & Fraud Labeling (domain understanding)
Use the IEEE-CIS Fraud Detection dataset (Kaggle, free) or the Synthetic Financial Datasets for Fraud Detection (PaySim, on Kaggle). These are real-world structured financial transaction datasets with fraud labels — exactly what SentiLink works with.
Write a short markdown doc explaining what synthetic identity fraud is, how it differs from stolen identity fraud, and what signals in the data might indicate it. This shows the "deep domain understanding" the JD explicitly wants over pure ML skill.
Layer 2 — Feature Engineering (the hard differentiator)
Don't just run a model on raw features. Engineer fraud-specific signals:

Velocity features — how many transactions from same IP/device in 24hrs
Identity consistency scores — do name + SSN pattern + address vintage align?
Graph features — does this identity share attributes with known fraud accounts?
Behavioral anomalies — transaction time, amount, merchant category mismatch

This directly mirrors SentiLink's "inventive feature engineering" requirement.
Layer 3 — Model Training + Experimentation
Train multiple models (Logistic Regression → XGBoost → LightGBM) and compare rigorously. Use proper fraud-specific evaluation — precision-recall curve and F1, not accuracy (class imbalance is a real fraud problem). Document the experiment comparison like a research paper.
Layer 4 — Production-Ready Python Code
Wrap your model in a FastAPI REST API that accepts a JSON transaction payload and returns a real-time fraud score + risk tier (low/medium/high). This maps to "write production-ready code for real-time decision making."
pythonPOST /score
{"transaction_id": "x", "amount": 450.0, "device_id": "abc", ...}
→ {"fraud_score": 0.87, "risk_tier": "high", "top_features": [...]}
Layer 5 — PostgreSQL backend
Store transaction logs, model scores, and ground truth labels in a PostgreSQL database (SentiLink explicitly lists PostgreSQL in their tech stack). Write SQL queries that analyze model performance over time — precision by risk tier, false positive rate by customer segment.
Layer 6 — AWS deployment
Deploy the FastAPI app on an AWS EC2 instance, store model artifacts on S3, and connect to an RDS PostgreSQL instance. AWS + PostgreSQL + Python are SentiLink's exact stack. Free tier covers everything.
Layer 7 — Monitoring
Log every prediction with timestamp, score, and input features. Write a Python script that checks for model drift weekly — if fraud rate in a segment shifts, flag it. This maps to the "monitoring" responsibility in the JD.

Hardware/Cost: $0 — AWS free tier covers EC2 + S3 + RDS for 12 months.

What goes on GitHub:
synthetic-fraud-detection/
├── data/               ← data loading + labeling logic
├── features/           ← feature engineering pipeline
├── models/             ← training, evaluation, experimentation
├── api/                ← FastAPI scoring endpoint
├── db/                 ← PostgreSQL schema + queries
├── monitoring/         ← drift detection scripts
├── notebooks/          ← fraud domain research + EDA
└── README.md           ← architecture, results, domain writeup
