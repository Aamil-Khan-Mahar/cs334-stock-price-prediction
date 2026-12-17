# cs334-stock-price-prediction

CS 334 (Data Science) at LUMS, Group 07: stock price prediction on the NYSE dataset (prices, fundamentals, securities).

## Layout

- `data/`: the NYSE datasets, one copy shared by both notebooks.
- `checkpoint1/`: scope document and presentation.
- `checkpoint2/`: EDA notebook and research questions.
- `checkpoint3/`: final `PROJECT.ipynb` (EDA and models), slides, `predicted_prices.csv` and `loss.csv` (test loss and RMSE).

## Links

- EDA blog post: https://medium.com/@aamilkhaan7/optimizing-portfolios-a-sherlockian-twist-on-the-nyse-dataset-a3740e0c59b5
- Project blog post: https://medium.com/@hamzashak66/finance-meets-python-cracking-the-code-for-smart-investments-cb500e8f4938
- Saved models (Google Drive, `Models` folder): https://drive.google.com/drive/folders/1wyaEdTy3q0YAxslaitGCI6GmJM99O0wH?usp=drive_link

## Notes

- The notebooks read the datasets from `../data/`.
- Models were trained and run on Google Colab. Prediction is slow, so the notebook skips training and prediction by default; set the boolean at the top to `True` to rerun them.
- `checkpoint3/predicted_prices.csv` and `loss.csv` hold the saved predictions and the test loss and RMSEs.
