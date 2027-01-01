# Domain 4 — Model Deployment and Monitoring

Model Deployment and Monitoring is 13% of the scored exam. It tests what happens after a model is
registered: which serving mode fits your latency and volume, and whether you promote code or a trained
model. It also covers creating, querying and splitting traffic on a Model Serving endpoint, scoring in
batch with pandas or in a stream with Lakeflow pipelines, and noticing when a model drifts. Expect scenario questions that hinge on one requirement
(nightly, sub-second, continuous) and code questions about request formats, `traffic_config` and custom
metric definitions.

| Exam guide objective | Where it is taught |
|---|---|
| Identify the differences and advantages of model serving approaches: batch, realtime, and streaming | Batch, real time or streaming |
| Choose a deploy code or deploy model approach based on model size, training cost, and organizational complexity | Deploy code or deploy models |
| Deploy a custom model to a model endpoint | Serving a custom model |
| Deploy and query a model for realtime inference | Serving a custom model |
| Split data between endpoints for realtime inference | Splitting traffic between models |
| Use pandas to perform batch inference | Batch inference with pandas |
| Identify how streaming inference is performed with Lakeflow pipelines | Streaming inference with Lakeflow pipelines |
| Detect various drift types using Databricks Data profiling | Detecting drift with data profiling |
| Create a custom metric to support a given ML modeling need | Custom metrics |

Definitions and API behaviour on this page come from the Databricks, Apache Spark and MLflow
documentation. The comparison tables, the diagrams and the traps are our exam guidance.

---

## Batch, real time or streaming

Every deployment question starts with one fact about the consumer: **how soon does it need the
prediction, and how many predictions does it need at once?**

**Batch inference** scores a whole table on a schedule. Batch or streaming inference is generally the
most cost-effective option for higher-throughput, higher-latency use cases, so a nightly churn score
for every customer is batch. When an application needs a low-latency lookup but the prediction can be
computed in advance, you can still score in batch and publish the results to an online key-value store.
A batch job that loads its model by alias, such as `models:/prod.ml_team.churn@Champion`, picks up a
new Champion version on its next run without any change to the job.

**Real-time inference** answers one request at a time. Real-time use cases need the model deployed as a representational
state transfer (REST) API endpoint, which you create and manage with Model Serving. Model Serving runs those endpoints
on serverless CPU or GPU compute, and they scale up or down as traffic changes.

**Streaming inference** scores records continuously as they arrive. Structured Streaming's default
micro-batch mode processes the stream in small batches, with latency measured in seconds or minutes.
Streaming jobs typically publish their predictions to Unity Catalog tables or to message queues such as
Apache Kafka, not back to a caller.

| Mode | Latency | Where predictions go | Typical case |
|---|---|---|---|
| Batch | Minutes to hours; scheduled | A table, or an online store for lookups | Nightly scores for every customer |
| Streaming | Seconds to minutes; continuous | Unity Catalog tables or a queue such as Kafka | Flagging sensor anomalies as events arrive |
| Real time | Milliseconds; per request | Returned to the caller by a REST API endpoint | Fraud check during checkout |

```mermaid
flowchart TD
    A{"Continuous<br/>stream?"} -->|Yes| S["Streaming"]
    A -->|No| B{"Answer needed<br/>per request?"}
    B -->|No| T["Batch"]
    B -->|Yes| R["Real time"]
```

---

## Deploy code or deploy models

There are two ways to move ML work towards production, and they differ in **what gets promoted: the
model artifact, or the training code that produces it**.

**Deploy code** promotes the training code. The same code moves from development to staging to
production, and the model is trained in each environment. In most situations, Databricks recommends
this approach. It lets the model train on production data inside production where access to production
data is restricted, and automated retraining is safer because the training code has been reviewed,
tested and approved. The cost is a steeper learning curve for data scientists handing code to
collaborators. Typically each environment corresponds to a catalog in Unity Catalog.

**Deploy models** promotes one trained artifact. Consider it when training is very expensive or hard to
reproduce, when all work happens in a single workspace, or when there are no external repos or continuous integration (CI) and continuous delivery (CD)
process. It gives a simpler handoff and trains an expensive model only once. The costs: automated
retraining is tricky, the supporting code for feature engineering, inference and monitoring must be
deployed separately, and the pattern may not be viable when production data cannot be read from the
development environment.

A **hybrid** deploys code to staging, trains there on the full production data, then deploys the model
to production, saving the cost of training in production.

| Signal in the scenario | Points to |
|---|---|
| A large deep neural network that is costly to train and rarely retrained | Deploy models |
| Weekly retraining on new data, with code that rarely changes | Deploy code |
| Development cannot read production data | Deploy code |
| One workspace, no CI/CD, no external repo | Deploy models |
| Automated retraining must be safe and reviewed | Deploy code |

<details>
<summary><b>Self-check — deployment patterns</b></summary>

1. A team trains a vision model once a quarter, and one run costs days of GPU time. Which pattern fits?
2. Developers cannot read production data. Which pattern still lets the model train on it?

Answers: (1) Deploy models: training is expensive and rare, so train once and promote the artifact. (2) Deploy code: the reviewed code runs in production and trains there.

</details>

---

## Serving a custom model

**Custom models** are Python models and custom code that Model Serving deploys as production-grade
APIs on CPU or GPU compute. They can be trained with scikit-learn, XGBoost, PyTorch or Hugging Face
transformers. Before you can serve one, the model must be registered in Unity Catalog or in the
workspace model registry.

| How the model was logged | When to use it |
|---|---|
| Autologging | Turned on automatically in Databricks Runtime for Machine Learning; easiest, least control |
| An MLflow built-in flavor | Manual logging with more detailed control |
| Custom logging with pyfunc | Arbitrary Python code, or extra steps before or after inference |

A pyfunc model subclasses `mlflow.pyfunc.PythonModel`. Its `load_context` method loads the model's
artifacts once, when the model is loaded, so `predict` does not reload them on every request.

**Create the endpoint** in the UI by clicking **Serving** in the sidebar, then **Create serving
endpoint**. You select the model and version, the percentage of traffic it receives, a workload size
under **Compute scale-out**, and whether the endpoint scales to zero. Scale to zero is not recommended
for production endpoints, because capacity is not guaranteed at zero, and an endpoint that has scaled
to zero adds a cold start before it can serve again. A new endpoint reports `NOT_READY` until its
deployment finishes and `READY` after that. In code, the MLflow Deployments client does the same:

```python
from mlflow.deployments import get_deploy_client

client = get_deploy_client("databricks")
client.create_endpoint(
    name="churn-endpoint",
    config={"served_entities": [{
        "entity_name": "prod.ml.churn_model",
        "entity_version": "3",
        "workload_size": "Small",
        "scale_to_zero_enabled": False,
    }]},
)
```

**Query the endpoint** with the same client's `predict`, from an outside application with a `POST` request to
`/serving-endpoints/{endpoint-name}/invocations` and a Databricks API token, from SQL with the
`ai_query` function, or from the endpoint's **Query endpoint** page, where **Show Example** loads the
input example logged with the model. The response carries a `predictions` key.

```python
response = client.predict(
    endpoint="churn-endpoint",
    inputs={"dataframe_split": {
        "columns": ["tenure", "monthly_spend"],
        "data": [[12, 49.0], [3, 120.5]],
    }},
)
response["predictions"]
```

| Request key | What it holds | Notes |
|---|---|---|
| `dataframe_split` | A pandas DataFrame in split orientation | Recommended for DataFrame input |
| `dataframe_records` | A pandas DataFrame in records orientation | Does not guarantee column order |
| `inputs` | Tensor input, in JSON | For tensor-based models |

For production authentication, Databricks recommends machine-to-machine OAuth tokens.

---

## Splitting traffic between models

One endpoint can serve several models, or several versions of one model, and **split traffic between
them** to compare performance or run an A/B test. That lets you test a new version while the current
one stays in production, as a gradual rollout before a Challenger replaces the Champion. You set the
initial split when you create the endpoint and change it later with an update.

```json
"traffic_config": {
  "routes": [
    {"served_entity_name": "current",    "traffic_percentage": 90},
    {"served_entity_name": "challenger", "traffic_percentage": 10}
  ]
}
```

Three rules come up in questions. The percentages must add up to 100, with one `routes` entry for each
served entity. Served entity names must be unique on the endpoint. And a request sent to
`/serving-endpoints/{endpoint}/served-models/{name}/invocations` reaches that one model and ignores the
traffic settings.

<details>
<summary><b>Self-check — traffic split</b></summary>

1. A team routes 80% to the current model and 10% to a challenger. What happens?
2. A tester sends every request to the challenger's served-models URL. Which model answers?

Answers: (1) The configuration is invalid: the percentages must add up to 100. (2) The challenger, every time: that URL ignores the traffic settings.

</details>

---

## Batch inference with pandas

A **pandas user-defined function (UDF)**, also called a vectorized UDF, uses Apache Arrow to move data and pandas to work on it.
Its vectorized operations can be up to 100x faster than a row-at-a-time Python UDF. Spark runs it by
splitting the data into batches of rows, calling your function on each batch and concatenating the
results; the function never sees the whole table at once.

| pandas UDF type | Signature | Use it for |
|---|---|---|
| Series to Series | `pd.Series -> pd.Series` | Vectorized scalar work with `select` or `withColumn` |
| Iterator of Series | `Iterator[pd.Series] -> Iterator[pd.Series]` | State initialised once, such as loading a model, then applied to every batch |

For a registered model you rarely write the UDF yourself. `mlflow.pyfunc.load_model` loads a model by
URI, and its `predict` accepts a pandas DataFrame, which suits data that fits on one machine.
`mlflow.pyfunc.spark_udf` wraps the same model as a Spark UDF so a Spark DataFrame is scored across the
cluster:

```python
import mlflow

predict = mlflow.pyfunc.spark_udf(spark, "models:/prod.ml.churn_model@Champion")
scored = customers.withColumn("churn_score", predict(*feature_cols))
```

AI Functions such as `ai_query` can also run batch inference from SQL on data stored in Databricks.

---

## Streaming inference with Lakeflow pipelines

Lakeflow pipelines are built on Apache Spark Declarative Pipelines, a declarative framework for batch
and streaming pipelines in SQL and Python. A pipeline can use Spark operations, UDFs, custom logic and
MLflow models as transformations, so streaming inference means **applying the model inside the
pipeline**, for example as a Spark UDF, not calling a serving endpoint. A table defined by reading its
source as a stream is a streaming table that updates incrementally. The documented pattern is to build the model's URI, define a Spark UDF that loads it, and call the UDF in
your table definitions. Pipelines do not install MLflow by default, so add it to the pipeline's
environment dependencies.

```python
from pyspark import pipelines as dp
import mlflow

score = mlflow.pyfunc.spark_udf(spark, "models:/prod.ml.anomaly@Champion")

@dp.table
def scored_readings():
    return (spark.readStream.table("bronze_readings")
            .withColumn("anomaly", score("temp", "vibration")))
```

You do not order the steps yourself: a running pipeline analyses the dependencies between its objects
and orchestrates their execution and parallelism. When event volume swings, **enhanced autoscaling**
adds and removes compute as the workload changes, with minimal impact on processing latency. It is on
by default for new pipelines and always on for serverless pipelines, and it optimises streaming
workloads by shutting down under-utilised nodes, where classic autoscaling scales down only idle nodes.

---

## Detecting drift with data profiling

**Data profiling** computes summary statistics for a table over time, so you can see historical trends.
Point it at an inference table of model inputs and predictions and it tracks the model and its serving
endpoint too, monitoring data drift and model performance, with alerts and dashboards. An alert can tell
you when to retrain, based on a shift in incoming data or a drop in model performance.

| Profile type | Use it for | What it computes |
|---|---|---|
| Inference | A model's request log: timestamp, inputs, prediction, optional ground-truth label | Model performance and data quality across time windows |
| Time series | A table with a timestamp column | Data quality across time windows |
| Snapshot | Any other table, up to 4TB | Data quality over the whole table on every refresh |

An inference profile is configured with a `problem_type` of classification or regression, a prediction
column, a timestamp column and a model identifier (ID) column. Profiling writes **two metric tables**, profile
metrics and drift metrics, plus a dashboard.

Drift is measured two ways. **Consecutive drift** compares a time window with the previous window.
**Baseline drift** compares a window with a baseline table, and is computed only when you provide one.
For an inference profile, a good baseline is the data the model was trained or validated on, so you are
alerted when production data moves away from what the model learned.

| Drift statistic | Column type |
|---|---|
| Kolmogorov-Smirnov (KS) test | Numeric only |
| Wasserstein distance, population stability index | Numeric only |
| Chi-square test | Categorical only |
| Jensen-Shannon, total variation and L-infinity distance | Categorical only |

```mermaid
flowchart TD
    A["Inference table<br/>requests and predictions"] --> B["Inference profile<br/>refreshes"]
    B --> C["Profile metrics<br/>and drift metrics tables"]
    C --> D{"Past the<br/>threshold?"}
    D -->|Yes| E["Alert,<br/>then retrain"]
    D -->|No| F["Keep serving"]
```

<details>
<summary><b>Self-check — drift</b></summary>

1. There is no baseline table, but the team wants to compare this week's inputs with last week's. Which drift do they read?
2. Which test flags drift in a numeric column such as transaction amount?

Answers: (1) Consecutive drift; baseline drift needs a baseline table. (2) The Kolmogorov-Smirnov test, or Wasserstein distance; chi-square is for categorical columns.

</details>

---

## Custom metrics

When the built-in metrics miss a business need, you add a **custom metric**. Its definition is a Jinja
template for a single SQL column expression, with no joins or subqueries, declared with `MonitorMetric`.

| Custom metric type | Calculated from | Stored in |
|---|---|---|
| Aggregate | Columns of the primary table | Profile metrics table |
| Derived | Previously computed aggregate metrics, without re-reading the table | Profile metrics table |
| Drift | Aggregate or derived metrics compared across two windows, or with the baseline | Drift metrics table |

A metric that uses more than one column sets `input_columns=[":table"]`. In an inference profile,
`{{prediction_col}}` and `{{label_col}}` stand for the prediction and ground-truth label columns. A
weighted error that penalises mistakes on critical rows more heavily is therefore an aggregate metric:

```python
from databricks.sdk.service.catalog import MonitorMetric, MonitorMetricType
from pyspark.sql import types as T

MonitorMetric(
    type=MonitorMetricType.CUSTOM_METRIC_TYPE_AGGREGATE,
    name="weighted_error",
    input_columns=[":table"],
    definition="""avg(CASE WHEN {{prediction_col}} = {{label_col}} THEN 0
                  WHEN critical = TRUE THEN 2 ELSE 1 END)""",
    output_data_type=T.StructField("output", T.DoubleType()).json(),
)
```

A drift metric on top of it refers to the current window as `{{current_df}}` and the comparison window
as `{{base_df}}`, for example `{{current_df}}.weighted_error - {{base_df}}.weighted_error`.

<!-- dcl:links:practice — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

## 🎯 Test Your Knowledge

Covered the domain? Test yourself with the DataCertLab Databricks Machine Learning Associate Practice Tests, then use the traps below as your last check.

👉 [Practice on Udemy](https://www.udemy.com/course/dcl-databricks-cert-machine-learning-associate-practice-tests/?referralCode=FCED0F167E80B3D64AA4)

> 💡 **Tip:** Open the link in a new tab to keep these notes open for reference.

Learn → Practice → Review → Improve

<!-- /dcl:links:practice -->

---

## Traps

- **"Real time is always best."** A nightly score for every row is batch; it is cheaper at high volume.
- **"Low latency needs an endpoint."** Not if predictions can be computed ahead and published to an online store.
- **"Deploy models is the default."** Databricks recommends deploy code in most situations.
- **"Scale to zero saves money in production."** It is not recommended for production: capacity is not guaranteed, and the first request waits for a cold start.
- **"`dataframe_records` is the recommended format."** `dataframe_split` is; records does not keep column order.
- **"Traffic can total less than 100%."** The percentages must add up to 100.
- **"Querying one served model follows the split."** The served-models URL ignores traffic settings.
- **"A pandas UDF gets the whole table."** It gets batches of rows.
- **"Streaming inference calls an endpoint."** The model runs inside the pipeline as a transformation.
- **"Drift always needs a baseline."** Consecutive drift compares with the previous window.
- **"KS works on categories."** KS is numeric; chi-square is categorical.
- **"A derived metric reads the table."** It builds on aggregate metrics; drift metrics go to the drift table.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 Databricks Machine Learning Associate Practice Tests on Udemy](https://www.udemy.com/course/dcl-databricks-cert-machine-learning-associate-practice-tests/?referralCode=FCED0F167E80B3D64AA4) · [🎬 Databricks Machine Learning Associate video course on Udemy](https://www.udemy.com/course/dcl-databricks-machine-learning-associate-exam-prep/?referralCode=CB6DC9135A7FCDFD8981) · [← Databricks Machine Learning Associate exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
