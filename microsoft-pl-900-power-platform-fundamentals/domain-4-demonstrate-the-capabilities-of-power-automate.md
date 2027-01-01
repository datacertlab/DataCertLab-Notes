# Domain 4 — Demonstrate the capabilities of Power Automate

This domain is 20–25 percent of the exam. It covers what Microsoft Power Automate is used for, from cloud flows and desktop flows to approvals and document automation, and how a basic flow is built from a trigger, actions and connectors. It ends with using AI to create and modify cloud flows and desktop flows.

Most questions describe a business process and ask which kind of flow, which trigger, which action or which approval type fits it.

---

## What this domain actually asks

**Cloud or desktop depends on whether there is a connector.** If the system has a connector or an application programming interface (API), a cloud flow reaches it. If the work happens on a screen in an old application with no API, a desktop flow does it by imitating a person.

**One trigger, then actions.** Every cloud flow starts with exactly one trigger. Everything after it is an action. Questions often hide the trigger in the scenario: "when a response is submitted", "every Monday at 8", "when a user selects a button".

**Read approval scenarios word by word.** "All managers must sign off" and "any one manager can sign off" are different approval types, and the options will contain both.

---

## Cloud flows and desktop flows

A cloud flow runs one or more tasks after a triggering event, and it connects cloud services, applications and platforms. There are three types, named for how they start.

| Cloud flow type | How it starts | Example |
|---|---|---|
| Automated | By itself, when an event happens in a connected service | An email arrives; an item is added to a SharePoint list |
| Instant | A person starts it | Run in the portal, a button in a canvas app, a Teams message |
| Scheduled | At a set time or on a recurring interval | A weekly summary report |

An instant flow suits a task where someone has to judge when it should run.

A desktop flow automates installed applications, legacy systems and desktop interfaces that have no API or cloud connector. It uses robotic process automation (RPA) to imitate a person on screen: clicking buttons, filling in forms, reading spreadsheets and navigating menus. Desktop flows fit:

- legacy or on-premises applications with no modern API or connector;
- work that needs mouse clicks, keyboard input or screen reading;
- extracting data from websites, government portals or older database screens;
- organizing, renaming or moving files in local folders.

A desktop flow runs on a machine, and that machine must be available when the flow runs. An **attended** desktop flow needs the user signed in and runs alongside their work. An **unattended** desktop flow runs in the background with nobody signed in.

The two are strongest together. A cloud flow can orchestrate a desktop flow: it watches for an event in the cloud, passes data to the desktop flow to do the work in the legacy application, then carries on with the result.

```mermaid
flowchart TD
    A{"Connector or<br/>API exists?"} -- "Yes" --> B["Cloud flow"]
    A -- "No" --> C{"Work happens<br/>on a screen?"}
    C -- "Yes" --> D["Desktop flow"]
    D --> E{"Anyone<br/>signed in?"}
    E -- "Yes" --> F["Attended"]
    E -- "No" --> G["Unattended"]
```

<details>
<summary><b>Self-check — Cloud flows and desktop flows</b></summary>

1. Invoices must be typed into a 20-year-old accounting application that has no API. Which kind of flow?
2. A flow must run every night at 2 a.m. with no one signed in to the machine. Which kind of desktop flow?
3. A manager wants to decide when to send a status summary, by pressing a button. Which cloud flow type?

Answers: (1) a desktop flow, using RPA; (2) unattended; (3) an instant flow.
</details>

---

## Use cases across Microsoft 365

Power Automate's most common use cases connect the Microsoft 365 tools people already use with approvals and document processing.

### Approvals

The **Start and wait for an approval** action sends a request to one or more approvers and waits for an answer before the flow continues.

| Approval type | What completes it |
|---|---|
| Approve/Reject - Everyone must approve | Every approver approves; one rejection rejects the request |
| Approve/Reject - First to respond | Any one approver's answer |
| Custom responses | Your own options, such as Request more information, waiting for one response or for all |
| Sequential approval | Each approver in a set order, one at a time |

Approvers answer from an actionable email in Outlook, the Approvals app in Microsoft Teams, or the Approvals hub in Power Automate.

### Microsoft Teams, Outlook, SharePoint and Forms

- **Microsoft Teams**: flows can start from Teams events, such as a selected message, and can post messages, send notifications, create channels and create approvals in Teams.
- **Outlook**: an email arriving from a given sender, with a keyword or with an attachment can start a flow that saves the attachment to SharePoint, forwards the email or starts an approval. Flows can also create calendar events and send meeting invitations.
- **SharePoint**: one of the most automated services, because its lists and libraries act as lightweight databases and document stores. A new list item can be routed for approval, have its status updated, and notify the people involved.
- **Microsoft Forms**: a new response can be written to Dataverse or an Excel workbook, confirmed to the person who submitted it, and handled differently depending on the answers.

### Document automation

Document automation reads fields out of documents such as invoices, so nobody has to retype them. An AI Builder document processing model extracts fields such as the invoice number, total, date and vendor name.

```mermaid
flowchart TD
    A["Train model in<br/>AI Builder"] --> B["Document<br/>arrives"]
    B --> C["Process<br/>documents action"]
    C --> D["Fields come back<br/>as data"]
    D --> E["Create records,<br/>send approvals"]
```

You train the model in AI Builder by uploading example documents and tagging the fields to extract. In a cloud flow, the **Process documents** action passes each incoming document, from an email attachment, a SharePoint upload or a Forms submission, to the model. The extracted values then create Dataverse records, update SharePoint lists, start approvals or go to other systems through connectors. AI Builder document processing uses AI Builder credits, which are separate from standard Power Automate licensing.

<details>
<summary><b>Self-check — Use cases</b></summary>

1. A contract needs sign-off from legal and finance, and either one can block it. Which approval type?
2. Any one of three supervisors can approve a time-off request. Which approval type?
3. Supplier invoices arrive as PDF attachments, and their totals must reach Dataverse without retyping. What does the work?

Answers: (1) Approve/Reject - Everyone must approve; (2) Approve/Reject - First to respond; (3) an AI Builder document processing model, called by the Process documents action in a cloud flow.
</details>

---

## Triggers

A trigger is the event that starts a cloud flow, and every cloud flow has exactly one. When it fires, it passes data about the event, such as the email or the form response, into the flow for later actions to use.

Power Automate learns about events in two ways. A **polling** trigger checks the connected system at an interval. A **webhook** trigger is told by the service the moment the event happens.

| Trigger type | Examples |
|---|---|
| Automated | When an email arrives (Outlook), When a new item is created (SharePoint), When a new response is submitted (Forms), When a row is added (Dataverse) |
| Scheduled | Recurrence: interval, frequency, start time, time zone and days |
| Instant | Manually trigger a flow, the Power Apps trigger, For a selected item or message |
| HTTP | When an HTTP request is received: a unique URL any system can call |

An HTTP trigger works over the Hypertext Transfer Protocol (HTTP). Scheduled triggers are not event-driven: they run whatever has happened in connected systems. The Power Apps trigger lets a canvas app start a cloud flow and pass values in.

Many automated triggers support **trigger filters and conditions**. These stop the flow running at all for events that do not meet its criteria, such as emails from the wrong sender, which cuts unnecessary runs.

<details>
<summary><b>Self-check — Triggers</b></summary>

1. A flow must start each time someone submits a feedback form. Which trigger?
2. An external system with no connector must start a flow. Which trigger?
3. A flow should ignore every email except those with attachments, without running for the others. What do you use?

Answers: (1) When a new response is submitted (Microsoft Forms); (2) When an HTTP request is received; (3) a trigger filter or condition.
</details>

---

## Actions, connectors and building blocks

Actions are the tasks a flow performs after the trigger. Every flow has at least one. By default they run in sequence, and each action's output can feed the actions after it. Connector actions, such as Send an email in Outlook or Create item in SharePoint, are the most common.

| Control action | What it does |
|---|---|
| Condition | One true or false test, splitting into Yes and No branches |
| Switch | Compares one value against several cases |
| Apply to each | Runs the same actions once for every item in a collection |
| Do until | Repeats until a condition becomes true |
| Parallel branch | Runs independent actions at the same time |
| Scope and Terminate | Group actions for error handling; end the flow with a status |

Other building blocks:

- **Data operations**, such as Compose, Filter array, Create HTML table and Parse JSON, work on data inside the flow without calling a service.
- **AI Builder actions** process documents, run a prompt to summarize or draft text, analyze sentiment and extract entities.
- **The HTTP action** calls any representational state transfer (REST) API endpoint, for a service with no connector.
- **Dynamic content** is the output of earlier steps, such as the subject of the triggering email. **Expressions** calculate and transform it.

A **connector** packages one service's authentication, endpoints and operations, which are its triggers and actions. A **connection** is the authenticated link, made with the maker's credentials, that the connector uses. Standard connectors, such as Outlook, Teams, SharePoint and OneDrive, come with every Power Automate licence. Premium connectors, such as Dataverse and SQL Server, need a Power Automate Premium or per-flow licence. A **custom connector** wraps your own API as a reusable connector for every maker in the environment.

Cloud flows are built in the cloud flow designer, where triggers and actions are connected cards. Before relying on a flow, run it with the **Test** button, read the run history for each step's data, and use flow checker to catch configuration errors.

<details>
<summary><b>Self-check — Actions</b></summary>

1. Requests must go to one of six queues depending on a Category field. Condition or Switch?
2. A flow gets 40 rows from Excel and must email each person. Which control action?
3. What is the difference between a connector and a connection?

Answers: (1) Switch; (2) Apply to each; (3) a connector packages a service's triggers and actions, and a connection is the authenticated link, made with your credentials, that it uses.
</details>

---

## Using AI to create and modify cloud flows

You can describe an automation in natural language and have AI build the cloud flow. The results are best with the pattern "When X happens, do Y", naming the services and the data that should pass between steps. For example: "When a new item is added to the Service Requests list in SharePoint, send an approval to the support manager in Teams."

The Power Automate plugin for AI coding tools, such as GitHub Copilot CLI and Claude Code, builds and works on flows from a terminal:

- **Create**: it builds the flow from your description and creates it in a stopped state so you review and validate it before turning it on.
- **Modify**: it reads the flow, proposes the change and keeps the rest. For supported edits it shows a preview and keeps a backup.
- **Fix**: for a failed run it suggests a fix, and applies it only once you approve it.

Two rules hold for AI-built flows. AI-generated flows and changes can be wrong, so you review, test and validate them before you publish. The AI acts with your signed-in identity, so your permissions, licensing, connector policies and tenant restrictions all still apply.

> **Current state.** Copilot in the cloud flow designer and Describe it to design it were retired on November 30, 2026. **This does not change the exam answer.** Makers still build and edit flows in the visual designer and from templates. Pick the answer that describes the automation in plain language, then reviews and tests the result before turning it on.

<details>
<summary><b>Self-check — AI for cloud flows</b></summary>

1. Which prompt pattern gives the best AI-built flows?
2. An AI tool builds a flow for you. What state is it in, and why?
3. Can an AI tool use connectors your organization's policies block for you?

Answers: (1) "When X happens, do Y", naming the services and data; (2) stopped, so you review and validate it before turning it on; (3) no, it acts with your identity, so your policies still apply.
</details>

---

## Using AI to create and modify desktop flows

Desktop flows are built in Power Automate for desktop, the Windows application for building, running and managing them. Copilot in Power Automate for desktop:

- generates desktop flow actions from a description;
- adds actions to an existing flow, at the end or under a selected action;
- answers product questions and summarizes actions and subflows.

Copilot does not record browser automation for you. Where a step needs a browser or a user interface (UI), such as signing in to a website, it inserts a **recording placeholder**. You complete each placeholder with the standard recorder, which captures your mouse and keyboard and replaces the placeholder with real actions, or you build the actions by hand. Then you fill in missing parameters, such as a file path, and test.

Before scheduling an unattended desktop flow, test it in attended mode first, watching each action run.

> **Current state.** Creating desktop flows from natural language is a preview feature. **This does not change the exam answer.** Answer from what it does: Copilot drafts the actions, leaves placeholders for screen steps, and you complete, review and test.

<details>
<summary><b>Self-check — AI for desktop flows</b></summary>

1. Copilot drafts a desktop flow that must sign in to a web portal. What does it put where the sign-in steps go?
2. What fills those placeholders?
3. A desktop flow will run unattended every night. What do you do first?

Answers: (1) a recording placeholder; (2) the standard recorder, or actions you build by hand; (3) test it in attended mode, watching each action.
</details>

<!-- dcl:links:practice — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

## 🎯 Test Your Knowledge

Covered the domain? Test yourself with the DataCertLab PL-900 Practice Tests, then use the traps below as your last check.

👉 [Practice on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-practice-tests-k/?referralCode=476A9DB9D3ADC55CD558)

> 💡 **Tip:** Open the link in a new tab to keep these notes open for reference.

Learn → Practice → Review → Improve

<!-- /dcl:links:practice -->

---

## Traps worth carrying into the exam

- **No API and a screen to click: desktop flow.** A connector: cloud flow.
- **Instant flows are started by a person.** A flow reacting to a change is automated.
- **Unattended means nobody is signed in.**
- **Everyone must approve fails on one rejection;** First to respond takes any one answer.
- **Exactly one trigger per flow,** and trigger filters stop unwanted runs before they start.
- **Scheduled triggers ignore events.**
- **Many cases on one value: Switch, not chained Conditions.**
- **Dataverse and SQL Server are premium connectors;** Outlook, Teams and SharePoint are standard.
- **AI-built flows start stopped and must be reviewed and tested.**
- **Copilot leaves placeholders for browser and UI steps;** the standard recorder fills them.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 PL-900 Practice Tests on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-practice-tests-k/?referralCode=476A9DB9D3ADC55CD558) · [🎬 PL-900 video course on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-exam-prep/?referralCode=460CC1C3F4D64A45DBC9) · [← PL-900 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
