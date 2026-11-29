# HackTheBoxAI

Hey, welcome! This repo is where I keep my machine learning projects on cybersecurity problems. I started it while working through the AI track on Hack The Box, and it's growing into a small collection of things I wanted to try for myself: catching suspicious network traffic, filtering spam.

Each project lives in its own folder with its own notebook and README, so you can jump straight to whichever one interests you.

## What's inside

| Project | What it does |
|---|---|
| [Network Anomaly Detection](./Network%20Anomaly%20Detection) | Flags network connections that look like attacks, using the KDD+ dataset |
| [Spam Classification](./Spam%20Classification) | Sorts SMS messages into spam and not-spam |


## A heads-up about the data

You won't find the datasets or trained models here. They're big, and they're not mine to redistribute, so I've left them out on purpose (the `.gitignore` takes care of that). Every project README tells you exactly where to get its data and where to put it.

## Running things yourself

```bash
git clone https://github.com/poudelapekshya/HackTheBoxAI.git
cd HackTheBoxAI
pip install jupyter pandas numpy scikit-learn matplotlib joblib
jupyter notebook
```

Then open the project you want, grab its dataset, and run the notebook from top to bottom.

## About me

I'm learning as I go, so if you spot something that could be done better, feel free to open an issue. I'd genuinely like to hear it.