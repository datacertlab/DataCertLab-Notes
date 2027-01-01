# Domain 1 — Databricks Machine Learning

Databricks Machine Learning is 36% of the scored exam, the largest domain. It tests whether you can
run the machine learning lifecycle on the platform itself: compute set up for ML, features stored and
reused through Feature Store, experiments tracked in MLflow, and models registered, tagged and
promoted in Unity Catalog. Expect code in the options. Many questions show a call to
`FeatureEngineeringClient`, `mlflow` or `MlflowClient` and ask which one does the job, or what a
call returns.

The sections follow the life of one model, from how the team works to how the winning version
reaches production.

| Exam guide objective | Where it is taught |
|---|---|
| MLOps best practices; promoting code vs promoting models | How a team runs ML on Databricks |
| Advantages of ML runtimes | Compute built for machine learning |
| Feature store tables: account level vs workspace level; create; write | Feature tables in Unity Catalog |
| Train and score with feature store features | Training and scoring with features |
| Online vs offline feature tables | Offline and online feature tables |
| Manually log metrics, artifacts and models; Autologging | Recording runs in MLflow |
| Best run with the Client API; MLflow UI; compare two runs | Finding and comparing the best run |
| Register with the Client API; Unity Catalog vs workspace registry | Registering models in Unity Catalog |
| Set or remove a tag; challenger to champion with aliases | Tags, aliases and promotion |

Definitions, limits and recommendations on this page are Databricks' own, from its documentation.
The comparison tables, the diagrams and the traps are our exam guidance.

---

## How a team runs ML on Databricks

MLOps is a set of processes and automated steps for managing code, data and models, so that ML
systems keep performing, stay stable and stay efficient over the long term. It combines DevOps,
DataOps and ModelOps. The exam tests it as a handful of recommendations, and each one answers a
specific question.

| Question | Databricks recommendation |
|---|---|
| Where does code live? | In Git, synced into the workspace with Databricks Git folders |
| Where do data and features live? | In Delta tables, with access controls on who reads and modifies them |
| How is model development tracked? | With MLflow: code snapshots, parameters, metrics and metadata |
| Where are models managed? | Models in Unity Catalog, for versioning, governance and deployment status |

**Keep separate environments for development, staging and production, with clearly defined
transitions between them.** Each environment is typically its own catalog in Unity Catalog, such as
`dev`, `staging` and `prod`. A model trained during development is registered to the `dev` catalog.
The environment is expressed by the catalog, not by the model's name.

```mermaid
flowchart TD
    A["Development<br/>dev catalog"] --> B["Staging<br/>test all pipeline code"]
    B --> C["Production<br/>prod catalog"]
    C --> D["Challenger passes checks"]
    D --> E["Promoted to Champion<br/>by alias update"]
```

**In development**, data scientists explore and build. Exploratory data analysis (EDA) is interactive,
iterative notebook work that asks whether the available data can solve the business problem at all.
It is generally not part of a deployed pipeline. Ideally, data scientists also have read-only access
to production data in the `prod` catalog, so they can study current predictions and performance.
Where that is not possible, a snapshot of production data can be written to the `dev` catalog.

**In staging**, all of the ML pipeline code is tested: training, feature engineering and inference.
Integration tests run all the pipelines together, including monitoring, to make sure they work
correctly as a set. Staging should match production as closely as is reasonable.

**In production**, data scientists typically have no write or compute access. They should still see
test results, logs, model artifacts, pipeline status and monitoring tables. A newly trained model
goes through a validation pipeline. If it passes the pre-deployment checks, it can be given the
`Challenger` alias; if it fails, the process ends. The deployment pipeline then either promotes the
challenger to `Champion` with an alias update or compares the existing champion with the new
challenger first.

### Promote the code or promote the model

This is the decision the guide names most directly: when promoting code is preferred over promoting
models, and vice versa. The exam frames it as a scenario.

**In most situations Databricks recommends deploying code.** The training code moves from
development to staging to production, and the model is trained in each environment. In production
it trains on the full production data. Deploying models is the alternative: training code produces the model artifact in
development, the artifact is tested in staging, and then it is deployed to production.

| | Deploy code | Deploy models |
|---|---|---|
| What moves | Training code | The trained model artifact |
| Where the model trains | In each environment, on production data in production | Once, in development |
| Choose it when | Production data access is restricted; you want safe automated retraining | Training is very expensive or hard to reproduce; one workspace; no continuous integration (CI) and continuous delivery (CD) or external repos |
| Watch out for | A steeper handoff for data scientists; templates help | Supporting code ships separately; retraining is tricky; prod data may be unreachable from dev |

Deploy code suits organisations that restrict access to production data, because the model is
trained where the data lives. Automated retraining is also safer, because the code that retrains has
already been reviewed and tested. Deploying models gives data scientists a simpler handoff, and an
expensive model is trained only once. **With deploy models, the supporting code still has to reach
production separately**: feature engineering, inference and monitoring pipelines do not travel inside
the artifact.

There is a middle option. If the model must be trained in staging over the full production dataset,
a hybrid deploys code to staging, trains there, and deploys the model to production. That saves
production training cost at the price of extra staging cost.

Two details decide close questions. Models and the code that builds them change at different
speeds: a fraud model retrained weekly changes more often than its code, while an expensive deep
network may be retrained rarely even though its serving code changes. And when retraining in each
environment is too expensive, Unity Catalog lets you copy a model version from one registered model
to another, for example from `staging` to `prod`, to promote it across environments.

> **Trap.** "Deploy code" does not mean shipping the development model with its code attached. The
> model is retrained in each environment. If an option says the dev-trained model is copied to
> production, that is deploy models.

<details>
<summary><b>Self-check — MLOps and promotion</b></summary>

1. A bank's data scientists cannot read production data from the development workspace. Which
   deployment pattern fits, and why?
2. A model takes nine days of GPU time to train and lives in a single workspace. Which pattern fits?
3. The team deploys models. What else must they deploy to production separately?
4. Where should exploratory data analysis run: in the deployed pipeline or in development?

Answers: (1) Deploy code, because the model is trained on production data inside production.
(2) Deploy models, so the expensive training runs once. (3) The supporting code: feature
engineering, inference and monitoring pipelines. (4) In development, as interactive notebook work;
it is generally not part of a deployed pipeline.
</details>

---

## Compute built for machine learning

**Databricks Runtime for Machine Learning creates compute with machine learning and deep learning
infrastructure already built, including the most common ML and deep learning libraries.** MLflow is
pre-installed. On a standard Databricks Runtime cluster you would have to install the `mlflow` library
yourself. For top-tier libraries, Databricks updates to the latest package release with each runtime
release and adds support, testing and embedded optimisations.

You get it by selecting the **Machine learning** checkbox when you create compute. That also sets
the access mode to **Dedicated**, which matters: to access Unity Catalog data on compute running
Databricks Runtime ML, the access mode must be Dedicated. Registering models in Unity Catalog from an
ML workload has the same requirement.

Extra libraries go in one of two places. A **compute-scoped library**, or an init script, makes the
library available to every notebook on the compute. A **notebook-scoped** Python library, installed
with `%pip`, serves one notebook session only.

Photon is often offered as a speed-up. It accelerates Spark SQL, Spark DataFrames and feature
engineering. **It is not expected to speed up Python packages such as XGBoost, PyTorch or
TensorFlow**, or Spark RDDs and Pandas UDFs.

> **Currency note.** For custom deep learning on graphics processing units (GPUs), such as fine-tuning,
> Databricks now points to AI Runtime, a serverless GPU offering. The exam objective asks about the
> advantages of ML runtimes, so answer with Databricks Runtime ML.

---

## Feature tables in Unity Catalog

A feature store is a central repository where data scientists find and share features. It also
**makes sure the code that computes a feature is the same at training and at inference**, which is
what keeps a model's training data and its serving data consistent.

### Why the account level wins

The exam guide calls this the account level: feature tables registered in Unity Catalog rather than
inside one workspace. When you register features and models in Unity Catalog you get built-in governance,
lineage, point-in-time joins, and cross-workspace feature sharing and discovery. A feature table in
Unity Catalog automatically gets every Unity Catalog capability. When
a model is trained with Feature Engineering in Unity Catalog, the tables and functions used to
create it are tracked automatically and shown as the model's lineage in Catalog Explorer.

The older Workspace Feature Store kept feature tables inside a single workspace. **It is deprecated,
and Databricks recommends Feature Engineering in Unity Catalog.** It remains only for workspaces
created before 19 August 2024 and for workspaces without Unity Catalog.

| | Feature Engineering in Unity Catalog | Workspace Feature Store |
|---|---|---|
| Where tables live | Unity Catalog, three-level name | One workspace |
| Sharing | Across workspaces | Within the workspace |
| Python client | `FeatureEngineeringClient` | `FeatureStoreClient` |
| Status | Recommended | Deprecated |

> **Currency note.** Feature Store now also offers Feature Views, which Databricks computes for you,
> and recommends them for new use cases. The exam guide tests feature tables, so the answers below
> use feature tables.

### Creating a feature table

**In Unity Catalog, any Delta table with a primary key constraint can serve as a feature table.**
Feature tables are Delta tables, must have a primary key, and use the three-level namespace
`catalog.schema.table`. The primary key can be one column or several.

You can create one with Databricks SQL, with the Python `FeatureEngineeringClient`, or with Lakeflow
pipelines. The client is in the `databricks-feature-engineering` package, pre-installed in Databricks
Runtime 13.3 Long Term Support (LTS) ML and above. The older `databricks-feature-store` package is deprecated.

```python
from databricks.feature_engineering import FeatureEngineeringClient

fe = FeatureEngineeringClient()
fe.create_table(
    name="ml.recommender.customer_features",
    primary_keys=["customer_id"],
    df=customer_features_df,          # schema taken from the DataFrame, rows saved
    description="Customer features",
)
```

`create_table` creates the table, and passing `df` also saves the rows. `write_table` populates and
updates it afterwards. In SQL you create a table with a `PRIMARY KEY` constraint; after that you
write to it like any other Delta table.

An existing Delta table becomes a feature table without copying it. Set the key columns `NOT NULL`
with `ALTER TABLE`, then add the `PRIMARY KEY` constraint. **Only the table owner can declare
primary key constraints.**

When feature values change over time, use a **time series feature table**. Each training row then
gets the latest feature values known as of that row's timestamp. You declare the timestamp column in
the primary key as a time series column with `timeseries_columns`. That is what enables
point-in-time lookups in `create_training_set` and `score_batch`.

A feature table built on a view can be used for offline training and evaluation. It cannot be
published to an online store, and models that use its features cannot be served.

### Writing data to a feature table

`write_table` with `mode="merge"` is how you add or update rows. **Rows whose primary key is not in
the new DataFrame stay unchanged.** The DataFrame you write must contain the table's primary keys,
and its partition keys if it has any.

To add a feature, update the function that computes the features and write its output with
`write_table`. The table's schema is updated and the new values are merged on the primary key. Pass
a streaming DataFrame and `write_table` creates a streaming feature pipeline and returns a
`StreamingQuery`.

What you must not change is the primary key. Altering it breaks the training and serving pipelines
that read the table.

> **Trap.** Merge is not overwrite. If an option says rows missing from the new DataFrame are
> deleted, it is wrong.

<details>
<summary><b>Self-check — feature tables</b></summary>

1. Name two benefits of feature tables in Unity Catalog that a workspace-level feature store does
   not give.
2. A table in Unity Catalog has no primary key. What makes it usable as a feature table, and who can
   do it?
3. You `write_table` with `mode="merge"` and 800 of the table's 1,000 keys. What happens to the
   other 200 rows?
4. Feature values change daily, and training rows carry an event timestamp. What table type and
   argument prevent the model seeing future values?

Answers: (1) Any two of cross-workspace sharing and discovery, centralised governance, lineage and
point-in-time joins. (2) Setting the key columns `NOT NULL` and adding a `PRIMARY KEY` constraint;
only the table owner. (3) They stay unchanged. (4) A time series feature table, with the timestamp
in `timeseries_columns`.
</details>

---

## Training and scoring with features

### Building the training set

You do not join feature tables yourself. You describe what you want with one `FeatureLookup` per
feature table, and `create_training_set` builds the training data.

```python
from databricks.feature_engineering import FeatureLookup

lookups = [
    FeatureLookup(table_name="ml.recommender.customer_features",
                  feature_names=["total_purchases_30d"], lookup_key="customer_id"),
    FeatureLookup(table_name="ml.recommender.product_features",
                  feature_names=["category"], lookup_key="product_id"),
]
training_set = fe.create_training_set(
    df=labels_df,                     # customer_id, product_id, rating
    feature_lookups=lookups,
    label="rating",
    exclude_columns=["customer_id", "product_id"],
)
training_df = training_set.load_df()
```

Each `FeatureLookup` names the table, the features and the key to join on. `feature_names=None`
takes every feature in the table except the primary keys. The DataFrame you pass in must contain
every lookup key and the label. `create_training_set` builds the set with a **left join**, matching
the `lookup_key` columns to the primary keys in the order the keys were defined.

Three details come up in questions:

- Two tables with a feature of the same name: rename one with `output_name` in its `FeatureLookup`.
- An unsupervised model: set `label=None`.
- Extra data that is not in any feature table: include it as columns of the DataFrame passed to
  `create_training_set`. The model then expects those columns when it scores.

### Logging the model with its features

To let the model look up its own features later, two rules hold. **Log it with
`FeatureEngineeringClient.log_model`, and train it on the DataFrame that `load_df` returned.**

```python
fe.log_model(
    model=model,
    artifact_path="recommendation_model",
    flavor=mlflow.sklearn,
    training_set=training_set,
    registered_model_name="ml.recommender.recommendation_model",
)
```

If you change the `load_df` DataFrame before training, the change is not applied at inference, and
the model performs worse. The model type must also have a matching MLflow `python_flavor`, such as
scikit-learn, PyTorch, SparkML, LightGBM, XGBoost or a custom `pyfunc` model.

```mermaid
flowchart TD
    A["FeatureLookup<br/>per feature table"] --> B["create_training_set<br/>left join on keys"]
    B --> C["load_df, then train"]
    C --> D["fe.log_model<br/>with training_set"]
    D --> E["score_batch with<br/>primary keys only"]
```

### Scoring

**A model logged this way remembers which features it uses.** At inference the caller provides only
the primary keys, and the model retrieves the rest. In batch inference the values come from the
offline store and are joined to the new data before scoring. In real-time inference they come from
the online store.

```python
predictions = fe.score_batch(
    model_uri="models:/ml.recommender.recommendation_model@Champion",
    df=batch_df,                      # customer_id, product_id
)
```

`score_batch` returns your input DataFrame with the looked-up feature columns and a `prediction`
column added. A missing feature value comes back as `NaN`. To score with your own value for a
feature, include that column in the DataFrame. The API then looks up only the features you did not
supply. If the model was trained with an extra column from outside Feature Store, the scoring
DataFrame must include that column too.

Feature store models also work with the MLflow `pyfunc` interface, so MLflow can run batch inference
with feature tables. A model served with Model Serving looks up its features from an online store
automatically. To override a value, include it in the request payload.

> **Trap.** A model logged with plain `mlflow.sklearn.log_model` loses the feature lookup. If an option
> logs that way and then calls `score_batch` with primary keys alone, the lookup will not work.

<details>
<summary><b>Self-check — training and scoring</b></summary>

1. What does `feature_names=None` select in a `FeatureLookup`?
2. Which join does `create_training_set` perform?
3. A data scientist scales the `load_df` output before fitting, then logs with `fe.log_model`. What
   happens at inference?
4. A batch DataFrame passed to `score_batch` already contains one of the model's features. What does
   the API do with it?

Answers: (1) Every feature in the table except the primary keys. (2) A left join on the lookup keys.
(3) The scaling is not applied at inference, so the model performs worse. (4) It uses the supplied
column and looks up only the other features.
</details>

---

## Offline and online feature tables

The differences between online and offline feature tables come down to latency and to who reads
them.

| | Offline store | Online store |
|---|---|---|
| What it is | Feature tables materialised as Delta tables | Databricks Online Feature Store, powered by Lakebase |
| Used for | Feature discovery, model training, batch inference | Low-latency real-time serving |
| Read by | `create_training_set`, `score_batch` | Feature Serving endpoints, Model Serving lookup |

**An Online Feature Store gives low-latency access to feature data at high scale while staying
consistent with the offline feature tables.** Its main uses are serving features to real-time
applications such as recommendations and fraud detection through Feature Serving endpoints, and
automatic feature lookup for models on model serving endpoints. Creating one provisions managed,
highly available infrastructure, so delete stores you are not using for development and testing.

You get a feature table into an online store with `publish_table`. It creates the online table if it
does not exist, syncs the feature data from the offline table, and sets up the infrastructure that
keeps the two in sync. How it stays in sync is the publish mode.

| Mode | What it does |
|---|---|
| `TRIGGERED` (default) | Incremental updates from the offline table, on demand or on a schedule |
| `CONTINUOUS` | A streaming pipeline updates the online store as soon as new data is written |
| `SNAPSHOT` | A one-time sync that copies all the data |

`TRIGGERED` and `CONTINUOUS` both need Change Data Feed (CDF) enabled on the offline table.

> **Trap.** The default is `TRIGGERED`, not `CONTINUOUS`. A question that says "the online store must
> update the moment new data lands" wants `CONTINUOUS`.

---

## Recording runs in MLflow

MLflow tracking organises work into three things. A **run** is a single execution of model code. An
**experiment** is a collection of related runs. A **model** is a collection of artifacts that
represent a trained model. On Databricks, a hosted tracking server stores experiment data in your
workspace with no setup.

Experiments come in two types. A **workspace experiment** is not tied to any notebook, and any
notebook can log to it by identifier (ID) or name. A **notebook experiment** belongs to one notebook. If no
experiment is active, runs go to the notebook experiment, which Databricks creates automatically. To
log to a workspace experiment, call `mlflow.set_experiment` first.

### Logging by hand

| To record | Use |
|---|---|
| Hyperparameters and configuration | `mlflow.log_param`, `mlflow.log_params` |
| Performance metrics | `mlflow.log_metric`, `mlflow.log_metrics` |
| Metadata labels | `mlflow.set_tag`, `mlflow.set_tags` |
| A file or a directory | `mlflow.log_artifact`, `mlflow.log_artifacts` |
| A model | the flavor's `log_model`, such as `mlflow.sklearn.log_model` |

```python
import mlflow

with mlflow.start_run(run_name="rf_depth_8"):
    mlflow.log_param("max_depth", 8)
    model = train(X_train, y_train)
    for epoch, loss in enumerate(history):
        mlflow.log_metric("val_loss", loss, step=epoch)
    mlflow.log_artifact("confusion_matrix.png")
    mlflow.sklearn.log_model(model, "model", input_example=X_train[:5])
```

`mlflow.start_run` makes a run active. Used in a `with` block, the run ends automatically.
Otherwise you must call `mlflow.end_run()`. If no run is active, `log_param`, `log_metric`,
`log_artifact` and `set_tag` start one for you.

`log_metric` takes a `step`, so repeated calls record a metric's history, such as a loss per epoch.
`log_artifact` logs any local file or directory. A model is not an artifact you upload by hand: you
log it with the flavor's `log_model`, which in MLflow 3 creates a LoggedModel with its own ID. To
record which table a model was trained on, `mlflow.log_input` saves the input table information with
the run, and that becomes the model's lineage in Unity Catalog.

### Autologging

**Databricks Autologging captures parameters, metrics, files and lineage automatically when you
train with a supported library.** Each training session is recorded as an MLflow run.
Its purpose is to simplify the capture of performance metrics and hyperparameters: you write no
logging calls at all. When an
interactive Python notebook is attached to a cluster, Databricks calls `mlflow.autolog()` for you.
Supported frameworks include scikit-learn, Apache Spark MLlib, TensorFlow, Keras, PyTorch Lightning,
XGBoost and LightGBM.

The defaults are worth knowing, because questions turn on them.

```python
mlflow.autolog(log_input_examples=False, log_model_signatures=True,
               log_models=True, disable=False, exclusive=False)
```

Models and their signatures are logged; input examples are not. Four situations change the picture:

- **Serverless compute:** autologging is not enabled automatically. Call `mlflow.autolog()` yourself.
- **Runs you start with `mlflow.start_run()`:** Databricks Autologging is not applied. Call
  `mlflow.autolog()` to save autologged content into that run.
- **Extra content:** call `mlflow.autolog(exclusive=False)`, start a run, and add your own
  `log_param` and `log_metric` calls around the training.
- **Workers:** autologging runs only on the driver node. To autolog from workers, call
  `mlflow.autolog()` in the code each worker runs.

To switch it off in a notebook, call `mlflow.autolog(disable=True)`. Admins can disable it for the
whole workspace; clusters must restart for that to take effect.

---

## Finding and comparing the best run

### Best run with the MLflow Client API

There are two `search_runs` calls, and they return different things. **`mlflow.search_runs` returns
a pandas DataFrame. `MlflowClient().search_runs` returns Run objects.**

```python
from mlflow import MlflowClient

best = MlflowClient().search_runs(
    experiment_ids=[experiment_id],
    filter_string="metrics.val_auc > 0.8 AND params.model = 'xgboost'",
    order_by=["metrics.val_auc DESC"],
    max_results=1,
)[0]
print(best.info.run_id, best.data.metrics["val_auc"])
```

**`order_by` sorts ascending unless you say `DESC`.** That decides most best-run questions:

| Goal | `order_by` |
|---|---|
| Highest accuracy, area under the curve (AUC) or F1 first | `["metrics.accuracy DESC"]` |
| Lowest error, such as root mean squared error (RMSE), first | `["metrics.rmse"]` or `["metrics.rmse ASC"]` |
| Newest first (the default with no `order_by`) | `start_time DESC`, then `run_id ASC` |

Add `max_results=1` to get only the top run. Without an `order_by`, `max_results=1` simply gives you
the most recent run.

Filter strings have their own rules. **The `OR` keyword is not supported.** Params are stored as
strings, so compare them as strings with quoted values; metrics are numbers and take numeric
comparisons. Tags use the form `tags.env = "prod"`, with the value in quotes. `mlflow.search_runs` takes experiment IDs
or experiment names, but not both in one call. To search everything, pass
`search_all_experiments=True` and leave out the IDs. When you already know the run ID,
`MlflowClient().get_run(run_id)` fetches that single run.

### What the MLflow UI shows

To see every experiment you can access, click **Experiments** under **AI/ML** in the sidebar. You
can also open a run from the **Experiment Runs** sidebar of the notebook that created it.

The run page shows the run ID, the parameters, the metrics, and details such as a link to the source
notebook. Saved files are in the **Artifacts** tab. If the run logged a model, that tab also shows code
snippets for loading it and predicting on Spark and pandas DataFrames. From a run you can open the
exact notebook version that created it.

The runs table on the experiment page filters with the same expressions as the API, for example
`metrics.r2 > 0.3` or `params.elasticNetParam = 0.5 AND metrics.avg_areaUnderROC > 0.3`. Metric
filters compare against the last logged value by default; `MIN` and `MAX` compare against the
lowest or highest. You can also filter by state, creation time and dataset. Deleted runs are kept
for 30 days and appear when you choose **Deleted** in the **State** filter. You can download the
runs shown, up to 100, as a CSV file.

### Comparing two runs

To compare the performance of two MLflow runs before choosing one for production, select two or
more runs on the experiment page and click **Compare**. Runs from several experiments
can be compared as well. The comparison page puts their parameters and metrics side by side, can
chart the results, and can hide the values that are identical across all the selected runs, which
leaves only what differs. The same metadata is also in system tables, for analysis with Databricks
SQL.

When two runs with the same settings disagree slightly, that is not necessarily a bug. Many
algorithms have random elements such as sampling or random initial conditions, so results can vary
between runs that started with the same conditions. Seeds fix some of that variation.

> **Trap.** `order_by=["metrics.accuracy"]` puts the worst model first. Accuracy-style metrics need
> `DESC`; error metrics do not.

<details>
<summary><b>Self-check — runs and the UI</b></summary>

1. Which call returns a pandas DataFrame: `mlflow.search_runs` or `MlflowClient().search_runs`?
2. Write the `order_by` that puts the lowest log loss first.
3. Why does `filter_string="params.max_depth > 5"` misbehave?
4. A run was deleted yesterday. Can it still be seen, and how?

Answers: (1) `mlflow.search_runs`. (2) `["metrics.log_loss"]`, or with `ASC`; ascending is the
default. (3) Params are stored as strings, so numeric comparison does not apply. (4) Yes; deleted
runs are kept for 30 days and show under the **Deleted** state filter.
</details>

---

## Registering models in Unity Catalog

**Models in Unity Catalog bring Unity Catalog's benefits to ML models: centralised access control,
auditing, lineage, and model discovery across workspaces.** Databricks recommends it for governing
and deploying models. With the right privileges, any workspace attached to the same metastore can
use the model, so a dev workspace can compare a new model with the production baseline.

| | Unity Catalog registry | Workspace Model Registry |
|---|---|---|
| Model name | `catalog.schema.model` | A name inside one workspace |
| Environment and deployment | Catalogs for environment, aliases for deployment status | Stages such as Staging, Production, Archived |
| Lineage | Saved automatically, shown in the Lineage tab | Run that produced the model |
| Automation hooks | Webhooks not supported | Webhooks and email notifications |
| Status | Recommended | Legacy |

### Registering with the MLflow Client API

In MLflow 3 the default registry URI is `databricks-uc`, so models go to Unity Catalog. In older
setups whose default catalog is not in Unity Catalog, you point the client there yourself:

```python
import mlflow
mlflow.set_registry_uri("databricks-uc")

result = mlflow.register_model(
    model_uri=f"runs:/{run_id}/model",
    name="prod.ml_team.churn_model",
)
print(result.version)
```

`mlflow.register_model` creates a new model version from a model URI. A `runs:/{run_id}/model` URI
records the run ID with the version. You can also register in the same call that logs the model, by
passing `registered_model_name`, again with the full three-level name. In the UI, **Register model**
on the run page does the same.

Unity Catalog adds four requirements:

- **The three-level name**, `catalog.schema.model`.
- **A model signature** on every new version. Autologging logs one for many frameworks, and an
  `input_example` in `log_model` lets MLflow infer it.
- **Privileges:** `CREATE MODEL` and `USE SCHEMA` on the schema, and `USE CATALOG` on the catalog.
- **Dedicated access mode** on the compute that runs the ML workload.

Registered models are a subtype of the `FUNCTION` securable, so access is granted with
`GRANT ... ON FUNCTION`. The catalog a version sits in reflects its environment and governance
rules, not its deployment status. Registering into `prod` does not make a version serve traffic;
an alias does.

> **Trap.** `set_registry_uri("databricks")` targets the legacy Workspace Model Registry.
> Unity Catalog is `databricks-uc`.

<details>
<summary><b>Self-check — registering</b></summary>

1. Registration to Unity Catalog fails with a missing-signature error. Name two fixes.
2. A team's CI used registry webhooks. What happens to that after they move to Unity Catalog?
3. Which privileges create a new registered model?
4. Name two benefits of the Unity Catalog registry over the workspace registry.

Answers: (1) Log with autologging, or pass an `input_example` to `log_model` so the signature is
inferred. (2) Webhooks are not supported for models in Unity Catalog, so it needs another trigger.
(3) `CREATE MODEL` and `USE SCHEMA` on the schema, and `USE CATALOG` on the catalog. (4) Any two of
centralised access control, auditing, automatic lineage and cross-workspace discovery.
</details>

---

## Tags, aliases and promotion

Tags and aliases look similar and do different jobs.

| | Tag | Alias |
|---|---|---|
| What it is | A key-value label | A mutable named pointer |
| Attached to | A registered model or a model version | Exactly one model version |
| Used for | Categorising by function or status | Marking deployment status, and loading by name |
| Example | `validation_status: approved` | `Champion`, `Challenger` |

### Setting and removing tags

```python
from mlflow import MlflowClient
client = MlflowClient()

client.set_registered_model_tag("prod.ml_team.churn_model", "task", "classification")
client.set_model_version_tag("prod.ml_team.churn_model", "3", "validation_status", "approved")

client.delete_model_version_tag("prod.ml_team.churn_model", "3", "validation_status")
client.delete_registered_model_tag("prod.ml_team.churn_model", "task")
```

The model-level call tags the whole registered model; the version-level call takes a version number.
Removing a tag is its own call, not an empty value. Setting tags needs ownership of the model or the
`APPLY TAG` privilege, plus `USE SCHEMA` and `USE CATALOG`. For models in Unity Catalog,
`search_model_versions` and `search_registered_models` do not support tag-based filters.

### Challenger to champion

**Stages are not supported for models in Unity Catalog.** Databricks recommends expressing the
environment with the catalog and promoting with aliases. The old stage API is deprecated.

```python
client.set_registered_model_alias("prod.ml_team.churn_model", "Challenger", 4)
# after the challenger wins its comparison
client.set_registered_model_alias("prod.ml_team.churn_model", "Champion", 4)

champion = mlflow.pyfunc.load_model("models:/prod.ml_team.churn_model@Champion")
```

**Calling `set_registered_model_alias` with an alias that already exists moves it to the new
version.** That is the whole promotion. `get_model_version_by_alias` tells you which version an alias
points to, and `delete_registered_model_alias` removes one. In Catalog Explorer you hover over a
version row, click **Add alias**, and save.

Loading by alias is what makes this useful. A batch job that loads `@Champion` picks up the new
version on its next run, with no change to the job. That decouples deployment from the inference
workload. Aliases shaped like `v` plus a number, such as `v3`, are reserved and cannot be set. Setting or
deleting an alias needs ownership of the registered model plus `USE SCHEMA` and `USE CATALOG`.

> **Trap.** `transition_model_version_stage(..., "Production")` is never the answer for a model in
> Unity Catalog. Look for the alias call.

<details>
<summary><b>Self-check — tags and aliases</b></summary>

1. Version 7 beat the current champion. What single call promotes it?
2. A nightly batch job loads `models:/prod.fraud.model@Champion`. What changes in the job after the
   promotion?
3. Which call labels only version 5 as `approved`?
4. Can you create an alias called `v2`?

Answers: (1) `set_registered_model_alias(name, "Champion", 7)`. (2) Nothing; it loads the new
version on its next run. (3) `set_model_version_tag(name, "5", "validation_status", "approved")`.
(4) No; aliases shaped like `v` plus a number are reserved.
</details>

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

- **Deploy code is the default.** Deploy models when training is very expensive or hard to reproduce.
- **Dedicated access mode** for Databricks Runtime ML with Unity Catalog data.
- **Photon does not speed up XGBoost, PyTorch or TensorFlow.**
- **Any Delta table with a primary key** in Unity Catalog can be a feature table; only its owner can
  add the key.
- **Merge keeps rows** whose keys are missing from the new DataFrame.
- **`fe.log_model` and `load_df` together** make automatic feature lookup work.
- **Batch reads offline, real time reads online.** `TRIGGERED` is the default publish mode.
- **Ascending by default.** Accuracy needs `DESC`; error metrics do not.
- **`mlflow.search_runs` is a DataFrame**; the client method returns Run objects.
- **Autologging needs a manual call on serverless** and for runs you start yourself.
- **Unity Catalog needs three-level names and a signature.**
- **Aliases, not stages.** Reassigning `Champion` is the promotion.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 Databricks Machine Learning Associate Practice Tests on Udemy](https://www.udemy.com/course/dcl-databricks-cert-machine-learning-associate-practice-tests/?referralCode=FCED0F167E80B3D64AA4) · [🎬 Databricks Machine Learning Associate video course on Udemy](https://www.udemy.com/course/dcl-databricks-machine-learning-associate-exam-prep/?referralCode=CB6DC9135A7FCDFD8981) · [← Databricks Machine Learning Associate exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
