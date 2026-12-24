# Star Predictor

This is a machine learning project I built to classify stars into their 6 types.

I used a dataset of 240 stars and trained a Random Forest to predict a star's type from its temperature, luminosity, radius, absolute magnitude, colour and spectral class.

## The data
Each row is one star:
- Temperature (K)
- Luminosity (L/Lo)
- Radius (R/Ro)
- Absolute magnitude (Mv)
- Star colour and spectral class (label encoded)

## What I did
1. Cleaned the data (made the numbers actual numbers, dropped missing rows, encoded the categories)
2. 70/30 train test split
3. Random forest with 100 trees
4. Checked it with a confusion matrix and classification report

## Results
It got 100% on the 66 star test set. Small clean dataset so take that with a pinch of salt, but the model works.

## Running it
Open `Stars Predictor.ipynb` in Jupyter. `Stars.csv` isn't in this repo so put it in the same folder first.

## Built with
Python, pandas, numpy, scikit-learn, matplotlib, seaborn
