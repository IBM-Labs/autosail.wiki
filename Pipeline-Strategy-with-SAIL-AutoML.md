Given that AutoML methods typically optimize a specific objective function using fixed batch data, certain adjustments are necessary to apply them to the evolving data. As described in (Celik 2021), various adaptation strategies can be applied to adapt AutoML methods to data drift and guide to faster convergence. SAIL adapts the strategies explained in this paper to distributed pipeline selection in an AutoML setting. Pipeline strategies in SAIL help find the Machine Learning Pipeline with the best accuracy and in the best time possible with given resource constraints. Each of the pipeline strategies is defined below.

## Detect and Increment

This pipeline strategy finds the best pipeline through SAIL AutoML, monitors pipeline performance and warm-start base estimator, i.e. incrementally fit, when the drift occurs. Only the base model is re-tuned; there is no pipeline tuning when drift is detected. Initially, an instance of the SAIL pipeline is created. It consists of a chain of transformers and a final estimator. SAIL AutoML is run on this pipeline instance using the Ray Tune API. Since this strategy incrementally trains the estimator, only incremental learning algorithms i.e., learners that can continue to train on new data, can be used.

[[images/detect_n_increment.png]]
The strategy collects an initial data batch, finds the best pipeline through SAIL AutoML, and monitors its performance using the scoring function. If the data drift occurs, only the base estimator is fitted incrementally on the new data. The configuration of the pipelines remains the same. After the initial run, the strategy runs in a cycle, indicated by green boxes, as shown in Figure 5. This pipeline strategy assumes that the initial pipeline configuration will remain useful and only the base estimator needs to be updated in case the pipeline performance declines because of concept drift. This approach speeds up the retraining process and boosts the performance of the overall pipeline.

## Detect and Retrain

This is similar to Detect and Retrain, but refit the base estimator instead of warm-start when the drift occurs. Initially, an instance of the SAIL pipeline is created. It consists of a chain of transformers and a final estimator. SAIL AutoML is run on this pipeline instance using the Ray Tune API. In this strategy, incremental and other machine learning algorithms can be used as base estimators, as the model is re-fitted every time drift occurs.

[[images/detect_n_retrain.png]]

The strategy collects an initial data batch, finds the best pipeline through SAIL AutoML, and monitors its performance using the scoring function. If the data drift occurs, the base estimator is re-fitted from scratch on the new data. The configuration of the SAIL Pipeline remains the same. After the initial run, the strategy runs in a cycle, indicated by green boxes, as shown in Figure 6. This pipeline strategy also assumes that the initial pipeline configuration will remain useful and only the base estimator needs to be fitted in case the pipeline performance declines because of concept drift.

## Detect and Warm start

This pipeline strategy finds the best pipeline through SAIL AutoML, monitors pipeline performance, and warm-start SAIL AutoML, i.e., re-run with previously best configurations when the drift occurs. It ultimately produces a new best pipeline. Initially, an instance of the SAIL pipeline is created. It consists of a chain of transformers and a final estimator. SAIL AutoML is run on this pipeline instance using the Ray Tune API.

[[images/detect_n_warm_start.png]]

The strategy collects an initial data batch, finds the best pipeline through SAIL AutoML, and monitors its performance using the scoring function. If the data drift occurs, SAIL AutoML is re-run on the new data using the best earlier evaluated pipeline configurations. This process produces a new best pipeline. After the initial run, the strategy runs in a cycle, indicated by green boxes, as shown in Figure 7. This strategy assumes that the initial pipeline configurations are no longer optimal after concept drift, and a warm start AutoML can lead to faster convergence with constrained time and compute budgets.

## Detect and Restart

This pipeline strategy finds the best pipeline through SAIL AutoML, monitors pipeline performance, and re-start SAIL AutoML, i.e., re-run from scratch when the drift occurs. It ultimately produces a new best pipeline. Initially, an instance of the SAIL pipeline is created. It consists of a chain of transformers and a final estimator. SAIL AutoML is run on this pipeline instance using the Ray Tune API.

[[images/detect_n_restart.png]]

The strategy collects an initial data batch, finds the best pipeline through SAIL AutoML, and monitors its performance using the scoring function. If the data drift occurs, SAIL AutoML is re-run on the new data from scratch with newly found configurations. This process produces a new best pipeline. After the initial run, the strategy runs in a cycle, indicated by green boxes, as shown in Figure 8. This strategy assumes that the initial pipeline configurations are no longer optimal after concept drift, and a re-run of AutoML can help find a better pipeline configuration at the cost of resources and time. This strategy has the possibility of finding a pipeline with the best performance.

## Periodic Restart

This is the most extreme case of all the pipeline strategies. It should only be used when no other pipeline strategies work. It is similar to Detect and Restart, but runs SAIL AutoML on every batch of data.

[[images/periodic_restart.png]]

The strategy collects an initial data batch, finds the best pipeline through SAIL AutoML, and monitors its performance using the scoring function. There is no drift detection. It re-run SAIL AutoML from scratch on the next batch of data. After the initial run, the strategy runs in a cycle, indicated by green boxes, as shown in Figure 9.
