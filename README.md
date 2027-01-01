# fedex-supply-chain-eda
# FedEx Logistics: Supply Chain Delivery Analysis (EDA)

Exploratory data analysis of 10,324 shipment records (SCMS Delivery History) to find
what drives late deliveries and high freight costs.

## Key findings
- 88.5% of shipments were on time or early; 11.5% were delayed.
- Shipments sent through the regional distribution centre were delayed 17.2% of the time vs 5.3% for direct drop.
- Ocean (17.5%) and Truck (16.1%) are delayed more often than Air (9.6%).
- Delays vary by country (Congo DRC 24.9% vs Vietnam 0.9%) and by vendor.
- Weight, value and cost do not predict delay; process factors do.

## Files
- FedEx_EDA_Project_with_outputs.ipynb: full analysis (23 charts)
- SCMS_Delivery_History_Dataset.csv: dataset

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly
