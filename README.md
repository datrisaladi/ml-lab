<div align="center">

# ML Lab

**Machine learning lab notebooks, starting with feature correlations and regression plots on the Iris dataset.**

[![Follow @datrisaladi](https://img.shields.io/badge/Follow-@datrisaladi-181717?style=for-the-badge&logo=github)](https://github.com/datrisaladi)
[![Star this repo](https://img.shields.io/badge/Star-this%20repo-e3b341?style=for-the-badge&logo=github)](https://github.com/datrisaladi/ml-lab)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/datrisaladi/ml-lab/blob/main/lab1_using_kagglehub.ipynb)
[![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![seaborn](https://img.shields.io/badge/seaborn-4C72B0)](https://seaborn.pydata.org/)

[Results](#results) •
[How it works](#how-it-works) •
[Quick start](#quick-start) •
[Limitations](#limitations)

</div>

## Overview

These are notebooks from my machine learning lab course. Lab 1 asks which Iris flower measurements move together, as a first step towards linear regression. It comes in two versions that differ mainly in how they load the data.

> **Bottom line:** petal length and petal width have the strongest correlation, about 0.96. The lab draws regression lines but does not fit or score a separate regression model.

## Results

Pearson correlations from the saved output of `lab1.ipynb`, rounded to three decimals:

| | Sepal length | Sepal width | Petal length | Petal width |
|---|---:|---:|---:|---:|
| Sepal length | 1.000 | -0.109 | 0.872 | 0.818 |
| Sepal width | -0.109 | 1.000 | -0.421 | -0.357 |
| Petal length | 0.872 | -0.421 | 1.000 | **0.963** |
| Petal width | 0.818 | -0.357 | 0.963 | 1.000 |

They use all 150 rows of `Iris.csv` (50 flowers from each of 3 species), with the species mixed together. The KaggleHub notebook gives the same values for these four columns.

## How it works

```mermaid
flowchart LR
    A["Iris.csv or<br/>KaggleHub download"] --> B["Load with pandas"]
    B --> C["Drop the Id column"]
    C --> D["Correlation matrix"]
    C --> E["Regression plots<br/>with seaborn"]
```

1. **Load:** read the CSV into a pandas table.
2. **Clean:** drop `Id`, which is only a row number.
3. **Correlate:** compute the correlation between the four measurements.
4. **Plot:** draw sepal length against sepal width, petal width and petal length with `seaborn.lmplot`, which adds a fitted straight line.

| Notebook | Where the data comes from |
|---|---|
| `lab1.ipynb` | `Iris.csv`, uploaded to Colab as `/content/Iris.csv` |
| `lab1_using_kagglehub.ipynb` | `kagglehub.dataset_download("uciml/iris")` |

## Quick start

**You need:** a Google account for Colab, or Python 3 with Jupyter on your computer.

### In Google Colab

Open [`lab1_using_kagglehub.ipynb`](https://colab.research.google.com/github/datrisaladi/ml-lab/blob/main/lab1_using_kagglehub.ipynb) and choose Run all. It downloads the data itself.

For [`lab1.ipynb`](https://colab.research.google.com/github/datrisaladi/ml-lab/blob/main/lab1.ipynb), first upload `Iris.csv` from this repository in the Files panel so that it is at `/content/Iris.csv`.

### On your computer

The commands are the same on Windows, macOS and Linux:

```bash
git clone https://github.com/datrisaladi/ml-lab.git
cd ml-lab
pip install numpy pandas seaborn matplotlib kagglehub jupyter
jupyter notebook lab1.ipynb
```

The notebooks use Colab paths, so change the `read_csv` line before you run them:

| Notebook | Replace with |
|---|---|
| `lab1.ipynb` | `iris = pd.read_csv('Iris.csv')` |
| `lab1_using_kagglehub.ipynb` | `iris = pd.read_csv(path + '/Iris.csv')` |

You should see the first five rows, the correlation table and three scatter plots with fitted lines.

## Project structure

```text
ml-lab/
├── Iris.csv                      Iris dataset, 150 rows
├── lab1.ipynb                    Lab 1 with the CSV file
└── lab1_using_kagglehub.ipynb    Lab 1 with the KaggleHub download
```

The notebooks save no files. Their tables and plots are stored inside them.

## Limitations

- The stated aim of Lab 1 is linear regression, but no slope, R² or prediction error is reported, and there is no train and test split.
- Correlations over all three species together can differ from those within one species.
- The saved correlation table in `lab1_using_kagglehub.ipynb` still includes `Id`, because that cell was run before `Id` was dropped. Running the notebook from top to bottom removes it.
- Package versions are not pinned.

## Troubleshooting

| Problem | Fix |
|---|---|
| `FileNotFoundError` for `/content/Iris.csv` or `/kaggle/input/iris/Iris.csv` | Upload the file in Colab, or change the path as shown in [Quick start](#quick-start). |
| `KeyError` for `Id` in the KaggleHub notebook | The drop cell was run twice. Run the notebook again from the top. |

## Next steps

- [ ] Fit and evaluate a linear regression model with scikit-learn
- [ ] Add more lab experiments as the course continues

## Author

**Datri Saranya Saladi** ([@datrisaladi](https://github.com/datrisaladi)), [datri.dev](https://datri.dev)

## Acknowledgements

- [Iris dataset](https://www.kaggle.com/datasets/uciml/iris) by UCI Machine Learning on Kaggle
- pandas, seaborn, Matplotlib and [KaggleHub](https://github.com/Kaggle/kagglehub)

## License

No license chosen yet. Please ask before reusing it.
