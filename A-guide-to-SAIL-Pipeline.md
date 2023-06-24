## Introduction

SAIL Pipeline extends the capability of the Scikit-learn pipeline to incremental learning and adds compatibility with machine learning models from [River, Keras and PyTorch] via SAIL Wrappers.

## Model Definition

Define and create instances of incremental models to tune with SAIL AutoML. Choose any model from `sail/models`.

```python
logistic_reg = LogisticRegression(optimizer=optim.SGD(0.1))
random_forest = AdaptiveRandomForestClassifier(n_models=10)
```

## Create SAIL Pipeline

Define steps i.e. a list of transformers. The last element of the list must be an estimator, either a classifier or regressor. The estimator can be an incremental model or a "passthrough". The value "passthrough" indicates that it will get replaced with different estimators during the tuning process. SAIL Pipeline takes in a list containing transformers chain.

```python
steps = [
    ("Imputer", SimpleImputer(missing_values=np.nan, strategy="mean")),
    ("standard_scalar", StandardScaler()),
    ("classifier", "passthrough"),
]
sail_pipeline = SAILPipeline(steps=steps)
```

## Define hyper-parameters grid to tune

```shell
params_grid = [
    {
        "classifier": [logistic_reg],
        "classifier**l2": [0.1, 0.9],
        "classifier**intercept_init": [0.2, 0.5],
    },
    {
        "classifier": [random_forest],
        "classifier\_\_n_models": [5, 10],
        "Imputer": ["passthrough"],
    },
]
```

## Create SAILAutoPipeline Instance

```python
auto_pipeline = SAILAutoPipeline(
    pipeline=sail_pipeline,
    pipeline_params_grid=params_grid,
    search_data_size=1000,
    search_method=SAILTuneGridSearchCV,
    search_method_params={
        "max_iters": 1,
        "early_stopping": False,
        "mode": "max",
        "scoring": "accuracy",
        "pipeline_auto_early_stop": False,
        "keep_best_configurations": 2
    },
    drift_detector=ADWIN(delta=0.001),
    pipeline_strategy="DetectAndIncrement",
)
```

As shown above, SAILAutoPipeline class takes in the following parameters:

- pipeline: instance of SAIL Pipeline
- pipeline_params_grid: parameters for Hyper-parameter tuning.
- search_data_size: batch size to use for tuning.
- search_method: Tuning function from Ray Tune.
- search_method_params: search parameters of Tuning function
- drift_detector: Instance of drift detector from River Library
- pipeline_strategy: One of the Pipeline Strategies.

## Collect data and Start Training

```python
X = pd.read_csv("datasets/agrawal.csv").head(50000)
y = X["class"]
X.drop("class", axis=1, inplace=True)

y_preds = []
y_true = []
batch_size = 50

start = 0
for end in range(50, 2001, batch_size):

    X_train = X.iloc[start:end]
    y_train = y.iloc[start:end]

    if end > 1000: # search_data_size is 1000
        preds = auto_pipeline.predict(X_train)
        y_preds.extend(list(preds))
        y_true.extend(list(y_train))

    auto_pipeline.train(X_train, y_train)
    start = end
```

## Report performance

```python
from sklearn.metrics import confusion_matrix, classification_report
print(classification_report(y_true, y_preds))
```

[[images/report.png]]

## Plot confusion matrix

```python
import seaborn as sns

cf_matrix = confusion_matrix(y_true, y_preds)
sns.heatmap(cf_matrix/np.sum(cf_matrix), annot=True, fmt='.2%', cmap='Blues')
```

[[images/confusion_matrix.png]]
