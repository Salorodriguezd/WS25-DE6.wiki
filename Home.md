Welcome to the WS25-DE6 wiki!

Our Project is Supply Chain Delivery Delay Prediction from Multi-Source Data


Salome works on the `main` branch here directly.
Seoyeon works on this [page](https://github.com/Seoyeon2Kim/WS25-DE6) and pushes to the `main` branch.


***

Our Project Idea summary is :

## Supply Chain Delivery Delay Prediction from Multi-Source Data

### 🧠 Simple Explanation

Predict whether shipments will be delayed by integrating order, shipment, and route-level tabular data.

### 🔗 Datasets

• Supply Chain Shipment Pricing Data:

[https://www.kaggle.com/datasets/divyeshardeshana/supply-chain-shipment-pricingdata
Kaggle](https://www.kaggle.com/datasets/divyeshardeshana/supply-chain-shipment-pricing-data?utm_source=chatgpt.com)

• DataCo Supply Chain Dataset:

https://www.kaggle.com/datasets/evilspirit05/datasupplychain Kaggle

### ⚙ Methodology

• Integration: Join orders, shipments, carriers, and route info by shipment/order IDs.

• Labeling: Define delay as ActualDeliveryDate > PromisedDate.

• Feature Engineering: Lead time, distance proxy (origin/destination), carrier performance history.

• Modeling: Binary classification (on-time vs delayed) and/or regression (delay in days).

• Pipeline: Evaluate pipeline robustness when new data (new routes/carriers) arrives.

### 🧩 Example

Identify that shipments via a given carrier + certain region are often 3+ days late.

### 🎯 Focus

Multi-table joins, temporal feature engineering, operational ML.

### 📰 Journals

_• Computers & Industrial Engineering (Elsevier)_

_• Decision Support Systems (Elsevier)_

_• Engineering Applications of AI (Elsevier)_

