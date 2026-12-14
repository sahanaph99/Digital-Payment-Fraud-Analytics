💳 Digital Payment Trends & Fraud Analytics

End-to-end financial analytics project analyzing 50,000 digital payment transactions ($63.51M TPV) to uncover payment adoption trends, behavioral fraud anomalies, and data-backed security policies.

📊 Interactive Power BI Dashboard

1️⃣ Payment Trends & Adoption Analytics

2️⃣ Fraud Patterns, User Behavior & Security Insights

🎯 Executive KPI Summary

Metric	Value	Key Takeaway
📦 Total Transactions
	50,000	Multi-channel digital payment dataset
💰 Total Payment Volume (TPV)
	$63.51M	Avg ticket size of $1,270.13
🚨 Fraudulent Transactions
	997 (1.99%)	Concentrated in high-risk behavioral segments
💸 Total Fraud Exposure
	$3.69M	Avg fraud ticket is $3,705.78 (~2.9x normal spend)

🔍 Key Analytical Insights

• 📱 Payment Mode Adoption vs. Risk: UPI leads volume with 22,219 transactions (44.4% share) and $27.52M TPV at the lowest fraud rate (1.23%), while Net Banking (3.51%) and Credit Cards (3.39%) show nearly 3x higher risk.
• 🛍️ High-Loss Merchant Categories: Electronics ($0.98M loss | 5.19% fraud rate) and Jewellery ($0.58M loss | 8.47% fraud rate) drive 42.3% of all financial fraud losses, whereas Groceries (0.96%) and Utilities (0.97%) remain low-risk.
• 📍 Geolocation Anomaly (>100 km): Fraud rates jump from 0.88% (<10 km) to 7.52% (10–100 km) and 98.62% (>100 km from home city, catching 285 frauds out of 289 transactions).
• 🆕 New Account & Device Vulnerability: Accounts under 30 days old suffer a 48.57% fraud rate (vs. 1.87% for established accounts), and new devices carry a 10.61% fraud rate (vs. 1.39% on known devices).
• 🌍 Cross-Border & Late-Night Spikes: International transactions carry a 15.00% fraud rate (vs. 1.84% domestic), with fraud peaking sharply between 12:00 AM and 5:00 AM.

🛡️ Actionable Security Recommendations

1. 📍 Geo-Velocity Step-Up Rule (>100 km): Trigger mandatory biometric/OTP verification when a transaction occurs >100 km from the customer's home city without travel pre-authorization—intercepting 28.6% of all fraud (285 cases) at 98.62% precision.
2. 🔒 New-Account & New-Device Cooling Controls: Enforce a 24-hour transaction cap and mandatory 2FA challenge on accounts <30 days old (48.57% fraud rate) and unrecognized devices (10.61% fraud rate).
3. 💳 High-Value Category & International Friction: Apply step-up 2FA on Jewellery and Electronics transactions and require explicit international opt-in for cross-border payments (15.00% fraud rate).

🛠️ Tech Stack & Workflow

• 🐍 Python (Google Colab — Pandas, NumPy, Matplotlib, Seaborn): Data cleaning, null handling, behavioral feature engineering (amount_spike_ratio, distance_bucket, account_age_bucket, composite risk_score), and policy simulation.
• 📈 Power BI Desktop: Star-ready modeling, 7 custom DAX measures, synced cross-page slicers (Payment Mode, City, Month), and one-click filter reset.

📂 Repository Structure

Digital-Payment-Fraud-Analytics/
├── Digital_Payment_Fraud_Analysis.ipynb   # Data cleaning, feature engineering & EDA
├── Digital_Payment_Fraud_Dashboard.pbix   # Interactive 2-page Power BI report
├── page1_payment_trends.png               # Page 1 dashboard screenshot
├── page2_fraud_behavior.png               # Page 2 dashboard screenshot
├── python_eda_charts.png                  # Python exploratory charts
└── README.md                              # Project documentation
