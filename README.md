
Transaction Fraud Analysis - 
This project analyzes simulated mobile-money transactions to answer a practical question: How much fraud can a model catch before approval, and how many legitimate transactions would it flag for review?
Dataset - 
The project uses the PaySim synthetic financial dataset. The notebook profiles all transaction types and models approximately 2.77 million transfers and cash-outs, of which about 0.30% are labeled as fraud. The target is isFraud, where 1 indicates fraud and 0 indicates a legitimate transaction.
Analysis and modeling -
1. Audit the data. Check missing values and remove exact duplicates using pandas.
2. Explore transaction patterns. Visualize fraud rates by transaction type and compare the transaction amount distributions for fraud and legitimate activity using Seaborn and Matplotlib.
3. Build pre-approval features. Use transaction amount, type, simulation hour, and pre-transaction balances. Exclude post-transaction balances, features derived from them, and the existing fraud-rule flag.
4. Hold out later activity. Train on earlier time steps and test on the latest 20% of distinct time steps. All transactions from a given step stay in the same split.
5. Compare four classifiers. Train logistic regression, a decision tree, random forest, and XGBoost. Use class weighting to account for rare fraud cases.
Evaluation -
- Average precision measures how well fraud cases rank above legitimate transactions across score thresholds. The test-set fraud rate is the random-ranking baseline.
- Fraud precision, recall, and false alerts show how the classifiers perform at the same 0.50 score threshold. Confusion matrices report the exact counts of fraud caught, fraud missed, and legitimate transactions flagged.
- Accuracy is reported alongside an always-legitimate baseline. On this imbalanced dataset, that baseline can look strong while missing every fraud case.
The notebook generates an evaluation table, precision–recall curves, and confusion-matrix heatmaps when it runs. The analysis assumes both pre-transaction account balances are available at scoring time. Results reflect simulated activity, and the 0.50 threshold is used for comparison.
Run locally - 
1. Download and extract PS_20174392719_1491204439457_log.csv from the dataset page. Put it alongside the notebook, or point DATA_PATH to its location.
2. Install the dependencies and open the notebook.
   python -m pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn xgboost jinja2
   jupyter lab Transaction_Fraud_Analysis.ipynb
3. Run all cells in [Transaction_Fraud_Analysis.ipynb](Transaction_Fraud_Analysis.ipynb) to reproduce the charts and evaluation. Keep the raw CSV local.
