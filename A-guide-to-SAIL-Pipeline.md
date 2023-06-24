## Introduction

SAIL Pipeline extends the capability of the Scikit-learn pipeline to incremental learning and adds compatibility with machine learning models from [River, Keras and PyTorch] via SAIL Wrappers.

[[images/architecture.png]]

Above figure describes the architecture of SAIL AutoML pipeline and gives an overview of its framework design and components. The framework offers an end-to-end AutoML workflow engineered by a SAIL pipeline which enables data ingestion, cleaning, feature selection, model selection, incremental training, scoring and monitoring for data drifts. The workflow covers all the aspects of the AutoML life cycle, from data collection to engineering it, to fit the given estimator while handling the data drift. The workflow is made intelligent through a robust set of APIs offered by the SAIL framework. The various components adhere to the SAIL modelling patterns making it efficient when executing them over the pipeline APIs. The pipeline can run distributed using the Ray Ecosystem.

The architecture diagram shows three base components: (a) SAIL Pipeline, (b) SAIL Model, and (c) Ray API (Philipp 2017). The SAIL Pipeline acts as a backbone that produces production-ready incremental models. It streamlines training aspects such as chaining pre-processing tasks, model optimisation, incremental training and monitoring. The pipeline works with several standard transformers and pre-processors for data transformation tasks. The Transformer API accepts a mix and match of multiple transformers from libraries like River (Montiel 2021) and Scikit-learn (Pedregosa 2011). It is responsible for ingesting data from high-frequency and high-volume data sources such as RES Systems. The pipeline can be executed exclusively for pre-processing tasks. The data cleaning component deals with data manipulation and cleaning jobs. The Feature Selection activity is completed through a Float Python library integrated into the SAIL. 

The SAIL Model is an abstract layer that enforces and provides standard APIs to access ML models built using libraries like PyTorch (Paszke 2019), Keras (Chollet 2015), River (Montiel 2021) and Scikit-learn (Pedregosa 2011). It follows Scikit-learn-like terminology and routines and provides a consistent experience across cross-library model training. The Model API inside the SAIL Pipeline complements the SAIL Model with Distributed Hyper-parameter Optimisation (HPO), model selection and incremental training operations. It has broad applicability with choices of fitting the estimator from scratch or partially fitting a trained estimator on the new data. The Evaluation API uses a consistent measurement process to quantify the quality of model predictions on the test data. The output is evaluated against the ground truth using various metrics. It monitors for data drift and triggers model selection to re-evaluate model parameters.

## Step by step guide to AutoML training
### Model Definition

Define and create instances of incremental models to tune with SAIL AutoML. Choose any model from `sail/models`.

```python
logistic_reg = LogisticRegression(optimizer=optim.SGD(0.1))
random_forest = AdaptiveRandomForestClassifier(n_models=10)
```

### Create SAIL Pipeline

Define steps i.e. a list of transformers. The last element of the list must be an estimator, either a classifier or regressor. The estimator can be an incremental model or a "passthrough". The value "passthrough" indicates that it will get replaced with different estimators during the tuning process. SAIL Pipeline takes in a list containing transformers chain.

```python
steps = [
    ("Imputer", SimpleImputer(missing_values=np.nan, strategy="mean")),
    ("standard_scalar", StandardScaler()),
    ("classifier", "passthrough"),
]
sail_pipeline = SAILPipeline(steps=steps)
```

### Define hyper-parameters grid to tune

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

### Create SAILAutoPipeline Instance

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

### Collect data and Start Training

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

### Report performance

```python
from sklearn.metrics import confusion_matrix, classification_report
print(classification_report(y_true, y_preds))
```

[[images/report.png]]

### Plot confusion matrix

```python
import seaborn as sns

cf_matrix = confusion_matrix(y_true, y_preds)
sns.heatmap(cf_matrix/np.sum(cf_matrix), annot=True, fmt='.2%', cmap='Blues')
```

[[images/confusion_matrix.png]]
