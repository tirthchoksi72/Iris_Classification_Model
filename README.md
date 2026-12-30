# Iris Flower Classification

> 📦 **Migrated from [@Tirthchoksi22](https://github.com/Tirthchoksi22/Iris_Classification_Model)**: this is my own project, moved here from my original GitHub account. I lost access to that account after losing its security credentials (2FA/recovery), so I've moved all my repositories to this new account, [@tirthchoksi72](https://github.com/tirthchoksi72). The full commit history is preserved, and you can compare it with the original repo.


A machine learning project that classifies iris flowers as **Setosa**, **Versicolor** or **Virginica** from four measurements: sepal length, sepal width, petal length and petal width. The trained model is served through a small Flask web app.

## What's inside

| File | Description |
|---|---|
| `Iris Classification.ipynb` | Exploration, visualisation and model training |
| `Iris.csv` / `database.sqlite` | The Iris dataset |
| `saved_model.sav` | The trained model, pickled |
| `deploy.py` | The Flask app that serves predictions |
| `templates/index.html` | The web form |

## The notebook

1. Loads `Iris.csv` and drops the `Id` column.
2. Explores the data: summary statistics, class counts and null checks.
3. Visualises it with feature histograms, scatter plots coloured by species, and a correlation heatmap.
4. Trains and compares three scikit-learn models:
   - Logistic Regression
   - K-Nearest Neighbours
   - Decision Tree
5. Saves the final model, the decision tree, to `saved_model.sav` with `pickle`.

## Run the web app

```bash
git clone https://github.com/tirthchoksi72/Iris_Classification_Model.git
cd Iris_Classification_Model
pip install flask scikit-learn numpy
python deploy.py
```

Open http://localhost:5000, enter the four measurements in cm, and click **Predict**.

> `requirements.txt` also pins `pywin32`, which only installs on Windows. On macOS or Linux, install the packages listed above instead.

## Tech stack

- Python, pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn
- Flask

## License

See [LICENSE](LICENSE).
