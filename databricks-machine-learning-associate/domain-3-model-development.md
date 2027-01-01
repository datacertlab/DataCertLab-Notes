# Domain 3 — Model Development

Model Development is 31% of the scored exam, the second-largest domain. It tests the decisions you make
between clean data and a registered model: whether machine learning is the right tool, which algorithm to
start with, how to handle imbalanced classes, how to build a pipeline, how to search for
hyperparameters, how to validate honestly, which metric to report, and how to explain the result. Expect
arithmetic (how many models does this search train?), code (which `trial.suggest_` call?) and symptoms
(low training error, high validation error).

| Exam guide objective | Where it is taught |
|---|---|
| Use ML foundations to select the appropriate algorithm for a given model scenario | Choosing the approach |
| Assess whether a machine learning approach is appropriate for a business problem based on data availability, baseline performance, and ROI considerations | Choosing the approach |
| Compare the computational requirements, training time, and data needs of deep learning versus traditional machine learning algorithms for a given problem | Choosing the approach |
| Compare estimators and transformers | Estimators, transformers and pipelines |
| Develop a training pipeline | Estimators, transformers and pipelines |
| Identify methods to mitigate data imbalance in training data | Imbalanced classes |
| Use common classification metrics: F1, Log Loss, ROC/AUC, etc | Measuring a model |
| Use common regression metrics: RMSE, MAE, R-squared, etc | Measuring a model |
| Choose the most appropriate metric for a given scenario objective | Measuring a model |
| Identify the need to exponentiate log-transformed variables before calculating evaluation metrics or interpreting predictions | Measuring a model |
| Assess the impact of model complexity and the bias variance tradeoff on model performance | Bias, variance and complexity |
| Describe the benefits and downsides of using cross-validation over a train-validation split | Validating honestly |
| Perform cross-validation as a part of model fitting | Validating honestly |
| Identify the number of models being trained in conjunction with a grid-search and cross-validation process | Validating honestly |
| Perform random or grid search or Bayesian search as a method for tuning hyperparameters | Searching for hyperparameters |
| Parallelize single node models for hyperparameter tuning | Searching for hyperparameters |
| Use Optuna to perform distributed hyperparameter tuning | Searching for hyperparameters |
| Use SHAP values to explain individual model predictions and identify the most influential features for stakeholder communication | Explaining and simplifying models |
| Use feature importance scores to perform feature selection and reduce model complexity | Explaining and simplifying models |

Definitions and API behaviour on this page come from the Databricks, Apache Spark, scikit-learn, Optuna
and SHAP documentation. The comparison tables, the diagrams and the traps are our exam guidance.

---

## Choosing the approach

**Start from the business outcome, not the model type.** The most common design mistake is to pick a
model first. A well-scoped project has a clear business objective and one measurable goal, such as
"cut forecasting error by 10%". Scoping also asks what data is available and whether it is enough to
learn the target pattern, and whether the dataset is large and representative enough.

Before any advanced model, **establish a simple baseline**: a linear model, a rule-based heuristic or a
SQL aggregation. A baseline protects you from the over-engineering trap, where months of work produce a
model that beats a simple alternative by a negligible margin. scikit-learn's `DummyClassifier`, which
can always predict the most frequent class, is the same sanity check in code. If no Champion model
exists yet, compare a new Challenger against a business heuristic. Then **quantify the return on investment (ROI)**: without
an A/B test or a control group you cannot separate the model's contribution from seasonal trends. A
time-boxed proof of concept on representative data checks that ML can predict well enough before you
commit full resources.

| Machine learning is a good fit when | Machine learning is a poor fit when |
|---|---|
| Enough representative, labelled data exists | Data is scarce, unlabelled or unrepresentative |
| It clearly beats a simple baseline or heuristic | A rule or SQL query gets most of the value |
| The gain can be measured, for example by A/B test | Nobody can attribute or act on the gain |

**Match the algorithm to the target.** The prediction target decides the problem class: classification, regression, forecasting, recommendation, ranking or anomaly detection. Ordering titles on a user's home screen by how likely they are to be watched, for example, is ranking.

| Target | Problem class | Typical starting algorithms |
|---|---|---|
| A number, such as sales or price | Regression | Linear regression, decision tree, random forest, gradient-boosted trees |
| A category, such as churn or fraud | Classification | Logistic regression, decision tree, random forest, gradient-boosted trees |
| No target, find groups | Clustering (unsupervised) | K-means |

Logistic regression predicts a categorical response through the probability of each outcome, despite
its name. Random forests combine many decision trees to reduce the risk of overfitting. Gradient-boosted
trees train trees one after another to minimise a loss. For most business problems, start with
interpretable models such as logistic regression or decision trees, and move to complex architectures
only when needed.

**Deep learning or traditional ML.** Deep learning uses neural networks with many layers. It suits
complex patterns in unstructured data such as images, audio and text, including facial recognition, and it is data- and
computation-intensive, so it often needs GPUs and distributed training. Traditional ML suits most
tabular business problems and trains quickly on CPUs. A project can begin with gradient-boosted trees
and move to deep learning later if the problem demands it.

| | Traditional ML | Deep learning |
|---|---|---|
| Best for | Structured, tabular data | Unstructured data: images, text, audio |
| Data needed | Modest | Large |
| Compute | CPU, minutes to hours | GPU, often distributed |
| Interpretability | Higher | Lower |
| On Databricks | scikit-learn, XGBoost, Spark ML in Databricks Runtime ML | PyTorch, TensorFlow; serverless GPU with AI Runtime |

<details>
<summary><b>Self-check — choosing the approach</b></summary>

1. A team wants to predict next month's revenue per store. Which problem class is it?
2. A rule of thumb already catches most fraud. What must a new model show before it is worth building?
3. A bank has 20,000 rows of tabular loan data. Deep learning or gradient-boosted trees first?
4. What is the first thing to define in an ML project?

Answers: (1) Regression, because the target is a number. (2) A clear, measurable gain over that
heuristic baseline. (3) Gradient-boosted trees: tabular data, modest size, less compute. (4) The business
outcome and one measurable goal, not the model type.

</details>

---

## Estimators, transformers and pipelines

Spark ML has two building blocks.

| | Transformer | Estimator |
|---|---|---|
| Method | `transform()` | `fit()` |
| Does | Converts one DataFrame into another, usually by adding columns | Learns from a DataFrame and returns a Model |
| Examples | `VectorAssembler`, a fitted `LogisticRegressionModel` | `StringIndexer`, `Imputer`, `LogisticRegression` |

**A fitted model is a Transformer.** `LogisticRegression` is an Estimator; calling `fit()` returns a
`LogisticRegressionModel`, which is a Transformer you then use to score data. Transformers include both
feature transformers and learned models.

A **Pipeline** chains stages, each a Transformer or an Estimator, and runs them in order. A Pipeline is
itself an Estimator. Calling `fit()` runs each stage in turn: an Estimator stage is fitted and its model
transforms the data for the next stage. The result is a **PipelineModel**, a Transformer that applies
every fitted step in the same order at scoring time.

```mermaid
flowchart TD
    A["Pipeline<br/>indexer, assembler, lr"] --> B["pipeline.fit(train)"]
    B --> C["PipelineModel<br/>all stages fitted"]
    C --> D["model.transform(test)<br/>predictions"]
```

```python
from pyspark.ml import Pipeline
from pyspark.ml.feature import StringIndexer, VectorAssembler
from pyspark.ml.classification import LogisticRegression

indexer = StringIndexer(inputCol="plan", outputCol="plan_idx")
assembler = VectorAssembler(inputCols=["plan_idx", "tenure"], outputCol="features")
lr = LogisticRegression(featuresCol="features", labelCol="churned")

model = Pipeline(stages=[indexer, assembler, lr]).fit(train)   # a PipelineModel
predictions = model.transform(test)
```

Because the fitted pipeline carries every step, the same preparation runs in training and in scoring.
The pipeline idea is borrowed from scikit-learn, whose `Pipeline` works the same way.

---

## Imbalanced classes

When 95% of transactions are legitimate, a model that always says "legitimate" is 95% accurate and
useless. Imbalance biases a model towards the majority class, and it makes accuracy a misleading metric.
The fixes work on the training data or on the cost of errors.

| Method | How | Spark or scikit-learn |
|---|---|---|
| Cost-sensitive learning (class weights) | Make minority-class errors cost more during training | `class_weight="balanced"`; Spark `weightCol` |
| Undersampling | Keep fewer majority-class rows | `df.sampleBy("label", {0: 0.1, 1: 1.0})` |
| Better metrics | Judge the model on what matters | Recall, F1, area under the curve (AUC), balanced accuracy |

`class_weight="balanced"` weights each class inversely to its frequency. Spark's `LogisticRegression`
takes a `weightCol`; rows without weights count as 1.0, so you add a column that gives minority rows a
larger weight. `sampleBy` draws a stratified sample without replacement, with a fraction per class, which
undersamples the majority.

Two things do not fix imbalance. Collecting more majority-class data makes it worse. Normalising
features changes their scale, not the class balance.

---

## Measuring a model

### Classification

| Metric | Measures | Use when |
|---|---|---|
| Accuracy | Share of correct predictions | Classes are balanced |
| Precision | Of predicted positives, how many are right | False positives are costly, such as blocking good customers |
| Recall | Of actual positives, how many are found | Missing a positive is costly, such as fraud or disease |
| F1 | Harmonic mean of precision and recall | You need one number that balances both, often on imbalanced data |
| ROC AUC | Area under the receiver operating characteristic (ROC) curve, across all thresholds | You compare rankers independent of one threshold |
| Log loss | Quality of the predicted probabilities | Calibrated probabilities matter |

Precision avoids labelling negatives as positive; recall finds all actual positives. Moving the
classification threshold trades one against the other. F1 is the harmonic mean, so it stays low unless
both are reasonably high, and it ranges from 0 to 1. ROC AUC summarises the ROC curve over every
threshold, so it needs no single threshold to be chosen. Log loss is defined on probability estimates,
not on hard 0/1 predictions.

In Spark ML, `BinaryClassificationEvaluator` supports `areaUnderROC` (the default) and `areaUnderPR`.
`MulticlassClassificationEvaluator` defaults to `f1` and also offers `accuracy`, `weightedPrecision`,
`weightedRecall` and `logLoss`.

### Regression

| Metric | Measures | Note |
|---|---|---|
| RMSE | Root mean squared error (RMSE) | Same units as the target; large errors weigh more |
| MAE | Mean absolute error (MAE) | Same units; every error counts in proportion to its size |
| R-squared | Share of the target's variance explained | Best is 1.0; it can be negative |

RMSE is built on squared errors, so a few large misses push it up more than they push up MAE. When big
misses are especially costly, report RMSE; when every unit of error costs the same, MAE is easier to
explain. R-squared has no units and says how much of the variance the model explains.
`RegressionEvaluator` defaults to `rmse` and also offers `mse`, `r2`, `mae` and `var`.

**Choose the metric while scoping, from the business cost of each error.** Rare events call for recall,
F1 or AUC, not accuracy.

### Log-transformed targets

If you trained on `log(price)`, the model predicts log prices. **Exponentiate the predictions before you
compute RMSE or MAE or show them to anyone**, or the error is in log units and the prices are meaningless.

```python
from pyspark.sql import functions as F

scored = model.transform(test).withColumn("pred_price", F.exp("prediction"))
```

scikit-learn's `TransformedTargetRegressor` does this for you: it fits on `func(y)`, such as `np.log`,
and applies `inverse_func`, such as `np.exp`, to every prediction.

<details>
<summary><b>Self-check — metrics</b></summary>

1. A fraud model is 99% accurate on data with 1% fraud. Why is that not reassuring?
2. Missing a sick patient is far worse than a false alarm. Which metric should lead?
3. A model trained on `log(salary)` reports RMSE of 0.2. What must happen before RMSE is meaningful?
4. Which regression metric is in the target's units and punishes large misses most?

Answers: (1) Predicting "no fraud" every time is also 99% accurate. (2) Recall. (3) Exponentiate the
predictions back to salaries, then compute RMSE. (4) RMSE.

</details>

---

## Bias, variance and complexity

A model's error splits into bias, variance and noise. **Bias** is error from a model too simple to
capture the pattern. **Variance** is sensitivity to the particular training set: a model that fits the
training data perfectly but not the true pattern.

| Symptom | Diagnosis | Response |
|---|---|---|
| Training error low, validation error high | High variance (overfitting) | Reduce complexity, add regularisation, use fewer features, more data |
| Training and validation error both high | High bias (underfitting) | Add complexity or better features |
| Both low and close together | Good fit | Keep it |

As complexity grows (deeper trees, more features, weaker regularisation) bias falls and variance rises.
The best model sits between the two. A learning curve plots training and validation scores against
training set size: if both converge at a low score, more data will probably not help, because the
problem is bias. Random forests average many trees, which reduces the variance of a single deep tree.

---

## Validating honestly

Testing a model on the data it trained on hides overfitting. You hold data back.

**Train-validation split** (`TrainValidationSplit`) makes one split, for example `trainRatio=0.75`, and
evaluates each hyperparameter setting once. **k-fold cross-validation (CV)** (`CrossValidator`) splits the data
into k folds, trains k models per setting, each validated on a different fold, and averages the metric.

| | Cross-validation | Train-validation split |
|---|---|---|
| Fits per setting | k | 1 |
| Cost | Higher | Lower |
| Reliability on small data | Higher; uses all data for both roles | Lower; depends on one random split |
| Typical use | Small or medium data, final model selection | Very large data, quick iteration |

Cross-validation does not replace a held-out test set: keep one for the final evaluation. After both
methods pick the best setting, they re-fit the Estimator on the whole dataset with it.

```mermaid
flowchart TD
    A["ParamGridBuilder<br/>every combination"] --> B["CrossValidator<br/>k folds per combination"]
    B --> C["Average metric<br/>per combination"]
    C --> D["Best combination"]
    D --> E["Re-fit on all data"]
```

```python
from pyspark.ml.tuning import CrossValidator, ParamGridBuilder
from pyspark.ml.evaluation import BinaryClassificationEvaluator

grid = (ParamGridBuilder()
        .addGrid(lr.regParam, [0.01, 0.1, 1.0])
        .addGrid(lr.elasticNetParam, [0.0, 0.5])
        .build())                                   # 3 x 2 = 6 combinations
cv = CrossValidator(estimator=pipeline, estimatorParamMaps=grid,
                    evaluator=BinaryClassificationEvaluator(), numFolds=3, parallelism=4)
cv_model = cv.fit(train)                            # 6 x 3 = 18 models, then one re-fit
```

You build the grid with `ParamGridBuilder`, which expands every combination of the values you add.

**Counting models.** Multiply the number of values of every hyperparameter to get the combinations, then
multiply by the number of folds. The guide's example: three values of `C`, two kernels and three values of
`gamma` with 5-fold cross-validation is 3 × 2 × 3 = 18 combinations × 5 folds = **90 models**. The final
re-fit on all data comes on top; exam answers count the cross-validated models. A train-validation split
trains one model per combination.

<details>
<summary><b>Self-check — validation</b></summary>

1. A grid has 4 values of `maxDepth` and 3 of `numTrees`, with 5 folds. How many models are cross-validated?
2. The dataset has 800 rows. Cross-validation or a single split?
3. Does cross-validation remove the need for a test set?
4. Which model does `CrossValidator` return at the end?

Answers: (1) 4 × 3 × 5 = 60. (2) Cross-validation; one split of 800 rows is unreliable. (3) No; hold out
a test set for final evaluation. (4) The Estimator re-fitted on the whole dataset with the best settings.

</details>

---

## Searching for hyperparameters

| Method | How it picks settings | Strength | Weakness |
|---|---|---|---|
| Grid search | Every combination of listed values | Exhaustive, simple | Cost explodes as parameters are added |
| Random search | Samples settings from distributions | Budget set independently of grid size | Ignores what earlier trials learned |
| Bayesian search (TPE) | Models good and bad trials to pick the next | Fewer trials to a good result | Needs earlier trials to learn from |

Random search keeps its budget fixed however many parameters you add, and parameters that do not matter
do not waste trials. Bayesian search learns from earlier trials: Optuna's default **TPE** sampler fits one
model to the parameter values behind the best results and another to the rest, then picks the most
promising next value. Optuna also has `RandomSampler` and `GridSampler`.

### Optuna

Optuna is an open-source library for hyperparameter tuning that scales across compute. You write an
objective function, declare the search space **inside it** with `trial.suggest_` calls, and return the
value to optimise.

| Call | Suggests |
|---|---|
| `trial.suggest_categorical("model", ["SVR", "RandomForest"])` | One of a list of choices, such as the model type |
| `trial.suggest_float("svr_c", 1e-10, 1e10, log=True)` | A float in a range, optionally on a log scale |
| `trial.suggest_int("rf_max_depth", 2, 32)` | An integer in a range |

`suggest_uniform` and `suggest_loguniform` are deprecated; use `suggest_float`, with `log=True` for a log
scale. Choosing between model types is `suggest_categorical`, never `suggest_float` or `suggest_int`.

```python
import optuna, sklearn

def objective(trial):
    name = trial.suggest_categorical("regressor", ["SVR", "RandomForest"])
    if name == "SVR":
        model = sklearn.svm.SVR(C=trial.suggest_float("svr_c", 1e-10, 1e10, log=True))
    else:
        model = sklearn.ensemble.RandomForestRegressor(
            max_depth=trial.suggest_int("rf_max_depth", 2, 32))
    model.fit(X_train, y_train)
    return sklearn.metrics.mean_squared_error(y_val, model.predict(X_val))

study = optuna.create_study(direction="minimize")
study.optimize(objective, n_trials=50)
print(study.best_params)
```

`n_trials` is how many times the objective runs; `study.best_params` holds the winner.

### Running single-node models in parallel

scikit-learn trains on one machine, but each trial is independent, so the trials can run in parallel.

| Approach | Where trials run |
|---|---|
| `study.optimize(..., n_jobs=4)` | Threads on the driver; limited by Python's global interpreter lock (GIL) for CPU-bound work |
| Optuna with Joblib | Parallel workers through Joblib |
| `MlflowSparkStudy` with `MlflowStorage` | Spark executors, with the MLflow Tracking Server as shared storage |
| `groupBy().applyInPandas()` | One single-node model per group, such as per store |

On Databricks, `MlflowSparkStudy` launches parallel Optuna studies on PySpark executors, and
`MlflowStorage` lets every worker share trial results through the MLflow Tracking Server. Its defaults
are the TPE sampler and the `MedianPruner`, which stops unpromising trials early. For a CPU-bound
objective on one machine, prefer process-based parallelism to `n_jobs` threads. Hyperopt is no longer maintained and has left Databricks Runtime ML; Databricks recommends
Optuna or Ray Tune. Spark ML's own `CrossValidator` evaluates settings one at a time unless you set
`parallelism` to 2 or more.

```python
from mlflow.optuna.storage import MlflowStorage
from mlflow.pyspark.optuna.study import MlflowSparkStudy

storage = MlflowStorage(experiment_id=experiment_id)
study = MlflowSparkStudy(study_name="churn-tuning", storage=storage)
study.optimize(objective, n_trials=64, n_jobs=8)
```

<details>
<summary><b>Self-check — search and Optuna</b></summary>

1. Which call lets each trial choose between XGBoost and a random forest?
2. Ten hyperparameters, a fixed budget of 100 trials. Grid or random search?
3. A colleague uses `trial.suggest_uniform`. What should replace it?
4. How do Optuna trials of a scikit-learn model run on Spark executors on Databricks?

Answers: (1) `trial.suggest_categorical`. (2) Random search; its budget does not grow with the grid.
(3) `trial.suggest_float`. (4) With `MlflowSparkStudy`, sharing results through `MlflowStorage`.

</details>

---

## Explaining and simplifying models

**SHAP** (SHapley Additive exPlanations) explains the output of any model with Shapley values from game
theory: it shares credit for one prediction among the input features. Each feature's SHAP value says how
much it pushed this prediction above or below the model's expected output, and the values add up to the
prediction.

| Plot or tool | Scope | Shows |
|---|---|---|
| Waterfall plot | One prediction | From the expected output, each feature's push to this prediction |
| Bar plot | Whole dataset | Mean absolute SHAP value per feature: global importance |
| Beeswarm plot | Whole dataset | Every row's SHAP value per feature, coloured by feature value |
| `mlflow.shap.log_explanation` | A run | Logs base values, SHAP values and a summary bar plot as artifacts |

Use a waterfall plot to tell a customer why their loan was declined, and a bar or beeswarm plot to tell
stakeholders which features drive the model overall. Explainability requirements are part of scoping,
because the stakeholders who sign off on production may demand them.

**Feature importance for feature selection.** Tree models report importances: Spark's
`featureImportances` averages each feature's importance across the trees and normalises the vector to sum
to 1; scikit-learn's `feature_importances_` is impurity based. scikit-learn's `SelectFromModel` drops
features whose importance falls below a threshold, which gives a simpler model that trains faster and
overfits less.

Impurity-based importance has two weaknesses. It can rank features highly that do not predict unseen data
when the model overfits, and it favours high-cardinality features over binary ones. Permutation
importance, computed on held-out data, avoids both.

<!-- dcl:links:practice — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

## 🎯 Test Your Knowledge

Covered the domain? Test yourself with the DataCertLab Databricks Machine Learning Associate Practice Tests, then use the traps below as your last check.

👉 [Practice on Udemy](https://www.udemy.com/course/dcl-databricks-cert-machine-learning-associate-practice-tests/?referralCode=FCED0F167E80B3D64AA4)

> 💡 **Tip:** Open the link in a new tab to keep these notes open for reference.

Learn → Practice → Review → Improve

<!-- /dcl:links:practice -->

---

## Traps worth carrying into the exam

- **Business outcome and a simple baseline first**, then ML only if it clearly beats the baseline.
- **Numeric target is regression, category is classification**, no target is clustering.
- **Deep learning for unstructured data**; it needs more data and compute.
- **A fitted model is a Transformer.** `fit()` belongs to Estimators.
- **Class weights or undersampling** fix imbalance; more majority data and normalisation do not.
- **Accuracy misleads on imbalanced data.** Use recall, F1 or AUC.
- **Log loss scores probabilities; F1 is a harmonic mean; AUC needs no threshold.**
- **RMSE is in target units and punishes large errors**; R-squared can be negative.
- **Exponentiate log-scale predictions** before computing metrics.
- **Low training error, high validation error is overfitting**: reduce complexity or regularise.
- **Models trained = combinations × folds.** The final re-fit is extra.
- **Cross-validation is costlier but more reliable** and still needs a test set.
- **`suggest_categorical` for model choice**; `suggest_uniform` is deprecated.
- **`MlflowSparkStudy` spreads Optuna trials over Spark**; Hyperopt is retired.
- **Waterfall for one prediction, bar plot for global importance.**

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 Databricks Machine Learning Associate Practice Tests on Udemy](https://www.udemy.com/course/dcl-databricks-cert-machine-learning-associate-practice-tests/?referralCode=FCED0F167E80B3D64AA4) · [🎬 Databricks Machine Learning Associate video course on Udemy](https://www.udemy.com/course/dcl-databricks-machine-learning-associate-exam-prep/?referralCode=CB6DC9135A7FCDFD8981) · [← Databricks Machine Learning Associate exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
