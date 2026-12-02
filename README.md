# Iris Flower Classification Using KNN

A machine learning project that classifies Iris flowers into **Setosa**, **Versicolor**, or **Virginica** using four flower measurements. The project includes a Flask web application for making predictions through a simple browser interface.

## Project Overview

This project uses the Iris dataset to train and evaluate a K-Nearest Neighbors (KNN) classifier. The trained model is integrated into a Flask application, allowing users to enter flower measurements and receive a predicted species.

### Features

- Predicts one of three Iris species.
- Uses four input measurements:
  - Sepal length (cm)
  - Sepal width (cm)
  - Petal length (cm)
  - Petal width (cm)
- Applies feature standardization using `StandardScaler`.
- Displays prediction results through a web interface.
- Includes model evaluation results and a confusion matrix.

## Dataset

The Iris dataset contains **150 observations**, with **4 numerical features** and **3 classes**.

| Class | Number of samples |
|---|---:|
| Iris setosa | 50 |
| Iris versicolor | 50 |
| Iris virginica | 50 |
| **Total** | **150** |

Dataset source: [UCI Machine Learning Repository: Iris](https://archive.ics.uci.edu/dataset/53/iris)

## Model and Evaluation

The primary model is a KNN classifier with `k = 5`, using a standardized feature pipeline.

The dataset was divided into 80% training data and 20% testing data using stratified sampling and `random_state=42`.

| Metric | Result |
|---|---:|
| Accuracy | 93.33% |
| Macro precision | 94.44% |
| Macro recall | 93.33% |
| Macro F1-score | 93.27% |
| Correct predictions | 28 of 30 |

These results are from one fixed train-test split. They should not be interpreted as a guarantee of performance on other datasets or future observations.

## Technology Stack

- Python
- Scikit-learn
- Flask
- Pandas and NumPy
- HTML, CSS, and JavaScript
- Joblib

## Project Structure

```text
iris-flower-classification/
├── app.py
├── requirements.txt
├── README.md
├── iris_dataset.csv
├── models/
│   ├── iris_knn_model.joblib
│   └── metadata.json
├── templates/
│   └── index.html
└── static/
    ├── css/
    │   └── style.css
    └── js/
        └── main.js
```

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/iris-flower-classification.git
cd iris-flower-classification
```

Replace `YOUR-USERNAME` with your GitHub username.

### 2. Create and activate a virtual environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS or Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the application

```bash
python app.py
```

Open the following address in your browser:

```text
http://127.0.0.1:5000
```

## How It Works

1. The user enters the four flower measurements.
2. The Flask application validates the submitted values.
3. The saved machine learning pipeline standardizes the measurements.
4. The KNN model predicts the flower species.
5. The application returns the prediction and displays it in the browser.

## Research Paper

A research paper describing the system, methodology, and experimental evaluation is being prepared.

## Limitations

- The Iris dataset is small and relatively simple.
- Evaluation is based on a single fixed train-test split.
- The model has not been validated on an independently collected dataset.
- The application is intended as an educational and demonstration project, not as a production botanical identification system.

## References

1. R. A. Fisher, “The Use of Multiple Measurements in Taxonomic Problems,” *Annals of Eugenics*, vol. 7, no. 2, pp. 179–188, 1936. [DOI](https://doi.org/10.1111/j.1469-1809.1936.tb02137.x)
2. UCI Machine Learning Repository, [Iris Dataset](https://archive.ics.uci.edu/dataset/53/iris).
3. T. M. Cover and P. E. Hart, “Nearest Neighbor Pattern Classification,” *IEEE Transactions on Information Theory*, vol. 13, no. 1, pp. 21–27, 1967. [DOI](https://doi.org/10.1109/TIT.1967.1053964)
4. F. Pedregosa et al., “Scikit-learn: Machine Learning in Python,” *Journal of Machine Learning Research*, vol. 12, pp. 2825–2830, 2011.

## Author

**Your Name**  
GitHub: [YOUR-GITHUB-USERNAME](https://github.com/YOUR-GITHUB-USERNAME)
