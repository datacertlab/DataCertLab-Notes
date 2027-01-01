# Domain 3 — Build business application logic and automation

This domain is 40–45 percent of the exam, the largest share of the three. It has three objectives: cloud flows, prompts and AI models, and the business logic that lives in Dataverse.

Questions describe a rule or a process and ask which tool should run it, or how to configure that tool. Others describe a flow, a prompt or a column that gives the wrong result, and ask for the cause or the fix.

---

## What this domain actually asks

**Decide where the logic lives.** A business rule works on the columns of one table. A calculated, rollup or formula column works out a value. A business process flow guides people. A cloud flow works across services. Many wrong answers put the right logic in the wrong place.

**Ask when the logic runs.** An event, a person or a clock starts a cloud flow. A form or the server runs a business rule. A scheduled job updates a rollup column. If a value is late or missing, timing is the first thing to check.

**Filter early.** Stop a flow at its trigger, limit rows in the query and limit pages in a document. Each of these beats retrieving everything and sorting it out later.

---

## Recommend cloud flow triggers

**Pick the trigger by asking what starts the work: an event, a person or a clock.**

| Flow type | What starts it | Example |
|---|---|---|
| Automated | An event | An email arrives |
| Instant | A person | A user selects a button in a canvas app |
| Scheduled | A clock | A report every Monday at 08:00 |

A flow needs a trigger and at least one action before you can save it.

A scheduled flow uses the **Recurrence** trigger. You set an interval and a frequency, so once a week is Interval 1 and Frequency Week. With the Week frequency, you also choose the days and hours.

### Polling and webhook triggers

Many event triggers poll: they check the service every few minutes, so a new item can take minutes to start a flow. Others are webhooks, which means that the service notifies the flow. The difference matters when a flow has been off for a while.

| Trigger | Events that occur while the flow is off |
|---|---|
| Polling | Processed when the flow is turned on again |
| Webhook | Not processed later |

To skip the waiting events of a polling trigger, delete the flow and create it again.

### Stop runs that you don't need

A **trigger condition** is checked before the run starts. If it isn't met, there's no run and nothing appears in the run history. A Condition action comes too late for this: the flow has already started, and its calls count toward your request limits.

- Start every trigger condition with `@`, such as `@equals(triggerBody()?['Status'], 'Approved')`.
- Several trigger conditions must all be met by default. Use `@or` to make them alternatives.

### The Dataverse trigger

The Microsoft Dataverse connector has one trigger for rows that are added, modified or deleted, and another for an action that is performed. You can also use Dataverse actions in a flow that starts with a different connector.

| Setting | What it decides |
|---|---|
| Change type | Which changes start the flow |
| Scope | Whose rows are monitored |
| Select columns | Which updated columns start the flow |
| Filter rows | What the row must contain after the change |
| Delay until | When the run starts |

**Scope** follows row ownership. User means rows that you own, and Business Unit means rows owned by anyone in your business unit. Organization covers the whole environment.

**Select columns** has three catches:

- It applies only to updates. Create and delete triggers apply to all columns.
- The flow runs if a listed column is part of the update, even when its value stays the same.
- Lookup columns aren't supported, so a change to one doesn't start the flow.

**Filter rows** is an OData expression, such as `statuscode eq 2`. OData is a standard way of writing queries. Each update is evaluated separately, so three updates to one row can cause three runs. Relating rows through a 1:N or N:N relationship doesn't start the trigger at all.

**Delay until** never expires, which makes it safe for long waits. **Run as** is set on each Dataverse action. It can use the row owner or the modifying user, who is the person whose change triggered the flow.

To run a flow from a stage of a business process flow, use the **When a row is selected** trigger. To start one from a canvas app, use **Power Apps (V2)**, which supports embedded connections and the user's own.

### Limit parallel runs

By default, a trigger starts as many runs as possible at the same time. Two runs can then read the same record before either updates it. Turn on **Concurrency control** with a degree of parallelism of 1 to process events one at a time.

You can't undo this setting. To remove it, you must create a new flow.

<details>
<summary><b>Self-check — Triggers</b></summary>

1. A flow should run only for approved invoices, and other invoices shouldn't use up requests. What do you configure?
2. A flow has a lookup column in Select columns and never starts when the lookup changes. Why?
3. A flow with a webhook trigger was off for a day. What happens to that day's events?

Answers: (1) a trigger condition, because a Condition action would still let the flow run; (2) lookup columns aren't supported there; (3) they aren't processed.
</details>

---

## Evaluate and recommend connectors

**Use a prebuilt connector if one exists, and build a custom one only if none does.** Connectors offer triggers and actions. Prebuilt connectors cover common business scenarios, and you use them without changes.

| Requirement | Recommend |
|---|---|
| The service has a prebuilt connector | That connector |
| The service has only a web API | A custom connector |
| The API is on your private network | A custom connector with the on-premises data gateway |

A **custom connector** is a wrapper around the service's Representational State Transfer (REST) API, the web interface that other programs call. Microsoft recommends Microsoft Entra ID for its authentication.

Two things can rule a connector out:

- **Licence.** A premium connector requires the caller to have a premium licence.
- **Data policy.** A data loss prevention (DLP) policy defines which connectors can access and share business data. Administrators control it, not makers.

A DLP violation means that the flow combines connectors from different policy groups. Policy changes take effect immediately. If several flows stop at the same moment, suspect a policy change before you look at each flow.

<details>
<summary><b>Self-check — Connectors</b></summary>

1. A supplier's system has a web API and no connector. What do you recommend?
2. Four flows that you haven't touched stopped at the same time. What's the likely cause?

Answers: (1) a custom connector; (2) a change to a data loss prevention policy.
</details>

---

## Manage approvals by using cloud flows

**The Start and wait for an approval action sends the request and pauses the flow until people answer.** The approval type decides whose answer completes it.

| Approval type | The flow continues when |
|---|---|
| Approve/Reject - First to respond | Any one approver answers |
| Approve/Reject - Everyone must approve | All approvers respond, or one rejects |
| Custom Responses - Wait for one response | Any one approver picks an option |
| Custom Responses - Wait for all responses | Every approver has picked an option |
| Sequential approval | Each approver has answered, in order |

With **Everyone must approve**, one rejection rejects the whole request. All approvers get the request at the same time. If the manager must answer before the director even sees it, use **Sequential approval**.

**Custom responses** replace Approve and Reject with your own options, such as "Need more information". Two limits apply:

- The actionable email in Outlook shows only the first five options.
- An approval that many users must all answer can fail, because the results become too large.

After the approval, add a Condition that checks the **Outcome**. A rejection doesn't stop the flow by itself.

To ask several teams at once, put the approvals in parallel branches so that one request doesn't block another.

### Who can respond, and where

Approvers can answer from email, the approvals centre in Power Automate or the mobile app. The approvals themselves are saved in Dataverse.

- If you assign an approval to a Microsoft 365 group, one member's answer is enough. Teams notifications go only to individual users.
- A guest needs a valid Power Automate licence to view or answer a request.
- A Teams card doesn't update if the approver answers by email instead.
- If the waiting flow fails, the request stays in the action centre.

<details>
<summary><b>Self-check — Approvals</b></summary>

1. Three managers must all agree, and one refusal should end the request. Which type do you use?
2. An approver should choose between Accept, Reject and Need more information. What do you use?
3. The flow sends "Approved" emails for rejected requests. What's missing?

Answers: (1) Approve/Reject - Everyone must approve; (2) custom responses; (3) a Condition that checks the Outcome.
</details>

---

## Configure cloud flow actions

**Let the data source do the filtering, and use data operations only for what's already in the flow.**

### Work with Dataverse rows

| Requirement | Action |
|---|---|
| Get one row whose ID you know | Get a row by ID |
| Get several rows | List rows |
| Change a row, or create it if the ID doesn't exist | Update a row |
| Make several changes that succeed or fail together | A changeset request |

**List rows** returns up to 5,000 rows unless you turn on pagination. Use **Filter rows** to limit the rows and **Select columns** to limit the columns. Use **Expand Query** to include columns from a related table without a second action.

To set a lookup column, enter the table's entity set name and the row ID, such as `contacts(ID)`. The name of the related row doesn't work.

A **changeset** rolls everything back if one operation fails. It can contain only Add a new row, Update a row and Delete a row.

### Work with arrays

An array is a list of items, such as the rows that List rows returned.

| Action | What it does to an array |
|---|---|
| Filter array | Keeps only the items that match |
| Select | Adds, removes or renames elements in each item |
| Join | Turns the array into one string with a separator |
| Create HTML table | Makes a table for an email |
| Create CSV table | Makes comma-separated text for a file |

Filter array changes the number of items and never their shape. Select does the opposite.

### Store values

**Compose** stores a value or expression once, so that you can reuse it. A **variable** can change during the run.

- Create a variable with **Initialize variable**, which sets its name, type and starting value. It works only at the top level of the flow, not inside a scope, condition or loop.
- A variable exists only in its own flow, and it keeps its value from one loop iteration to the next.
- **Append** adds a value to the end of a string or array. **Increment variable** works only with numbers.

### Expressions worth knowing

| Expression | What to remember |
|---|---|
| `formatDateTime` | `MM` is months, `mm` is minutes |
| `utcNow` | Always Coordinated Universal Time (UTC), so use `convertTimeZone` for local time |
| `addDays` | A negative number goes back in time |
| `coalesce` | Replaces null, not an empty string |
| `contains` | Case-sensitive, so use `toLower` on both values |
| `length` | Counts the items in an array |
| `first` | Returns null for an empty array |

In `triggerBody()?['email']`, the question mark returns null instead of an error when the property is missing.

You can't delete or move an action while a later step uses its outputs. Remove those outputs first. If an action handles a password, turn on **Secure Inputs** and **Secure Outputs** in its settings, which keeps the values out of the logs.

### Reuse steps with a child flow

A **child flow** holds steps that several flows need, and keeps a long flow manageable. It must meet four requirements:

1. It's in a solution.
2. It starts with **Manually trigger a flow**.
3. It uses embedded connections, because a parent flow can't pass its own.
4. It returns data with **Respond to a Power App or flow**, or with a Response action.

The parent uses **Run a Child Flow**, waits for it to finish and can then use its outputs.

<details>
<summary><b>Self-check — Actions</b></summary>

1. A flow gets every order and then filters them with Filter array. How do you make it more efficient?
2. An email shows a raw list of rows in brackets. Which action do you add?
3. Two Dataverse updates must both succeed or both be undone. What do you use?

Answers: (1) use Filter rows in List rows; (2) Create HTML table; (3) a changeset request.
</details>

---

## Implement flow control with conditions and loops

**Match the control to the shape of the decision.**

```mermaid
flowchart TD
    A{"What do<br/>you need?"} -->|"Two outcomes"| B["Condition"]
    A -->|"Many values"| C["Switch"]
    B --> D{"Repeat for<br/>each item?"}
    C --> D
    D -->|"Yes"| E["Apply to each"]
    D -->|"No"| F["Continue"]
```

A **Condition** has a true branch and a false branch. To test several values in one Condition, use `or` when any match is enough and `and` when all must be true. `empty` tests for a missing value. Saving a flow doesn't check how its branches behave, so test both of them.

A **Switch** has a branch for each value of one expression, such as a region code. If each branch needs many actions, put them in child flows and call one from each branch. That leaves fewer skipped actions.

### Loops and parallel steps

**Apply to each** repeats its actions for every item in an array. It runs one iteration after another by default. Concurrency lets 1 to 50 iterations run at the same time.

- Keep the loop sequential if it changes a variable. Parallel iterations give unpredictable results.
- In nested loops, only the outer loop can run in parallel. The inner loop is always sequential.

**Parallel branches** run different steps at the same time. The flow continues after all of them finish, so use them only for steps that don't depend on each other.

### Limits that shape a design

- Actions can be nested eight levels deep. Use a child flow to go further.
- One flow can hold up to 500 actions. Split a long one into child flows well before that.
- A run lasts up to 30 days. After that, pending steps such as approvals time out.
- Run history is kept for 30 days.

<details>
<summary><b>Self-check — Flow control</b></summary>

1. A loop adds amounts to a variable, and the total changes from run to run. What do you check?
2. A flow must do something different for each of six departments. Which control fits?
3. An approval might stay open for two months. What's the problem?

Answers: (1) whether concurrency is on, because the loop must run sequentially; (2) a Switch; (3) the run times out after 30 days.
</details>

---

## Test and troubleshoot cloud flows

**Start with the run history: it tells you whether the trigger, an action or the logic is at fault.**

```mermaid
flowchart TD
    A["Open the<br/>run history"] --> B{"Any runs?"}
    B -->|"None"| C["Check the<br/>trigger"]
    B -->|"Yes"| D{"Did it<br/>fail?"}
    D -->|"Failed"| E["Read the red<br/>action's error"]
    D -->|"Succeeded"| F["Compare inputs<br/>and outputs"]
```

An empty run history means that the trigger never fired. A successful run with a wrong result is a logic problem. Open the run and compare the inputs and outputs of each action. Add Compose actions at key points to see the values in between.

**Flow checker** finds problems earlier, while you design. It lists errors and warnings, and opens by itself when you save a flow that has any. It doesn't run the flow.

### Read the error code

| Code | Meaning | What to do |
|---|---|---|
| 401 | Authentication failed | Sign in to the connection again |
| 403 | No permission, or blocked by a data policy | Check access, then ask the admin |
| 404 | The target was renamed, moved or deleted | Point the action at the right resource |
| 429 | Too many requests | Add a delay or a retry policy |
| 500, 502 | A temporary failure | Resubmit the run |

A password change often causes a 401, because the token in the connection is no longer valid. After you correct a flow, select **Resubmit** to try the failed run again. If failures repeat, Power Automate suspends the flow until you fix the cause and turn it on again.

### Plan for failure

- **Run after** decides whether an action runs when the one before it succeeds, fails, times out or is skipped.
- A **scope** groups actions into one block with one status. Expand a failed scope to find the action that failed.
- **Try and catch.** Put the main actions in a Try scope. Set a Catch scope to run after Try has failed, and send the alert there.
- A **retry policy** repeats an action after a temporary failure. Exponential intervals are preferred, because the waits grow longer each time.
- **Terminate** stops the flow and sets its status and message.

For a simple alert, add a parallel branch after the risky action, and set its first step to run only if that action has failed.

### Drafts and versions

A cloud flow in a solution can be saved as a draft. Users get the change only when you publish it. The version history lets you restore an earlier version as a new draft. Flows outside a solution have neither feature.

<details>
<summary><b>Self-check — Troubleshooting</b></summary>

1. An action fails with 404 after a site clean-up. What do you check?
2. You need an email whenever any of eight actions fails. How do you build it once?
3. A flow finishes successfully but sends the wrong amount. Where do you look?

Answers: (1) whether the list or file was renamed, moved or deleted; (2) put the actions in a scope, and add a scope that runs after it has failed; (3) the inputs and outputs of each action in the run.
</details>

---

## Build prompts from templates or from blank

**A prompt is a reusable instruction to a generative AI model.** You build it once, and then apps, flows and agents can run it. In Power Apps and Power Automate, go to **AI hub**, then **Prompts**, then **Build your own prompt**.

A prompt has two parts. The **instruction** says what the model should do. The **context** gives it the information it needs. "Summarise this email in three bullets" is an instruction, and the email is the context.

To start faster, use a template from the **prompt library**. You can change its text and inputs and save it under your own name. A flow can't call the template itself, only the prompt you saved.

Select **Test** to run the prompt with sample values before you save it. If the response is too long or drifts from the topic, change the instructions first.

**Batch testing** goes further. It runs the prompt against many test cases and scores each response against criteria that you set.

### Share and move a prompt

A new prompt is private to you. Share it as **User** to let people run it, or as **Co-owner** to let them edit, share and delete it too. To move it to another environment, add it to a solution.

### Review before use

A model can make up information that wasn't in the source. Have a person review generated content before it's sent to a customer or used in a decision.

<details>
<summary><b>Self-check — Building prompts</b></summary>

1. A colleague can't find the prompt you created yesterday. Why?
2. You like a template, but it needs another input. What do you do?
3. You changed a prompt and want to know how it handles 50 real examples. What do you use?

Answers: (1) new prompts are private until you share them; (2) edit the template and save it as your own prompt; (3) batch testing.
</details>

---

## Add inputs to a prompt

**An input is a value that changes each time the prompt runs.** Everything that stays the same belongs in the instructions.

| Input type | Use it for |
|---|---|
| Text | An email, a comment or a description |
| Image or document | A photo, a scan or a PDF |
| Power Fx | A formula, such as today's date |

- An input can't contain instructions. This is a security rule, so put every instruction in the prompt itself.
- Give each input sample data, so that you can test the prompt.
- Images can be `PNG`, `JPG` or `JPEG` files, and documents can be `PDF` files. Word, Excel and PowerPoint files work only when the code interpreter is on.
- All the files together must be under 25 MB, and a document must have fewer than 50 pages.
- A Power Fx input can't use functions that are related to connectors.

A prompt can also return a file. With **document output**, it fills in a Word layout whose fields look like `{{CustomerName}}`.

---

## Add knowledge to a prompt

**Add knowledge when the answer depends on your own data.** The model doesn't know what's in your tables. Select a data source, usually a Dataverse table, and then the columns that the prompt needs.

Use a **filter attribute** to retrieve only the relevant rows. The filter value can be fixed, or it can be an input such as a customer number.

- A prompt retrieves 30 records by default. Raise **Record retrieval** in the settings, up to 1,000, if the answer misses rows.
- Related tables work up to two levels away, through one-to-many and many-to-one relationships. Many-to-many relationships and virtual tables aren't supported.
- A prompt that uses connector data, such as Salesforce, can be used only in Power Automate.

An input and knowledge are easy to confuse. The app or flow passes an input in. The prompt fetches knowledge itself.

<details>
<summary><b>Self-check — Inputs and knowledge</b></summary>

1. A prompt answers questions about your products, and it makes up prices. What do you add?
2. A prompt must mention today's date. What do you add?
3. A prompt summarises 200 orders but seems to use only some of them. What do you change?

Answers: (1) knowledge from the product table; (2) a Power Fx input; (3) Record retrieval in the prompt's settings.
</details>

---

## Customize prompt settings, including models

**Choose the smallest model that does the job, then set the temperature.** You change the model at the top of the prompt builder.

| Model category | Choose it for |
|---|---|
| Mini | Moderately complex tasks where cost and speed matter |
| General | Highly complex work with text, images and documents |
| Deep | Advanced reasoning, where a slower answer is acceptable |

Models tagged Experimental or Preview aren't recommended for production.

| Setting | Low | High |
|---|---|---|
| Temperature | Predictable, consistent answers | Varied, creative answers |
| Content moderation | More answers, less filtering | Fewer answers, stricter filtering |

- The temperature is 0 by default. That suits extraction and classification. Raise it for ideas or marketing text.
- A temperature of 0 still doesn't guarantee the same answer every time.
- Lower the content moderation level if a prompt must process sensitive text, such as medical descriptions, and too much is being blocked.
- **Include links in the response** adds citations for the records that the prompt retrieved.

### Text or JSON output

A prompt returns text by default. Choose **JSON** (JavaScript Object Notation) when later steps need the parts separately, such as the date, supplier and total of an invoice. A custom JSON format stays the same when you test the prompt again. An auto-detected format can change with each test until you save.

<details>
<summary><b>Self-check — Prompt settings</b></summary>

1. A prompt that classifies tickets gives a different category each time. Which setting do you lower?
2. A simple summary prompt runs thousands of times a day. Which model category fits?
3. Users want to see which records an answer came from. What do you turn on?

Answers: (1) temperature; (2) mini; (3) Include links in the response.
</details>

---

## Consume a prompt in apps and cloud flows

**An app calls the prompt with a formula. A flow runs it with an action.**

### Consume a prompt in apps

1. Add the prompt to the canvas app from **Add data**.
2. Call `.Predict` on its name and pass the inputs, usually in a button's `OnSelect`.
3. Show the result in a label.

```powerfx
// Button OnSelect
Set(result, 'Task identifier'.Predict(TextInput1.Text))

// Label Text
result.text
```

### Consume a prompt in cloud flows

Add the **Run a prompt** action and select the prompt. Its inputs appear below, ready for values from earlier steps. Later actions use its **Text** output, for example in a Teams message.

To add human review, follow it with **Start and wait for an approval of text**. The reviewer can edit the text as well as approve it. The next action should then use the **Accepted text** output, not the prompt's original text.

---

## Consume an AI model in apps and cloud flows

**A prompt follows your instructions. An AI model does one fixed job.** A **prebuilt model** is ready to use and returns a defined set of results. A **custom model** learns from your data, so you must build, train and publish it first.

| Requirement | Model |
|---|---|
| Read totals from store receipts for expense reports | Receipt processing |
| Detect whether feedback is positive or negative | Sentiment analysis |
| Sort messages by subject | Category classification |
| Pull names and dates out of text | Entity extraction |
| Find out which language a text is in | Language detection |
| Read the text in a photo | Text recognition |
| Count products on a shelf | Object detection (custom) |
| Read your own form layouts | Document processing (custom) |
| Predict an outcome from past records | Prediction (custom) |

### Train and publish a custom model

A **document processing model** needs only five sample documents to start. You define the fields to extract, train the model, and publish it. Neither a flow nor an app can use it before that.

A **prediction model** learns from historical rows. It answers yes/no questions, picks from several outcomes or predicts a number. If it performs poorly, look at the training data first. If it seems perfect, look for a column that gives the outcome away, such as the actual delivery date when you're predicting late deliveries.

Publishing makes a model available to the users of the environment and replaces its earlier published version.

### Consume an AI model in apps

Add the model from **Add data** and call `Predict` on its name, such as `'Language detection'.Predict(TextInput1.Text).Language`. Credits are used at each call, so follow two habits:

- Run the model from a button, not from a text input's `OnChange`.
- Save the result in a variable, and let several controls read it.

If a model isn't in the list, you might not have permission to use it.

The **form processor** component reads documents in a canvas app. It needs a published document processing model, and it can show the confidence level of each value.

### Consume an AI model in cloud flows

Use the model's own action, such as the one that extracts information from documents.

- Set the **Pages** parameter if a long file has one form inside it. It costs less and runs faster.
- Keep one form in each page range. A range that covers two forms returns only partial data from both.
- A table in the document is processed row by row in a loop.
- The receipt model returns text. Convert a total with `float` or `int` before you calculate with it.
- A flow can read the confidence scores, so you can send doubtful values to a person.

<details>
<summary><b>Self-check — Prompts and models in use</b></summary>

1. A canvas app calls a model as the user types, and credits run out quickly. What do you change?
2. A flow can't find the document processing model that you just trained. What did you miss?
3. A reviewer corrected a generated reply, but the customer got the first version. Why?

Answers: (1) call the model from a button; (2) you haven't published it; (3) the flow used the prompt's Text output instead of the Accepted text.
</details>

---

## Configure business rules

**A business rule adds logic to a table's columns without code: set a value, require it, hide it, lock it or show an error.** Its scope decides where it runs.

| Scope | Where the rule applies |
|---|---|
| Entity | Model-driven forms and the server |
| All Forms | All the table's model-driven forms |
| One named form | Only that form |

A canvas app needs the Entity scope. Even then, not every action works there: a rule can't show, hide, enable or disable columns in a canvas app.

The same applies on the server. When a flow changes a row, actions such as Lock/Unlock are ignored, but Set Field Value and Show Error Message still work.

### Choose the action

| Action | Effect |
|---|---|
| Set Field Value | Sets the column, whether or not it has a value |
| Set Default Value | Sets the column only if it's empty |
| Set Business Required | Requires a value only when the condition is met |
| Show Error Message | Stops the row from being saved |
| Recommendation | Shows a light bulb, and the user decides |

### When a rule doesn't run

- A column in the rule isn't on the form. Add it.
- The rule uses a composite column, such as Full Name. Use First Name and Last Name.
- The column type isn't supported. That covers multi-select Choices, File and Language columns, and rollup columns.
- The user's role has no read access to the Process table.
- The rows are in an editable subgrid, which doesn't support business rules.

Deactivate a rule before you change it. The change affects rows from then on and doesn't update existing records.

<details>
<summary><b>Self-check — Business rules</b></summary>

1. A rule validates data on the form, but a flow can still save bad values. What do you change?
2. A phone number should be required only when the contact method is Phone. Which action do you use?
3. A rule must hide a column in a canvas app. Will it work?

Answers: (1) the scope, to Entity; (2) Set Business Required, under a condition; (3) no, that action isn't available in canvas apps.
</details>

---

## Configure business process flows

**A business process flow guides people through stages and steps at the top of a form.** It works only in model-driven apps. A stage groups steps, and each step is a column to fill in.

Make a step **required** to keep users in the stage until the data is there. A required Yes/No step counts as complete only when the answer is Yes. If No is also a valid answer, use a choice column instead.

### Branches

A branch shows different stages depending on an earlier value, such as new or used car.

- The rule must use steps in the stage directly before the branch.
- It can combine conditions with `AND` or with `OR`, but not both.
- Peer branches must all merge into one stage, or each must end the process.

### Who sees which process

Assign security roles to a process to control who can view and use it. If a user has access to several, the first active one in the process order is applied by default. The user can change to another one with **Switch Process**.

### Limits and behaviour

| Limit | Value |
|---|---|
| Tables in one process | 5 |
| Active processes per table | 10 |
| Stages in one process | 30 |

- People can't use a process until you activate it.
- A column that's hidden on the form is hidden in the process too.
- It works offline only if it uses a single table.
- You can't undo enabling business process flows on a custom table.
- To add an instant cloud flow as a step, create the flow in a solution.
- A workflow set to run on **Stage Exit** of the last stage never runs, because there's no next stage. Use a global workflow with **Process Completed**.

<details>
<summary><b>Self-check — Business process flows</b></summary>

1. Users can't leave a stage after answering No to "Site visit needed?" What do you change?
2. Sales and service teams need different processes for the same table. How do you control that?
3. A workflow on the last stage never starts. How do you fix it?

Answers: (1) use a choice column instead of Yes/No; (2) assign security roles to each process; (3) use a global workflow triggered by Process Completed.
</details>

---

## Configure calculated, rollup, and formula columns

**Ask where the numbers come from.** For values in the same row or its parent, use a formula or calculated column. For values in many child rows, use a rollup column.

| | Formula | Calculated | Rollup |
|---|---|---|---|
| Defined with | Power Fx | Conditions and actions | An aggregate and filters |
| Reads from | The row and related rows | The row and its parent | Child rows |
| Null number counts as | 0 | Null | — |
| Returns currency | No | Yes | — |

None of them can start a workflow when its value changes.

### Formula columns

The formula decides the data type, and you can't change the type later. A formula column can use other formula columns but can't refer to itself. It shows no value in mobile offline mode.

### Calculated columns

You can't convert an existing simple column. Create a new one. A calculated column can span two tables, the current one and a parent. If it uses a secured column, secure the calculated column as well, or users can see the protected value.

### Rollup columns

A **rollup column** uses `SUM`, `COUNT`, `MIN`, `MAX` or `AVG` over related rows. Filters limit which rows count, such as open opportunities only. It can also add up a hierarchy, such as an account and its child accounts.

**A rollup isn't immediate.** A system job recalculates it, one hour apart at the least by default. Refresh the column on the form to get the current value at once. That works for up to 50,000 related rows.

- It works over 1:N relationships, not N:N.
- It can't aggregate another rollup column, but a calculated column can use one.
- Business rules and calculated columns use its last calculated value.
- Everyone sees the same total, whatever rows they can open.

<details>
<summary><b>Self-check — Columns</b></summary>

1. An account needs the total value of its open orders. Which column type fits?
2. A total is right in the morning and wrong after new orders arrive. Why?
3. Price times quantity must return a currency value. Formula or calculated?

Answers: (1) a rollup column with a filter; (2) the scheduled job hasn't recalculated it yet; (3) calculated, because a formula column can't return currency.
</details>

---

## Evaluate use cases for business logic

**Use the lightest tool that covers the whole requirement.** If the need is to work out a value, use a formula, calculated or rollup column. For everything else, ask two questions.

```mermaid
flowchart TD
    A{"Guide people<br/>in stages?"} -->|"Yes"| B["Business<br/>process<br/>flow"]
    A -->|"No"| C{"One table<br/>only?"}
    C -->|"Yes"| D["Business<br/>rule"]
    C -->|"No"| E["Cloud<br/>flow"]
```

| Requirement | Use |
|---|---|
| Require a column when another has a certain value | Business rule |
| Make sure that everyone follows the same stages | Business process flow |
| Show the number of open cases for an account | Rollup column |
| Send a message or update another system | Cloud flow |
| Get a manager's decision | Cloud flow with an approval |

A cloud flow works within Dataverse or between Dataverse and other services. Because it can do so much, it's often the tempting wrong answer. If the logic only checks a column on a form, a business rule responds at once and needs no run.

<!-- dcl:links:practice — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

## 🎯 Test Your Knowledge

Covered the domain? Test yourself with the DataCertLab AB-410 Practice Tests, then use the traps below as your last check.

👉 [Practice on Udemy](https://www.udemy.com/course/dcl-ab-410-microsoft-intelligent-applications-builder-tests/?referralCode=EACF96A8D8821095BD8E)

> 💡 **Tip:** Open the link in a new tab to keep these notes open for reference.

Learn → Practice → Review → Improve

<!-- /dcl:links:practice -->

---

## Traps worth carrying into the exam

- **"Add a Condition as the first action to save requests."** The flow has already started. Use a trigger condition.
- **"Add the lookup to Select columns."** Lookups aren't supported there.
- **"Turn off concurrency control later."** You can't. You need a new flow.
- **"Everyone must approve sends the requests in order."** That's a sequential approval.
- **"A rejected approval stops the flow."** Check the Outcome in a Condition.
- **"Get all the rows, then use Filter array."** Use Filter rows in List rows.
- **"Speed up the loop with concurrency."** Not if it changes a variable.
- **"Use mm for the month."** That's minutes. Use MM.
- **"A green run means that the result is right."** Check the inputs and outputs.
- **"Raise the temperature to improve accuracy."** Lower it.
- **"The model knows our prices."** Add knowledge.
- **"Send the Text output after the review."** Send the Accepted text.
- **"The model is trained, so the flow can use it."** Publish it first.
- **"All Forms also covers changes made by a flow."** Only Entity covers the server.
- **"No completes a required Yes/No step."** Only Yes does.
- **"The rollup is wrong because the total is old."** It's waiting for the next job. Refresh it.
- **"Use a rollup over an N:N relationship."** It works only over 1:N.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 AB-410 Practice Tests on Udemy](https://www.udemy.com/course/dcl-ab-410-microsoft-intelligent-applications-builder-tests/?referralCode=EACF96A8D8821095BD8E) · [← AB-410 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
