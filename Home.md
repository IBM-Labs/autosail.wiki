## Welcome to the SAIL wiki!

1. <a href="#what">What is SAIL?</a>
1. <a href="#purpose">Difference with River and other existing incremental machine learning libraries.</a>
1. <a href="#comparison_with_ray">Spark vs Ray for incremental models.</a>
1. <a href="#architecture">SAIL Architecture and Model Framework</a>
1. [Contributing to SAIL code](https://github.com/IBM/sail/wiki/How-to-contribute-to-SAIL)
1. [Developer's Guide](https://github.com/IBM/sail/wiki/Developer-Guidelines)
1. [Installation](https://github.com/IBM/sail/wiki/Installation)
1. [Introduction to SAIL Models](https://github.com/IBM/sail/wiki/Introduction-to-SAIL-Models)
1. [A guide to SAIL Pipeline](https://github.com/IBM/sail/wiki/A-guide-to-SAIL-Pipeline)
1. [Getting started with SAIL AutoML](https://github.com/IBM/sail/wiki/Getting-started-with-SAIL-AutoML)
1. [Step by step guide to AutoML training](https://github.com/IBM/sail/wiki/Step-by-step-guide-to-AutoML-training)
1. [Pipeline Strategy with SAIL AutoML](https://github.com/IBM/sail/wiki/Pipeline-Strategy-with-SAIL-AutoML)
1. [Examples and Notebooks](https://github.com/IBM/sail/wiki/Examples-and-Notebooks)

<a name="what" />

## What is SAIL?

SAIL is a python library for experimenting with streaming processing engines (SPEs) and incremental machine learning (IML) models. The main features of SAIL are:

- Common interface for all incremental models available in libraries like Scikit-Learn, Pytorch, Keras and River.
- Distributed computing for model selection, ensembling etc.
- Hyperparameter optimization for incremental models (TODO).
- Interface and pipelines that implement incremental models for both offline and online learning.

<a name="purpose" />

## Difference with River and other existing incremental machine learning libraries.

SAIL leverages the existing machine learning libraries like River, sklearn etc and creates a common set of APIs to run these models in the backend. In particular, while River provides minimal utilities for deep learning models, it does not focus on deep learning models developed through Pytorch and Keras. In addition, models in SAIL are parallelized using Ray. The parallelization results in three major advatages that are particularly important for incremental models with high volume and high velocity data:

- Faster computational times for ensemble models.
- Faster computational times for ensemble of forecasts.
- Creates a clean interface for developing AutoML algorithms for incremental models.

<a name="comparison_with_ray" />

## Spark vs Ray for incremental models.

SAIL could have been parallelized using Spark as well. However, to keep the streaming processing engines and machine learning tasks independent, Ray was preferred as the data can then be handled using Pandas, Numpy etc efficiently. This flexibility further allows using other SPEs like Flink or Storm without updating the parallelization framework for IML models.

<a name="architecture" />

## SAIL Architecture

### SAIL Pipeline

[[images/architecture.png]]

### Model Framework

[[images/model_framework.png]]
