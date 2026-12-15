<div align="center">

# ML Lab

**Machine learning lab notebooks - starting with exploratory analysis and regression plots on the Iris dataset.**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![seaborn](https://img.shields.io/badge/seaborn-4C72B0)
![Kaggle](https://img.shields.io/badge/KaggleHub-20BEFF?logo=kaggle&logoColor=white)

</div>

---

## About

Notebooks from my Machine Learning lab sessions. Lab 1 works with the classic [Iris dataset](https://www.kaggle.com/datasets/uciml/iris) (150 samples, 4 numeric features, 3 species) and is provided in two versions that differ only in how the data is loaded:

| Notebook | Data source |
| --- | --- |
| `lab1.ipynb` | Local `Iris.csv` (uploaded to Colab at `/content/Iris.csv`) |
| `lab1_using_kagglehub.ipynb` | Downloaded with `kagglehub.dataset_download("uciml/iris")` |

**Lab 1 aim:** linear regression on the Iris dataset.

## What the notebooks cover

- Loading the dataset with pandas
- Dropping the unused `Id` column
- Feature correlation matrix (for example, petal length and petal width correlate at about 0.96)
- Regression plots with `seaborn.lmplot` of sepal length against sepal width, petal width and petal length

## Tech stack

- Python, Jupyter / Google Colab
- pandas, NumPy
- seaborn, Matplotlib
- kagglehub (second notebook only)

## Project structure

```
ml-lab/
├── Iris.csv                      # Iris dataset (150 rows)
├── lab1.ipynb                    # Lab 1 using the local CSV
├── lab1_using_kagglehub.ipynb    # Lab 1 downloading the dataset via KaggleHub
└── README.md
```

## Getting started

### Installation

```bash
git clone https://github.com/datrisaladi/ml-lab.git
cd ml-lab
pip install numpy pandas seaborn matplotlib kagglehub jupyter
```

### Usage

```bash
jupyter notebook lab1.ipynb
```

The notebooks were written for Google Colab, so the data paths are Colab paths:

- `lab1.ipynb` reads `/content/Iris.csv`. When running locally, change it to `Iris.csv`.
- `lab1_using_kagglehub.ipynb` reads `/kaggle/input/iris/Iris.csv`. Locally, use the path printed by `kagglehub.dataset_download(...)` instead.

## Roadmap

- Fit and evaluate a linear regression model with scikit-learn
- Add further lab experiments as the course progresses

## Contributing

Suggestions and fixes are welcome. Fork the repository, create a branch (`git checkout -b fix/your-fix`), commit your changes and open a pull request.

## License

No license has been chosen yet.

## Author

**Datri Saranya Saladi** - B.Tech CSE (AI/ML), VIT-AP

- GitHub: [@datrisaladi](https://github.com/datrisaladi)
- Portfolio: [datri.dev](https://datri.dev)
- LinkedIn: [datri-saranya-saladi](https://www.linkedin.com/in/datri-saranya-saladi/)
