# Domain 3 — Test and manage agents

This domain is 25–30 percent of the exam. It covers how you prove an agent works and how you move it safely from the place you build it to the place people use it. The first half is evaluation: test sets, the evidence each behavior needs, triage of failed cases, and the comparison of AI model candidates. The second half is application lifecycle management (ALM): environments, solutions, environment variables and Pipelines in Microsoft Power Platform.

Most questions describe a result, a failure or a release need, then ask which step, setting or fix comes next. The sections follow the guide's order.

---

## What this domain actually asks

**A pass is not proof.** A General quality pass says a response looked relevant and complete. It doesn't say the expected answer came back, which source the agent used or whether a tool ran. You confirm those in the Preview activity trace or by reading the response yourself.

**Hold everything else still.** A comparison means something only when one thing changed. Rerun the same test set, with the same user profile, and change one thing at a time.

**Build in development, deploy the same package everywhere else.** You customize the agent only in development. Test and production receive a managed package, and a pipeline delivers the exact package that test received to production.

---

## How an evaluation works

Interactive testing, where you chat with the agent and inspect each reply, is good for exploring one conversation or debugging one response. It doesn't scale to rechecking every important scenario after each change. A few spot checks can't tell you whether a change helped or hurt overall. Evaluation answers that question.

An evaluation on the **Evaluate** tab is a repeatable cycle:

1. **Create a test set**: conversations that represent the scenarios the agent must handle.
2. **Configure and run the evaluation**: name it, confirm its test method and run it.
3. **Review the results**: the overall score, then individual conversations.
4. **Change the agent and run again**: rerun the same test set and compare with the earlier run.

Because you reuse the same test set in every run, the set is the fixed reference that makes runs comparable.

A **test set** is a collection of conversations. Each conversation represents one scenario, and Copilot Studio also calls a conversation a **test case**. A conversation holds user messages and, optionally, an **expected agent response**. An **evaluation** is a named test set combined with a test method.

The only test method on the **Evaluate** tab today is **General quality**. It's an AI-based assessment of whether responses meet quality standards such as relevance and completeness. It doesn't compare responses with expected responses. Treat an expected response as a reference for your own review: it records what a good answer looks like.

Every path starts with **New evaluation**, or **Create your first evaluation** if the agent has none. Actions that consume Copilot Credits carry a **Uses Copilot Credits** badge, so you see the cost before you run them.

Agent evaluation on the Evaluate tab is a production-ready preview feature, so its labels and options might change. The other harness's evaluation pages list several more test methods; this course describes the Evaluate tab of the agents you build here.

<details>
<summary><b>Self-check — Evaluation basics</b></summary>

1. You changed the agent's instructions. Why rerun the same test set rather than a new one?
2. What two things make up an evaluation?
3. Does General quality score a response against its expected response?

Answers: (1) the same set is the fixed reference that makes the runs comparable; (2) a named test set and a test method; (3) no, the expected response is for your own review.
</details>

---

## Build a test set that represents real use

An evaluation's results are only as useful as its conversations are representative. You can add conversations three ways, and the ways combine.

| Path | Where you start | Fits when |
|---|---|---|
| Upload a CSV file | **Data source** section | Questions already exist outside Copilot Studio, such as real user questions or a regression list |
| Generate with AI | **More ways to start** > **Quick conversation set** | You want broad starting coverage quickly |
| Write manually | **More ways to start** > **Or, write some questions yourself** | You need boundary requests, tool lookups or past failures |

**Upload.** Download the template from the **CSV** link so the file has the right format. The maximum file size is 5 MB.

**Generate.** A **Quick conversation set** produces 10 conversations from the agent's description, instructions and topics, with no questions written by you. **Add conversations** > **Generate 10 conversations** grows the set. After you run an initial evaluation, the menu also offers 25 and 50. Generation works from the agent's own configuration, so it can't know how your users phrase requests or where the agent failed before. Review each generated conversation against real requests, and pair the set with real questions and targeted cases.

**Write.** Choose **Or, write some questions yourself**, then **Add conversations** > **Write**, and enter a user question with an optional expected response. Manual writing gives precise control. Use it for boundary requests, requests that need the agent's tool, and failures you want every later run to check. An out-of-scope request belongs here too, with an expected response that declines and says what the agent can help with.

The **Add conversations** menu works in a set you already started, so you can upload real questions, generate breadth and then write targeted cases.

### Coverage decides what a run can catch

A test set that omits an area can't detect a regression in it. Start with business-critical and high-volume requests. Then add difficult cases: edge cases, requests the agent should refuse or escalate, and requests where a tool can fail. Include both kinds of work. A set of only policy questions never exercises a lookup tool, so add conversations that need the tool next to ones the agent answers from knowledge.

As the set grows:

- **Start from real traffic.** Recorded conversations and real questions are more representative than invented ones.
- **Favor coverage over polish.** A larger set of imperfect cases finds more regressions than a small, perfectly worded one.
- **Split sets by risk area.** Separate evaluations for, say, policy answers and ticket lookups let each run describe one area.
- **Turn incidents into cases.** When an incident or user feedback reveals a failure, add a conversation for it.

To edit a saved set, open it from the **Evaluation** dropdown, select a conversation to edit it, and use **Add conversations** to add more. When you compare runs, such as before and after a model change, rerun the set unchanged.

<details>
<summary><b>Self-check — Test sets</b></summary>

1. You have 200 real help desk questions in a spreadsheet. Which path fits?
2. You want every future run to check last week's wrong refund answer. Which path?
3. Can you generate 50 conversations for a brand-new set?
4. Your set holds only policy questions. What can it never catch?

Answers: (1) upload a CSV file; (2) write it manually; (3) not at first, the 25 and 50 options appear after an initial evaluation; (4) a regression in the tool the agent uses.
</details>

---

## Configure and run an evaluation

The **Configure test set** panel holds three settings:

- **Name**: required; it's how you find the evaluation in the **Evaluation** dropdown.
- **Test method**: General quality, the only option.
- **User profile**: the authenticated profile that runs the evaluation and invokes the agent's tools and connections. By default it's the signed-in user.

The user profile needs the most thought, because it's what makes tools and connections testable during a run. Before you run conversations that depend on a tool, make sure the profile can use the connections those tools need. If the panel shows **Manage** under **User profile**, add an account there: **Select or add an account** > **Add an account**, sign in, then save. Otherwise the evaluation runs as you. To run as someone else, sign out and sign in as that account before you start. The **Evaluation summary** records which profile ran each run.

Evaluations support agents set to **No authentication** or **Authenticate with Microsoft**. Agents set to **Authenticate manually** aren't supported.

Select **Evaluate** to run, or **Save** to keep the evaluation without running it. A run processes every conversation and can take several minutes. To run a saved evaluation, confirm the set has at least one conversation and that the **Name** and **Test method** are set.

Runs use Copilot Credits. The **Evaluate** tab shows estimates, which are near-real-time approximations. The **Monitor** tab shows the final consumption within a few hours.

Each run is saved separately. After you change the agent's instructions, knowledge or tools, select **Evaluate test set again** under **Recent results** and compare the new run with earlier ones.

**Download** packages one run for use outside Copilot Studio: the evaluation name, run identifier, agent version and test method, plus each turn's input, response and score. Use it to review offline, to share a run with a reviewer, or to keep a record. A download reflects the run when you downloaded it; to capture later changes, rerun and download again.

<details>
<summary><b>Self-check — Running</b></summary>

1. Ticket lookups fail in the evaluation but work for you in Preview. What do you check first?
2. Can you evaluate an agent set to Authenticate manually?
3. Where do you find a run's final credit consumption?

Answers: (1) that the evaluation's user profile can use the tool's connection; (2) no; (3) the Monitor tab, within a few hours.
</details>

---

## Choose an evaluation method

General quality is an AI-based assessment of relevance and completeness. A **Pass** means a response met those standards. Two limits define what a pass proves:

- **Expected responses**: a response can pass and still differ from the expected response you wrote.
- **Knowledge and tool use**: a pass doesn't show which knowledge sources the agent consulted or whether a tool ran.

With one test method available, choosing an evaluation method means deciding which evidence to add for each behavior you need to confirm.

| Behavior to confirm | Evidence to add |
|---|---|
| Relevance and completeness | The General quality result for each case |
| Accuracy against a known answer | Your own review of the response against the expected response |
| Which knowledge sources were consulted | Knowledge nodes and citations in the Preview activity trace |
| Whether a tool ran, with inputs and results | Tool nodes in the Preview activity trace |
| Which model processed a conversation | Session details in Preview conversation history |
| Credit consumption | Estimates on the Evaluate tab; final figures on the Monitor tab |

**Evaluate** and **Preview** complement each other. Evaluate measures quality across many cases and compares runs. Preview is where you debug one response or tool call. Its activity trace shows which knowledge sources the agent consulted, which tools it invoked and what they returned. To check a test case, send the same user message in Preview and read the trace.

A ticket status question can pass General quality with an answer that reads well. If the trace for the same question shows no node for the lookup tool, the lookup never ran. The pass alone doesn't reveal that gap.

<details>
<summary><b>Self-check — Evidence</b></summary>

1. A response passed. How do you confirm it gave the right policy figure?
2. How do you confirm the lookup tool ran for a passing case?
3. Which tab compares quality across runs?

Answers: (1) compare it yourself with the expected response; (2) send the message in Preview and look for the tool node in the trace; (3) Evaluate.
</details>

---

## Review results and triage failures

Open a run under **Recent results**. The **Test run result** table lists each conversation, its message count and its General quality result. The **Evaluation summary** describes the whole run: **Score** (the conversations that passed), **Duration**, **Test cases**, **Data type** (conversation, the only type), **User profile** and **Credits used**, split between generating responses and scoring them.

Select a conversation for its **Test case details**: the user messages, the agent's responses, the Pass or Fail result and the estimated credits, which show which scenarios cost most. Triage starts with the agent's actual responses, because a Fail alone doesn't say what went wrong.

Compare runs to spot patterns. Scores across runs show whether a change helped. Credits across runs show consumption and what a larger suite might need. A category that keeps scoring low might need more instructions or knowledge. To analyze outside Copilot Studio, use the three dots (…) > **Export test results** for a CSV of every conversation, response and score.

### Three root causes, three owners

| Root cause | Owner | What it means |
|---|---|---|
| Evaluation setup | Evaluation author | The test case or the evaluation's configuration is wrong; the agent might be fine |
| Agent configuration | Agent builder | An incorrect response that a configuration change can fix |
| Platform limitation | Platform team | Platform behavior causes it, and configuration can't resolve it |

With many failures, triage safety and compliance first, then core business scenarios, then the lowest-scoring evaluation, then failures that recur across runs. Review a few from a large group first: if they share a root cause, one fix resolves many.

```mermaid
flowchart TD
    A["1. Run healthy?<br/>No: fix, rerun"] --> B["2. User would accept?<br/>Yes: setup issue"]
    B --> C["3. Case and method fit?<br/>No: fix the setup"]
    C --> D["All fit: diagnose<br/>the agent"]
```

**Check the evaluation before the agent**, so you don't change an agent that might be working. First the run's health: dependency problems look like agent failures. Confirm that knowledge sources are accessible, that tools and connectors return no errors, timeouts or rate limits, that the user profile has valid authentication for the tools' connections, and that the environment matches the configuration you meant to test. If a dependency is unhealthy, fix it and rerun before you triage anything.

Then ask, in order, for each failed case:

1. **Would a real user accept the response?** If yes, it's an evaluation setup issue. Leave the agent alone, and rerun to check the AI-based verdict is consistent.
2. **Is the input realistic?** A four-paragraph request is unrealistic when users type a few words. Edit the case to match how users ask.
3. **Is General quality the right check?** A case that exists to confirm a tool lookup or a specific fact doesn't fit it. Treat that as a setup issue and check the evidence that fits.

If the response is unacceptable and both the case and the method fit, the evaluation is valid and the agent has a problem. Several ticket cases failing because the evaluating account's connection expired is a setup issue: restore the connection, rerun and leave the instructions alone.

### Diagnose the agent

| What you see | Where to look |
|---|---|
| Low General quality results | The agent's instructions |
| Missing or incorrect tool use | Tool descriptions, and instructions that say when to use each tool |
| Incorrect information | Whether the right knowledge sources are added and configured |

Confirm the mapping before you edit: send the failing message in Preview and read the trace. If a tool ran as expected but returned an error or wrong data, the fault is in the tool or its backend, so fix the tool. If the agent consulted the right source and the document is out of date, update the document.

A failure that persists across several instruction and configuration variations suggests a platform limitation. Document what fails, what you tried and the evidence that configuration isn't the cause. Apply a workaround where you can, and escalate with that evidence.

### Confirm with a rerun

A diagnosis is a hypothesis until a rerun confirms it. When a failure has more than one cause, fix the evaluation setup first so the next run gives a clean signal, then the agent configuration, and document a platform limitation last. Rerun after each change.

Results vary between runs of the same set, because both the responses and the assessment are AI-based. Run important scenarios more than once before you conclude a change helped. A case that passes incorrectly hides a gap, so also read a sample of passing responses, especially cases that failed before your change and pass now.

<details>
<summary><b>Self-check — Triage</b></summary>

1. A failed response is one a real user would accept. Whose issue is it, and do you change the agent?
2. Lookup cases time out because the service is rate limiting. Rewrite the instructions?
3. The trace shows the right source, but the policy document is outdated. What's the fix?
4. Two causes: a wrong expected setup and weak instructions. Which do you fix first?

Answers: (1) evaluation setup, owned by the evaluation author; leave the agent unchanged; (2) no, fix the dependency and rerun before triage; (3) update the source document; (4) the evaluation setup.
</details>

---

## Evaluate AI model candidates

Moving the agent to another AI model is a decision, and repeatable evaluation supplies the evidence. Whether you upgrade by choice or because a model is retiring, the steps are the same.

**Define acceptance gates first.** An acceptance gate is a threshold or condition the candidate must meet before you adopt it. Gates turn scores into a decision. Set one for each area:

- **Overall pass rate**: the minimum share of cases that pass.
- **Business-critical scenarios**: the pass rate these must reach.
- **Blocking failures**: failures that stop the migration whatever the overall score, such as any skipped ticket lookup.
- **Latency and reliability**: the variation you accept.
- **Safety and compliance**: the approvals the change needs, including regional data processing.
- **Consumption**: the change in Copilot Credits you accept.
- **Signoff**: the agent owner and release approver.

Compare the models with the same agent configuration, test set, user profile and environment assumptions, so the model is the only difference.

**Cover what a model change can break.** A candidate can match the overall score and still behave differently. A newer model can follow instructions more literally, choose tools differently and change response length and format. Choose your **regression set**, the test set you rerun for this migration, and confirm it covers each behavior that matters.

| Behavior | What a model change can break |
|---|---|
| Answer quality | Relevance, completeness and accuracy on frequent questions |
| Groundedness | Answers from training data instead of your sources, or dropped citations |
| Out-of-scope requests | Answering what the agent should decline or escalate |
| Instruction following | Skipped boundaries, escalation rules or disclaimers |
| Fixed values and format | Invented or paraphrased codes, or a changed output structure |
| Tool selection and inputs | A different tool, no tool, or different parameters |
| Confirmation and failure handling | No confirmation before a consequential action |
| Multiturn context | Lost or reinterpreted earlier context |
| Messy input and languages | Weaker handling of typos, fragments or other languages |

**Baseline the current model while it's in place.** After the model changes, you can't reconstruct the baseline. Run the regression set, then **Export test results** so the CSV records what the current model scored. Record latency and consumption separately. The summary's **Duration** is how long the whole run took, not the agent's response time. Measure response time on representative conversations in Preview, where the trace shows each step's processing time.

**Test the candidate in a nonproduction copy.** First check its release status: experimental and preview models are for exploring and testing, not production. Their quality, latency and consumption can vary, and they can time out. If you publish an agent on one and people use it, that use is billed at the established rates, and data a preview or experimental model processes might be stored outside your geographic boundary. Administrators control whether makers can add preview, experimental and external models, so a candidate may need an administrator to allow it first. External models also need the provider allowed in the Microsoft 365 admin center.

Give the copy the same instructions, knowledge, tools, connections, data policies and admin controls as production, with representative test identities, and create it through your ALM process. Change its model on the **Build** tab: select the **Model** list in the components panel, choose the candidate and save. Run the same regression set unchanged with the same user profile. To confirm which model answered, open a Preview conversation in conversation history and read the session details.

Models differ in reasoning depth, response quality and speed. A faster model may be less capable on complex tasks, so judge it on the gates, not speed alone.

**Compare against the gates.** A similar overall score isn't enough. Find cases that passed on the current model and fail on the candidate, and read both responses. Then check what the score doesn't cover: send key conversations in Preview and confirm which tools the candidate chose, in what order and with which inputs. A candidate that answers ticket questions without running the lookup has a blocking failure the score hides.

**Remediate, then retest.** Update the artifact each regression points to, then rerun the same regression set. A fix you don't retest is a guess. Common updates: make instructions explicit; clarify in each tool description when to use it, because the model reads it to decide; tighten input descriptions; recheck knowledge and citations; restate required structure, length and exact values, because newer models change default verbosity; and add the failure patterns to the regression set. If the candidate can't meet every gate, deciding not to upgrade is a legitimate outcome, backed by your baseline and gate results.

**Sign off and release.** Get signoff from the agent owner and release approver. Evaluation measures correctness and performance; an agent can pass every case and still answer inappropriately, so pair it with a responsible AI review. Deploy through your release process, stage the rollout to a pilot audience where the channel allows, monitor against the same gates and add new failure patterns to the regression set.

<details>
<summary><b>Self-check — Model candidates</b></summary>

1. When do you define acceptance gates?
2. The candidate's overall score equals the baseline. Can you adopt it?
3. You already switched production to the new model. Can you still baseline the old one?
4. Where do you measure the agent's response time?

Answers: (1) before you evaluate the candidate; (2) not on that alone: check blocking failures, individual regressions and tool behavior in the trace; (3) no, run the baseline while the current model is in place; (4) in Preview, not from the run's Duration.
</details>

---

## Plan environments for the lifecycle

A Power Platform environment is a separate container for agents, apps, flows, connections and data. An agent's ALM plan has at least three, one per stage: **development**, where makers build; **test**, where testers validate a candidate version; and **production**, where people use the released agent.

Changes move one way. You change the agent in development and promote it to test. When testers find a bug, you fix it in development and promote again. The rule behind that: **don't customize the agent outside development**. A fix made directly in test or production skips validation. Three environments are the minimum; add stages when your process needs them, such as one where a small group tries the agent first.

| Environment type | Fit in the lifecycle |
|---|---|
| Production | The production stage, and anything your organization depends on |
| Sandbox | Development and test; supports copy and reset |
| Developer | One maker's own development work, created with the Developer Plan |
| Trial | Short-term evaluation; expires after 30 days, so no lasting stage |
| Default | No stage |

The **default environment** needs an explicit decision. Each tenant has one, every licensed user is an environment maker there, and it's meant for experimentation and personal productivity. Keep it out of the lifecycle: build in a dedicated development environment and deploy to a production environment other than the default.

### What pipelines add

A pipeline adds one more environment, the **pipeline host**, which holds the pipeline configuration and keeps a copy of each version it deploys. Plan it as follows:

- **Type:** a production type environment.
- **Separation:** host and development in one environment isn't supported, and using the host as test or production isn't recommended.
- **Geography:** the same geography as every environment its pipelines use, unless the host's **Cross-Geo Solution Deployments** setting is on.
- **Single host:** each environment associates with one host, though it can sit in several of that host's pipelines.

Pipelines also need **managed environments**. Managed Environments is a suite of premium governance capabilities, including sharing limits, usage insights, solution checker and pipelines. Admins can enable it on any environment type, and every managed environment needs premium licenses. In a pipeline plan, test and production must be managed, and so must development if it's a sandbox. A developer environment and the pipeline host need not be. Enabling it takes the Power Platform Administrator or Dynamics 365 Administrator role. Tenant admins can also turn on a host setting under **Deployments** > **Settings** that makes every environment its pipelines deploy to managed.

### Who can get in

Associate a Microsoft Entra security group with each sandbox and production environment, so only licensed members become users. Adding someone to the group adds them; removing them disables them. Associating a group with an environment that already has users disables every non-member, so confirm membership first. Members still need a security role to see data, while application users run there without membership. You can't assign a group to default or developer environments. In development, makers need environment maker access; in a test-only sandbox, testers need only user access.

<details>
<summary><b>Self-check — Environments</b></summary>

1. A tester finds a wrong answer in test. Where do you fix it?
2. Why not use a trial environment for test?
3. Can the pipeline host also be the development environment?
4. Must the pipeline host be a managed environment?

Answers: (1) in development, then promote again; (2) it expires after 30 days; (3) no, that isn't supported; (4) no.
</details>

---

## Create a solution and add existing agents

A Power Platform **solution** carries an agent and its customizations from one environment to another. To export an agent, import it elsewhere or deploy it with a pipeline, you need a **custom solution**, one you create for your own work. Work in that solution's context as you build, so everything is inside it when you export.

**Publisher and prefix first.** Every solution has a publisher, and the publisher of the solution where you create a component owns it. Create your own publisher rather than the default one, and use it everywhere: ownership can move between solutions from the same publisher, but not between publishers. The publisher's prefix goes on the name of every new component. Pick one that identifies your organization, since the default is random, and set it before you create anything: a component's name can't change later.

Start with one solution holding the agent and what it depends on. Split into more only when components must deploy independently.

| Solution type | Where it belongs | Behavior |
|---|---|---|
| Unmanaged | Development | You create and change components; the source of every release |
| Managed | Test, production, any non-development environment | Components can't be edited directly; deleting it removes its customizations |

A solution's type is separate from whether an environment is a managed environment. To deploy, export the unmanaged solution as **managed** and treat that file as the build artifact for test and production. Export as unmanaged only to set up another development environment or check into source control. Two constraints follow: you can't export a managed solution, and you can't import a managed solution into the environment holding its unmanaged source. Test the managed version somewhere else.

### Put the agent in the solution

For the agents you build here, the solution is a creation-time choice. The **Solution** and **Schema name** settings on the **Agent details** tab are editable only until the first save, and the agent's harness is fixed from then on too. So: create the custom solution and publisher, create the agent, open **Settings** > **Agent details** before saving, choose the solution in the **Solution** field, then save.

To add an agent that already exists, open your custom solution from **Solutions** in the Copilot Studio side bar and select **Add existing** > **Agent** > **Agent**, then the agent. **Set preferred solution** makes Copilot Studio create future agents in your custom solution by default. Exporting and importing agents in solutions needs at least the System Customizer role.

### Bring its dependencies along

Components you add later also need to go into the solution before you export. Suppose the agent gains a flow that reads an environment variable: the next export needs the flow and the variable too.

- Run **Advanced** > **Add required objects** on the agent in the **Objects** pane, and on its flows.
- Add missing environment variables with **Add existing** > **More** > **Environment variable**.
- If the agent uses a custom connector, import the connector into the target first, then the agent solution with its connection reference.

Rules that keep exports and imports working:

- **Required objects:** a missing required component is the most common cause of a failed import. Run **Add required objects** before every export.
- **Topic changes:** change components only through normal authoring. Editing or removing them directly in the solution makes export and import fail.
- **Component removal:** removing the agent leaves its components, so remove them as a separate step.
- **Topic names:** a period in a topic's name blocks the export.

If an import fails, **Download log file** gives an XML file describing the cause. Some properties don't travel: the agent's conversation, bot and environment identifiers, topic and node comments, and the agent's icon and channel details. After a successful import, publish the agent before you share it. If a managed solution doesn't allow customizations of the agent, it opens read-only.

<details>
<summary><b>Self-check — Solutions</b></summary>

1. You saved a new agent outside your custom solution. Can you change its Solution field now?
2. Which solution type goes to test?
3. You want to test the managed export. Import it into development?
4. What do you run before every export?

Answers: (1) no, it's editable only until the first save; (2) managed; (3) no, into a separate environment; (4) Add required objects.
</details>

---

## Environment variables and connection references

Most of an agent stays the same from development to production. A few external references change: the site holding a list, a limit that differs, the credentials a connector uses. Keep those values out of the components that use them. A value hard-coded in a flow means changing the flow in every environment, which is customization outside development.

- An **environment variable** stores a key and a value that other components read. The variable travels in the solution, and its value can differ per environment. One variable can serve several components, so one update reaches them all.
- A **connection reference** is what a flow in a solution binds to instead of a connection. Each environment supplies its own connection, and the flow doesn't change.

A connection reference isn't a kind of environment variable, but the two work together. A connection handles only authentication; it doesn't record which site, list or library an action uses. So a SharePoint list that differs between test and production needs both: a connection reference for the connection, and **data source** environment variables for the site and list. The opposite case: when the connection already holds the server and database, as a SQL Server connection with basic authentication does, those values come from the connection. Don't add variables for them.

Environment variables suit key-value settings. Relational configuration data in custom tables needs a data migration tool, because solutions don't carry Dataverse table data.

Create a variable in a solution in Power Apps with **New** > **More** > **Environment variable**, entering a display name, a unique name and a data type.

| Data type | Use it for |
|---|---|
| Decimal number | A numeric setting, such as a limit |
| Text | A string, such as an address or an identifier |
| JSON | A structured value with several properties |
| Two options | An on or off setting |
| Data source | A connector parameter the connection doesn't provide, such as a SharePoint site or list |
| Secret | A credential or key stored in Azure Key Vault |

A data source variable needs a connector, a connection and a parameter type. It uses the connection only to list the choices and doesn't store it. A **secret** variable stores a reference; the secret stays in Azure Key Vault in the same tenant as Power Platform. Flows, Copilot Studio agents and custom connectors can use secrets. A separate key vault per environment limits the impact of a breach. Give every variable a unique display name, and keep values within 2,000 characters.

### Which value arrives where

| Value | Stored | Used |
|---|---|---|
| Default value | In the variable's definition | When there's no current value |
| Current value | A separate record, at most one per definition | Whenever it exists |

Include the definition in the solution and leave the current value out, using **Remove from this solution** under **Current Value**. Supply each target's value at deployment. The definition is then part of the managed solution and the value belongs to the environment, so a solution update that changes the default doesn't overwrite it. A current value shipped in a managed solution is hard to remove: exclude it in development, export a new version and import it as an upgrade.

On import, a variable with no default and no current value prompts for one; others appear prefilled with a label saying where the value came from. Pipelines show the same values and validate connections and variables before the deployment begins. During an import you provide a connection for each connection reference, so the flows can turn on afterward. In a pipeline deployment, a connection reference with no value in the solution or the target can't be updated; once a deployment sets one, you can update it in the target. A variable with no value after deployment raises a notification, so set it before dependent components fail. To check a value in test or production, look in the **Default solution**: a managed solution doesn't display it.

On the standard harness, an agent's topics read environment variables in Power Fx with the `Environment.` prefix. There they're read-only: an administrator changes values in Power Apps, and you republish the agent so it picks the change up, except for secrets, which are read at runtime.

<details>
<summary><b>Self-check — Values that vary</b></summary>

1. Test and production use different SharePoint lists. What two components do you use?
2. Where does an API key belong?
3. A variable has a default value and a current value. Which one is used?
4. How do you check a variable's value in production?

Answers: (1) a connection reference and data source environment variables; (2) a secret environment variable backed by Azure Key Vault; (3) the current value; (4) in the Default solution.
</details>

---

## Deploy with Pipelines in Power Platform

Pipelines in Microsoft Power Platform move an agent's solution from development through each later stage the same way every time.

### Set up the stages

Admins set up shared pipelines in a **custom host**, the pipeline host in your plan. Personal pipelines that makers create in the tenant-wide platform host can't be shared or extended. In the host's **Deployment Pipeline Configuration** app, a pipeline has three parts:

- **Environment records**: **Development Environment** marks a source where makers build unmanaged solutions; **Target Environment** marks a destination that receives managed solutions.
- **Linked development environments**: makers run the pipeline from them.
- **Deployment stages**: each deploys to one target and can name a previous stage, so production can require test first. A pipeline has one to seven stages.

The development environment is never a stage; it's the source every stage deploys from. In the host, the **Deployment Pipeline Administrator** role controls configuration and the **Deployment Pipeline User** role lets makers run pipelines shared with them. Without delegation, a deployment runs as the maker, who then needs privileges to export from development and import into each target.

### What a deployment does

Makers run a pipeline from an unmanaged solution in a linked development environment: open the solution in Power Apps and select **Pipelines**. Pipelines don't appear in the default solution, in managed solutions or in target environments.

The pipeline exports a version when a maker first requests a deployment. The host stores that artifact and blocks changes to it, and the same managed artifact moves through the stages in order. Production receives the package test received, even if someone changed development without incrementing the version.

- **Managed only:** pipelines deploy managed solutions. The host also stores each deployment's unmanaged export, which you can download to set up another development environment.
- **Contents:** every customization plus the connections, connection references and environment variable values for the target, but no Dataverse table data.
- **One solution per request**, though one pipeline can deploy several solutions.
- **Earlier versions:** with **Allow redeployments of older versions** on, you can redeploy a past successful version from **Run history**. It overwrites the latest version and its data, and that can't be undone.
- **Ownership:** the identity that runs the deployment owns what it deploys.

```mermaid
flowchart TD
    A["Maker requests<br/>deployment"] --> B["Pre-export step<br/>(first stage only)"]
    B --> C["Artifact exported<br/>and stored"]
    C --> D["Approval<br/>(delegated)"]
    D --> E["Pre-deployment<br/>step"]
    E --> F["Managed solution<br/>deployed to stage"]
```

### Gated extensions

A gated extension inserts a custom step into a stage's deployment. The deployment waits there until custom logic marks the step complete or rejected; a rejection stops it. While a step is pending, makers see its status and can cancel up to the final step.

- **Is delegated deployment**: runs the stage as a service principal or the stage owner instead of the maker, after an authorized identity approves.
- **Pre-export step required**: custom validation when a maker submits a request, before export. Enable it only on a pipeline's first stage.
- **Pre-deployment step required**: a custom step after approval, such as a final approval.

**Delegated deployment** lets makers request deployments with no elevated access, or none at all, in the targets, and the delegated identity owns the deployed objects. A stage owner, a user account, is simpler to set up but can't deploy solutions with connection references for Open Authorization (OAuth) connections. The other delegate is a service principal. Setting one up needs the Cloud Application Administrator or Application Administrator role in Microsoft Entra ID and ownership of the enterprise application, not only its app registration:

1. Create the enterprise application, the service principal, in Microsoft Entra ID.
2. Add it as an application user in the host and in every target environment.
3. Give it Deployment Pipeline Administrator in the host and System Administrator in each target. Lower roles can't deploy plug-ins and other code components.
4. On the stage, select **Is delegated deployment**, then **Service Principal**, enter the client identifier (ID) and save.

Every delegated deployment stays pending until approved. You build the approval as a Power Automate cloud flow in the host, starting from the **OnApprovalStarted** trigger. It calls **UpdateApprovalStatus** through the Dataverse **Perform an unbound action** step, with 20 to approve or 30 to reject, over a Microsoft Dataverse connection for the service principal.

Other gated steps work the same way. A host flow starts from the Dataverse **When an action is performed** trigger on an event such as **OnDeploymentRequested** or **OnPreDeploymentStarted**, and completes or rejects its step with the matching action, such as **UpdatePreDeploymentStepStatus**. Add a trigger condition on the pipeline or stage name so each flow runs only for its own deployments. Events can also feed other systems, such as an internal system of record.

### Finish in each target

A deployment carries only what's in the solution. These settings aren't solution-aware, so configure them in each target afterward: Application Insights, manual authentication, Direct Line and web channel security, deployed channels, and sharing with makers and users. For the agents you build here, authentication and web channel security are on the **Safety & access** tab of the agent's settings, and changes take effect once you save and publish.

| Tool | Fits |
|---|---|
| Pipelines in Microsoft Power Platform | Makers deploying through a built-in, centrally managed process; low setup |
| GitHub Actions for Power Platform | Developer and admin teams automating across environments; moderate setup |
| Azure DevOps | Enterprise teams needing full ALM control, including source control and automated build and release; high setup |

Pipelines can't deploy to another tenant; use Azure DevOps or GitHub Actions for Power Platform for that. The tools also combine: extend pipelines to integrate other deployment tools when a team needs more control, and makers still deploy through the same pipeline experience.

<details>
<summary><b>Self-check — Pipelines</b></summary>

1. Should development be the pipeline's first stage?
2. Someone changed development after test received version 1.0.0.2. What does production get?
3. Makers must not have any access to production. What do you configure?
4. Which delegate can't deploy OAuth connection references?
5. You need to deploy to another tenant. Pipelines?

Answers: (1) no, it's the source, never a stage; (2) the package test received; (3) delegated deployment as a service principal; (4) the stage owner; (5) no, Azure DevOps or GitHub Actions for Power Platform.
</details>

<!-- dcl:links:practice — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

## 🎯 Test Your Knowledge

Covered the domain? Test yourself with the DataCertLab AB-620 Practice Tests, then use the traps below as your last check.

👉 [Practice on Udemy](https://www.udemy.com/course/dcl-ab-620-microsoft-ai-agent-builder-associate-practice-tests/?referralCode=334986322F5128A48C93)

> 💡 **Tip:** Open the link in a new tab to keep these notes open for reference.

Learn → Practice → Review → Improve

<!-- /dcl:links:practice -->

---

## Traps worth carrying into the exam

- **A pass isn't the expected answer.** General quality ignores expected responses; compare them yourself.
- **A pass isn't a tool call.** Look for the tool node in the Preview trace.
- **The user profile runs the tools.** Check its connections before blaming the agent.
- **Setup before agent.** Fix dependencies and the evaluation first, then the agent, then escalate.
- **Rerun to confirm, more than once.** One run proves little when both sides are AI.
- **Gates before candidates, baseline before the switch.** Same set, same profile, model the only change.
- **Duration isn't response time.** Measure that in Preview.
- **Fix in development only.** Test and production receive managed packages.
- **The host is separate.** Production type, never development, never a stage.
- **Solution type isn't a managed environment.** Two different things.
- **Choose the solution before the first save.**
- **Add required objects before every export.**
- **Connection references bring the connection, variables hold the values.** A SharePoint list needs both.
- **Leave current values out of the solution.** Supply them per environment.
- **Same artifact, every stage.** Production gets what test got.
- **Stage owners can't deploy OAuth references; pipelines can't cross tenants.**

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 AB-620 Practice Tests on Udemy](https://www.udemy.com/course/dcl-ab-620-microsoft-ai-agent-builder-associate-practice-tests/?referralCode=334986322F5128A48C93) · [← AB-620 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
