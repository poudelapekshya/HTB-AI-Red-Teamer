\# Network Anomaly Detection



Every network connection leaves a trail: how long it lasted, which service it hit, how many bytes moved, how many errors popped up. This project teaches a model to read that trail and decide whether a connection looks normal or like part of an attack.



\## How it works



1\. Load the KDD+ intrusion detection data, where each row describes one network connection

2\. Clean it up and turn the text columns into numbers a model can use

3\. Train a classifier to separate normal traffic from attacks

4\. Test it on connections it hasn't seen and see how often it gets them right

5\. Save the trained model so it can be reused without retraining



All of it is in `Network Anomaly Detection.ipynb`.



\## Getting the data



The dataset is around 20 MB, so it isn't stored in the repo. To run the notebook:



\- Download the \*\*KDD+ (NSL-KDD)\*\* dataset

\- Save the file as `KDD+.txt` in this folder



The trained model (`network\_anomaly\_detection\_model.joblib`) is also left out. Running the notebook creates it again.



```

Network Anomaly Detection/

├── Network Anomaly Detection.ipynb

├── KDD+.txt

└── README.md

```



\## What you'll need



Python 3, Jupyter, pandas, numpy, scikit-learn, matplotlib and joblib.



\## Running it



```bash

jupyter notebook

```



Open the notebook, check that `KDD+.txt` is next to it, and run all the cells. At the end it saves the model as `network\_anomaly\_detection\_model.joblib`.



\## How it did



Classification Report for Test Set:

&#x20;             precision    recall  f1-score   support



&#x20;     Normal       0.99      1.00      1.00     15402

&#x20;        DOS       1.00      1.00      1.00     10721

&#x20;      Probe       0.99      1.00      1.00      2796

&#x20;   Prvilege       0.62      0.24      0.34        21

&#x20;     Access       0.96      0.92      0.94       764



&#x20;   accuracy                           0.99     29704

&#x20;  macro avg       0.91      0.83      0.85     29704

weighted avg       0.99      0.99      0.99     29704





\## What I learned



\*(Anything that surprised you, like which features mattered most or where the model got confused.)\*

