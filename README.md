📡 Network-Aware Telco Churn Prediction

🔍 Background
Telecom operators lose 15–30% of their customer base annually, and acquiring a new subscriber costs 5–25x more than retaining an existing one. 
Most churn prediction systems rely only on account-level data — contract type, tenure, charges — treating every customer as an isolated unit. 
This ignores a well-documented behavioural reality: churn spreads socially. When a customer's closest contacts leave a provider, that decision measurably 
increases the customer's own likelihood of leaving too.

❗ Problem Statement
Standard churn models are blind to the relational structure of a telecom customer base. Two customers with identical account profiles can carry very different 
risk if one is surrounded by churned contacts and the other isn't — but account-only models cannot tell them apart. This creates a predictive gap
(missed risk signal) and an actionability gap (retention teams can only act customer-by-customer, with no way to identify at-risk clusters).

🎯 Objective
To build a churn prediction model that incorporates social network signals alongside standard account data, and to measure
— with evidence, not assumption — whether doing so improves predictive performance over an account-only baseline.

Current status: Phase 1 complete — baseline XGBoost model trained on standard account features (contract, tenure, charges, services) with class imbalance handling. 
Baseline AUC recorded as the benchmark to beat.

Next phase (in progress): Constructing a synthetic call graph to model customer-to-customer calling relationships, engineering network-derived features
(neighbour churn rate, centrality, clustering coefficient), and retraining the model to measure the uplift network signals provide over the baseline. 
Results and conclusions will follow once this phase is complete.
