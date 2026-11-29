\# Spam Classification



We all get those texts: "You've won a free prize, click here!" This project is my attempt at teaching a model to spot them. It reads an SMS message and decides whether it's spam or a normal message (what people call "ham").



\## How it works



1\. Load a collection of SMS messages that are already labelled as spam or ham

2\. Clean up the text and convert the words into numbers a model can work with

3\. Train a classifier on part of the messages

4\. Test it on the rest and see how many it labels correctly

5\. Save the trained model so I can use it again without retraining



The whole thing is in `Spam Mail Detection.ipynb`.



\## Getting the data



The messages come from the \*\*SMS Spam Collection\*\* dataset, which you can download from the UCI Machine Learning Repository. It isn't included in this repo, so:



\- Download it and extract it into this folder

\- Make sure the folder is called `sms\_spam\_collection`



The saved model (`spam\_detection\_model.joblib`) isn't in the repo either. You'll get it back by running the notebook.



```

Spam Classification/

├── Spam Mail Detection.ipynb

├── sms\_spam\_collection/

└── README.md

```



\## What you'll need



Python 3, Jupyter, pandas, numpy, scikit-learn and joblib.



\## Running it



```bash

jupyter notebook

```



Open `Spam Mail Detection.ipynb`, check the dataset folder is in place, and run the cells in order.



