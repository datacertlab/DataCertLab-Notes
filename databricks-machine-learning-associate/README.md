# Databricks Certified Machine Learning Associate — exam overview

This page is the map. It tells you what the exam is made of, what its questions look like, how
to spend the 90 minutes, and where material you find elsewhere will mislead you.

That last part matters right now. **A new version of the exam went live on 9 December 2026.**
It drops AutoML and Hyperopt, and adds Optuna, SHAP, drift detection, and judging whether a
problem needs machine learning at all. Most courses, blog posts and question banks still teach
the version before it. This course is built for the new outline, and the sections below tell you
exactly what moved.

---

A note on how to read it. Facts about the exam come from Databricks, and each section links its
source. Advice about how to prepare, how to pace yourself and what the sample questions show is
this course's own analysis, and the page says so where it gives it. In this course the exam is
abbreviated MLA; that is our label, because Databricks publishes no exam code.

---

## The exam at a glance

These figures come from the
[exam guide](https://www.databricks.com/sites/default/files/2026-11/Databricks-Certified-Machine-Learning-Associate-Transition-Exam-Guide-Dec-9-2026.pdf),
titled *Transition Exam Guide - Dec 9 2026*, which prints the outgoing and the new exam side by
side. Every figure here is from its new-exam column.

| Fact | Value |
|---|---|
| Scored questions | 45, multiple choice and multiple selection |
| Unscored questions | Up to 10 more, not identified on the exam |
| Time limit | 90 minutes, which already allows for the unscored questions |
| Registration fee | USD 200, plus local tax |
| Delivery | Online proctored or at a test centre |
| Test aids | None permitted |
| Languages | English for now; the guide says other languages will follow |
| Code on the exam | Python for all machine learning code; SQL may appear for data manipulation |
| Prerequisite | None, though six months of hands-on Databricks experience is highly recommended |
| Validity | Two years, then you take the current live exam again |

So a sitting shows you somewhere between 45 and 55 questions, and only 45 of them count. You
cannot tell which ones are unscored, so treat every question as if it counts.

**The certification page has not caught up.** On 12 December 2026 the
[certification page](https://www.databricks.com/learn/certification/machine-learning-associate)
still said 48 scored questions, still described AutoML, and still listed Japanese, Portuguese and
Korean. Those are the outgoing exam's facts. The guide is the newer document, and the figures
above are from it.

### The passing score is not published, and you will be told otherwise

Databricks does not publish passing scores for any certification. Its
[certification FAQ](https://www.databricks.com/learn/certification/faq) says the scores are set
by statistical analysis, change as exams are updated with new questions, and so are not
published.

Two corrections follow from that, and both are worth carrying:

- **70% is not an official figure.** It is repeated across third-party sites and has no
  published source behind it.
- **80% is a real Databricks number for a different thing.** The same FAQ gives it as the
  minimum for *Badges*, which are separate assessments. It is not the certification pass mark.

The scoring model is likewise unstated. Databricks does not say whether there is a per-section
minimum, whether a multiple-selection question earns partial credit, or how a blank is treated.
Prepare as though every section counts and as though a multiple-selection question needs every
correct option, because nothing published says otherwise.

If you do not pass, the FAQ says you can register again after 14 days, as often as you like, at
the full price each time.

<!-- dcl:links:details — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

> 🎯 **Ready to test yourself?** The **[DataCertLab Databricks Machine Learning Associate Practice Tests on Udemy](https://www.udemy.com/course/dcl-databricks-cert-machine-learning-associate-practice-tests/?referralCode=FCED0F167E80B3D64AA4)** are built from the same exam blueprint as these notes, with a full explanation for every question.
>
> 🎬 **Prefer to watch?** The **[DataCertLab Databricks Machine Learning Associate video course on Udemy](https://www.udemy.com/course/dcl-databricks-machine-learning-associate-exam-prep/?referralCode=CB6DC9135A7FCDFD8981)** teaches the same exam in short lectures, with quizzes and 2 practice tests.

<!-- /dcl:links:details -->

---

## What the exam covers

Four sections, with the weights the guide publishes. The last column is this course's summary of
what each section's objectives ask you to do; the guide's own objective list is the authority.

| Section | Weight | What it actually rewards |
|---|---|---|
| Databricks Machine Learning | 36% | Feature tables in Unity Catalog, MLflow runs and the Client API, registering models in Unity Catalog, and promoting them with aliases |
| Data Processing | 20% | Summary statistics, outliers, imputation, one-hot encoding and log transforms on a Spark DataFrame |
| Model Development | 31% | Choosing an algorithm and a metric, tuning with grid, random, Bayesian search and Optuna, cross-validation, bias and variance, and explaining a model with SHAP |
| Model Deployment and Monitoring | 13% | Batch, real-time and streaming inference, serving endpoints, drift detection, and deploying code against deploying a model |

Databricks Machine Learning is the largest section, at 36%. Add Model Development at 31% and
those two are two thirds of the exam. If your time is short, that is where it goes.

Section names are spelled as Databricks spells them.

---

## What changed on 9 December 2026

The guide's *Updates* table dates the previous exam to 1 March 2025 and the new exam's cutover to
9 December 2026. The old exam ran through 8 December. The guide itself was updated on
10 November 2026.

**The frame shrank a little.** 45 scored questions instead of 48, in the same 90 minutes, at the
same fee. The weights moved slightly: Databricks Machine Learning from 38% to 36%, Data Processing
from 19% to 20%, Model Development unchanged at 31%, and the last section from 12% to 13%. That
last section was renamed from *Model Deployment* to *Model Deployment and Monitoring*.

**Most of the outline is unchanged.** 44 of the 55 objectives are word for word what they were.
That is good news if you have studied the old exam: most of it carries over. It also means the
questions that separate candidates sit in the new objectives, which is where older material is
silent.

**Ten objectives are new or substantially new:**

| New topic | Section |
|---|---|
| Compare the performance of two MLflow runs to select a model for production | Databricks Machine Learning |
| Use Autologging to capture performance metrics and hyperparameters | Databricks Machine Learning |
| Use Optuna to perform distributed hyperparameter tuning | Model Development |
| Assess whether a machine learning approach fits a business problem, on data availability, baseline performance and ROI | Model Development |
| Compare deep learning with traditional machine learning on compute, training time and data needs | Model Development |
| Use SHAP values to explain individual predictions and find the most influential features | Model Development |
| Use feature importance scores to select features and reduce model complexity | Model Development |
| Detect drift types using Databricks Data profiling | Model Deployment and Monitoring |
| Create a custom metric for a given modelling need | Model Deployment and Monitoring |
| Choose between deploying code and deploying a model, by model size, training cost and organisational complexity | Model Deployment and Monitoring |

**One objective was renamed.** Streaming inference is now performed "with Lakeflow pipelines",
where the old outline said "with Delta Live Tables". It is the same product under its current name.

**Three objectives left the outline.** Two were about AutoML: how it helps with model and feature
selection, and the advantages it brings to model development. The third was using Hyperopt's
`fmin` to tune hyperparameters. Optuna took Hyperopt's place.

**"Gone from the outline" means "do not study it for this exam".** Databricks' own documentation
agrees with the change. The
[hyperparameter tuning page](https://docs.databricks.com/aws/en/machine-learning/automl-hyperparam-tuning/)
says the open-source Hyperopt is no longer maintained, is not included in Databricks Runtime for
Machine Learning after 16.4 LTS ML, and recommends Optuna or Ray Tune instead. The
[AutoML page](https://docs.databricks.com/aws/en/machine-learning/automl/) says AutoML is not a
built-in library in Databricks Runtime 18.0 ML or above. If a practice question asks you about
AutoML or `fmin`, it was written for the old exam.

### The names, and which one the exam uses

Older material uses names that Databricks has since replaced. You will meet both vocabularies, so
learn both. The guide and the current documentation use the right-hand column.

| Older material says | The guide and current documentation say | What to know |
|---|---|---|
| Workspace Model Registry | Models in Unity Catalog, the Unity Catalog registry | The [model lifecycle page](https://docs.databricks.com/aws/en/machine-learning/manage-model-lifecycle/) calls the workspace registry legacy, and the guide asks why Unity Catalog is the better registry |
| Model stages: Staging, Production, Archived | Aliases, such as *champion* and *challenger* | The same page says stages are not supported for models in Unity Catalog and recommends aliases to promote models |
| Workspace Feature Store | Feature Engineering in Unity Catalog | The [feature store page](https://docs.databricks.com/aws/en/machine-learning/feature-store/) marks the Workspace Feature Store deprecated |
| Online tables | Online Feature Stores | The [online feature store page](https://docs.databricks.com/aws/en/machine-learning/feature-store/online-feature-store) describes Online Feature Stores powered by Databricks Lakebase |
| Delta Live Tables | Lakeflow pipelines | The [pipelines page](https://docs.databricks.com/aws/en/ldp/) is now titled *Spark Declarative Pipelines on Lakeflow* |
| Hyperopt, `fmin` | Optuna | Hyperopt left both the outline and the current ML runtime |

**How to answer, given all that.** The exam is written to the new guide, and the guide uses the
current names. Its sample questions go further: two of them use the older practice as the wrong
answer. One offers moving a model to the "Production" stage where the correct answer sets an
alias; another offers the old feature store client where the correct answer uses the current one.
So when an option names a stage, the workspace registry or the old feature store client, read it
as a likely distractor, not as an equally good answer.

---

## What the questions actually look like

The guide publishes ten sample questions, one per objective it illustrates. Six of them did not
appear in the March 2025 guide, and one, on Optuna, is new in this edition. They are the only
official questions for this version.

Everything in this section is this course's description of those ten samples. It describes them;
it does not predict the live exam. Ten questions is a small set, so treat each pattern as a habit
worth preparing for, not a rule.

**Every sample is a scenario.** All ten set a situation before they ask anything, and seven begin
"A data scientist ...". There is no bare definition question.

**Four options, one correct answer, in every sample.** The guide names two formats: multiple
choice, with one correct answer, and multiple selection, with more than one. None of the ten
samples is multiple selection, but the guide says the exam uses both, so expect a few. On other
Databricks exams the number to choose is written into the question itself, as in "Which TWO
actions should they take?", rather than in a tag at the end. Read the question's opening words for
the number.

**Expect to read code, often inside an answer.** Six of the ten samples name a function or method
in code form, and one has four lines of Python as its four options, each a different Optuna
`trial.suggest_` call. The others put the call inside a sentence:
`MlflowClient().set_registered_model_alias()`, `search_runs` with an `order_by` argument,
`create_table` on the feature engineering client. Several wrong answers in the samples are a
retired method, or the right method called with the wrong argument. Knowing the current API by
name is worth real marks.

**Wrong answers are often real practices aimed at the wrong problem.** Normalising features does
not fix class imbalance. Collecting more data on the majority class makes it worse. Real-time
serving is the wrong tool for a nightly batch. Ask whether each option fixes **this** stem's
problem, not whether it is a sensible thing to do somewhere.

**Watch for a wrong reason attached to a real technique.** One sample's wrong options read "Use
`.mean()`, which is the most appropriate imputation on continuous columns." The method is real; the
claim after the comma is what makes it wrong. Read every option to the end.

**The deciding constraint is in lower case, in the situation.** No sample capitalises MOST, LEAST,
BEST or NOT. The priority sits in a plain phrase: "with the least amount of effort but with
correct results", "following the recommended approach", "There is no requirement for low-latency,
per-request predictions". Find that phrase before you read the options.

**Some questions are arithmetic.** One sample gives a grid of three hyperparameters with 3, 2 and 3
values under 5-fold cross-validation and asks how many models are trained. The answer is 90: 18
combinations, each trained once per fold. That sample is also the only one with "None of the
above" as an option, and it is a wrong one.

**Every stem is about 30 to 85 words.** The ten samples run 33 to 83 words, with a middle value of
about 46. The Optuna code question is the longest.

---

## Timing and pacing

You get 90 minutes for 45 scored questions plus up to 10 unscored ones. That is two minutes a
question at best, and about 98 seconds if your sitting carries all ten unscored items. Plan on a
little under two minutes.

The stems are short enough that pacing is about decisions, not reading. The risks are an
arithmetic question you rush and get wrong, and a code question where four calls look alike. The
pass structure below is this course's recommendation, not a Databricks rule.

1. **First pass, about 60 minutes.** Answer everything you know. Flag anything that needs more
   than about two minutes, pick your best guess, and move on.
2. **Second pass, about 20 minutes.** Return to the flagged questions, and redo any arithmetic
   step by step rather than trusting the first answer you reached.
3. **Last ten minutes.** Confirm every question has an answer, and that every multiple-selection
   question has as many answers as it asks for.

Answer every question. This is practical advice, not a scoring fact: Databricks publishes nothing
about how a blank is treated or whether a wrong answer is penalised. Nothing on record makes an
attempted answer worse than a blank.

---

## How to study for this exam

The whole route first. The step most people skip is the loop at the bottom: a weak mock sends you
back to **specific objectives**, not straight into another mock.

```mermaid
flowchart TD
    A["Read this<br/>overview"] --> B["Study one<br/>section"]
    B --> C["Do its hands-on<br/>exercises"]
    C --> D{"All four<br/>done?"}
    D -->|"No"| B
    D -->|"Yes"| E["Sit a<br/>full mock"]
    E --> F["List the objective<br/>behind each miss"]
    F --> G{"Scored 32,<br/>nothing shaky?"}
    G -->|"No"| H["Restudy those<br/>objectives"]
    H --> E
    G -->|"Yes"| J["Book the exam"]
```

**Work through the sections in the guide's order, not by weight.** Databricks Machine Learning
comes first and is also the largest. It sets up the feature tables, MLflow runs and registry that
the later sections build on.

**Weight your depth, not your order.** Databricks Machine Learning and Model Development together
carry two thirds of the marks. Model Deployment and Monitoring is the smallest section, but half
its objectives are new, so older material will not have prepared you for it.

**Spend real time on the new topics.** Optuna, Autologging, comparing two runs, SHAP, feature
importance, deep learning against traditional ML, whether ML fits a problem at all, drift with
Databricks Data profiling, custom metrics, and deploying code against deploying a model are where
older material is silent.

**Learn the current API by name.** For each task the guide names, know the call that does it
today: `create_table` and `write_table` on the feature engineering client,
`set_registered_model_alias`, `search_runs`, `mlflow.autolog()`, `trial.suggest_categorical`.
Several sample distractors are the older call for the same job.

**Know the arithmetic cold.** Grid size times folds, and what a log-transformed target means for
its metrics. These are quick marks if you have practised them, and slow wrong ones if you have not.

**Learn the trade-offs, not the feature list.** Most samples ask you to weigh two things: batch
against real-time, mean against median, more complexity against more regularisation, a model you
can explain against one that scores slightly better. For each technique you study, know when it is
the wrong choice as well as when it is right.

**Read the objectives as written.** The guide's outline is the syllabus, and it is specific. Where
an objective names a method, a metric or a product, learn that thing.

### The hands-on checklist

Each task below answers a family of questions, and the section it serves is in the last column.

| Do this | What it settles | Section |
|---|---|---|
| Create a feature table in Unity Catalog with the feature engineering client, write to it, then train with a feature lookup | The create, write, train and score path, and what Unity Catalog adds | Databricks Machine Learning |
| Train a model with `mlflow.autolog()` on, then log a metric and an artifact by hand in a second run | What autologging captures, and what you must log yourself | Databricks Machine Learning |
| Find the best run with `search_runs` and `order_by`, then compare two runs in the MLflow UI | The Client API and what the UI shows | Databricks Machine Learning |
| Register the model in Unity Catalog, set a *champion* alias, register a second version and move the alias | Promotion and rollback without stages | Databricks Machine Learning |
| Run `.summary()` on a Spark DataFrame, remove outliers by IQR, and impute one column three ways | Which statistic each method uses, and when each is right | Data Processing |
| One-hot encode a categorical column and log-transform a skewed one | When encoding helps, and what a log transform does to a metric | Data Processing |
| Grid search with cross-validation on a small grid, and count the models trained | The arithmetic, by experiment rather than by formula | Model Development |
| Run an Optuna study with `suggest_categorical` and `suggest_float`, logged to MLflow | Distributed tuning and model selection in one study | Model Development |
| Plot SHAP values for one prediction and feature importances for the model | Explaining one prediction against selecting features | Model Development |
| Score a table in batch with pandas, then query a small serving endpoint | Batch against real-time inference | Model Deployment and Monitoring |
| Create a data profile on a table of predictions and read its drift metrics | What drift data profiling reports | Model Deployment and Monitoring |

#### What Free Edition cannot give you

Databricks Free Edition is free and covers most of that list. Know its edges before you plan
around it. On 12 December 2026 the
[Free Edition limitations page](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations)
said this, and limits like these change, so check the page before you plan:

- **Serverless compute only.** Custom compute configurations are not supported, so you cannot
  start a cluster on Databricks Runtime for Machine Learning. Learn what the ML runtime gives you
  from its documentation.
- **Model serving is restricted.** There are limits on active endpoints, no GPU serving
  endpoints, and no custom models on GPU or batch inference.
- **Online tables are not supported**, and you get one Lakebase project. That is enough to try an
  Online Feature Store, but not to compare several.
- **One active pipeline per pipeline type**, which is enough for the streaming inference exercise.

If you can borrow a full workspace for a few hours, spend it on a cluster running the ML runtime,
on a serving endpoint with two models and a traffic split, and on an Online Feature Store.

### Official resources

Deliberately short, all first-party. Most of it is free; the cost column says where that stops.

| Resource | Why it is worth your time | Cost |
|---|---|---|
| [Exam guide (transition, December 2026)](https://www.databricks.com/sites/default/files/2026-11/Databricks-Certified-Machine-Learning-Associate-Transition-Exam-Guide-Dec-9-2026.pdf) | The syllabus, both outlines side by side, and the ten samples with explanations | Free |
| [Certification page](https://www.databricks.com/learn/certification/machine-learning-associate) | Registration and the link to the current guide | Free |
| [AI Prep Guide](https://www.databricks.com/sites/default/files/2026-06/ai-prep-guide-any-databricks-certification.pdf) | Databricks' method for studying with an AI tool, including how to catch its outdated answers | Free |
| [Databricks Academy](https://www.databricks.com/learn/training/certification) | The courses the guide recommends | Self-paced free; instructor-led is paid |
| [Product documentation](https://docs.databricks.com/) | The product truth; check you are on your cloud's tab | Free |
| [Free Edition](https://www.databricks.com/learn/free-edition) | Where most of the checklist gets done | Free |
| [Certification FAQ](https://www.databricks.com/learn/certification/faq) | Scoring policy, retakes, and what is not published | Free |

The guide recommends *Machine Learning with Databricks* as an instructor-led course, and four
self-paced courses: *Data Preparation for Machine Learning*, *Machine Learning Model Development*,
*Machine Learning Model Deployment* and *Machine Learning Operations*.

Check the certification page for a newer guide about two weeks before you sit. The guide asks for
exactly that, and the certification page itself is still catching up with this version.

### Are you ready? This course's readiness measure, not a Databricks pass mark

**Read this first, because it decides how to use everything below.** Databricks does not publish
a pass mark, so no mock score predicts your result. Its own AI Prep Guide says practice mocks
*"aren't a calibrated readiness check; your real signal is full coverage of the exam guide
objectives plus hands-on confidence."*

So **a mock is a diagnostic, not a verdict.** Use it to find the objectives you cannot answer,
then go and learn those.

There is one number here, and only one.

**The threshold:** 32 correct out of 45 on a full-length mock, taken in 90 minutes with no notes.
That is this course's own readiness bar, the same 70% shown on our practice tests. It is not a
Databricks pass mark, and it is not the 70% myth corrected above; it is a threshold we chose, and
32 of 45 is what it works out to. Below it, keep studying. Above it, you are in reasonable shape,
and still not finished, because the real signal is objective coverage.

**Then read the mock by section, because the total hides where the marks went.** Our 45-question
mocks split by the published weights, rounded to whole questions. That split is how this course
builds its mocks; Databricks does not publish how many questions each section gets on the live
exam.

| Section | Questions in a 45-question mock |
|---|---|
| Databricks Machine Learning | 16 |
| Data Processing | 9 |
| Model Development | 14 |
| Model Deployment and Monitoring | 6 |

Two things fall out of that table. Losing half of Databricks Machine Learning costs you eight
marks, while missing every Model Deployment and Monitoring question costs six, so worry about a
weak section in proportion to its size. And because Databricks does not say whether a per-section
minimum applies, do not let any section sit near zero.

**Then turn each miss into an objective.** Find the objective each wrong answer tests in the
guide's outline and mark it. Objectives with two or more marks are your study list. Full coverage
of that list, plus the hands-on checklist, is the signal Databricks itself points to, and unlike a
score it is something you can finish.

**Retake the same mock only to check a fix.** A score that climbs because you remember the
questions is measuring memory, not readiness.

### The last 24 hours

Stop learning new material. Check the certification page once more for a newer guide. Reread the
section weights. Run through the names table until each old name brings the new one to mind.
Reread the list of new topics once, and do two grid-times-folds sums. Then rest: this is a short
exam of careful choices, and a clear head is worth more than one more page.

<!-- dcl:links:end — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

## 🎯 Practice for the Databricks Machine Learning Associate exam

The **DataCertLab Databricks Machine Learning Associate Practice Tests** are built from the same blueprint as these notes, and every question comes with a full explanation. Read a domain, test yourself on it, then go back to whatever your wrong answers point at.

👉 [Take the practice tests on Udemy](https://www.udemy.com/course/dcl-databricks-cert-machine-learning-associate-practice-tests/?referralCode=FCED0F167E80B3D64AA4)

🎬 [Watch the video course on Udemy](https://www.udemy.com/course/dcl-databricks-machine-learning-associate-exam-prep/?referralCode=CB6DC9135A7FCDFD8981)

> 💡 **Tip:** Open the link in a new tab to keep these notes open for reference.

Learn → Practice → Review → Improve

[All certifications](../README.md)

<!-- /dcl:links:end -->
