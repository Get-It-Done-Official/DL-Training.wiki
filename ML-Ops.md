# An Overview of the End-to-End Machine Learning Workflow

<img src="https://ml-ops.org/img/ml-engineering.jpg" width=900px>

## Data Engineering: data acquisition & data preparation
1. **Data Ingestion** - Collecting data by using various frameworks and formats, such as Spark, HDFS, CSV, etc. This step might also include synthetic data generation or data enrichment.
2. **Exploration and Validation** - Includes data profiling to obtain information about the content and structure of the data. The output of this step is a set of metadata, such as max, min, and avg of values. Data validation operations are user-defined error detection functions, which scan the dataset in order to spot some errors.
3. **Data Wrangling (Cleaning)** - The process of re-formatting particular attributes and correcting errors in data, such as missing values imputation.
4. **Data Labeling** - The operation of the Data Engineering pipeline, where each data point is assigned to a specific category.
5. **Data Splitting** - Splitting the data into training, validation, and test datasets to be used during the core machine learning stages to produce the ML model.

## ML Model Engineering: ML model training & serving
1. **Model Training** - The process of applying the machine learning algorithm on training data to train an ML model. It also includes feature engineering and hyperparameter tuning for the model training activity.
3. **Model Evaluation** - Validating the trained model to ensure it meets original codified objectives before serving the ML model in production to the end-user.
3. **Model Testing** - Performing the final “Model Acceptance Test” by using the hold backtest dataset.
4. **Model Packaging** - The process of exporting the final ML model into a specific format (e.g. PMML, PFA, or ONNX), which describes the model, in order to be consumed by the business application.

## Code Engineering: integrating ML model into the final product
1. **Model Serving** - The process of addressing the ML model artifact in a production environment.
2. **Model Performance Monitoring** - The process of observing the ML model performance based on live and previously unseen data, such as prediction or recommendation. In particular, we are interested in ML-specific signals, such as prediction deviation from previous model performance. These signals might be used as triggers for model re-training.
3. **Model Performance Logging** - Every inference request results in the log record.

See [ML Ops Org](https://ml-ops.org/) for more details.