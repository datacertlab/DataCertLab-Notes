# Domain 1 — Describe the business value of Microsoft Power Platform

This domain is 5–10 percent of the exam, the smallest of the five. It asks one kind of question again and again: here is a business need, which part of Power Platform delivers that value? Every later domain assumes the vocabulary you learn here, so it pays twice.

The sections follow the exam guide's own order with one move. Connectors come straight after Dataverse, so the choice between a connector and a desktop flow sits next to the desktop flows it is confused with.

---

## What this domain actually asks

**Match the need to the service by the value it gives.** The questions rarely ask what a product is called. They describe a team with a problem and ask which service, or which kind of app or flow, solves it. Learn each service as "the thing you reach for when…", not as a feature list.

**Read for the deciding phrase.** One phrase in the scenario usually settles it. "Customers outside the company" points to Power Pages. "An old desktop application with no API" points to a desktop flow. "More than a spreadsheet" points to Dataverse. "Answers questions in Teams" points to a Copilot Studio agent.

**Low-code does not remove anyone.** Power Apps does not remove IT; IT still governs and secures. Copilot does not remove the maker; it drafts, and a person reviews and decides. An option that says the people disappear is almost always the wrong one.

---

## Power Apps: building the app the work needs

Microsoft Power Apps is a low-code platform to build applications, custom apps that run on any device. Its core value is who builds them: part of the app-building process moves to the people who understand the work best. Teams can often have a first working version in days rather than waiting months for a full development cycle.

That does not take IT out of the picture. Your information technology (IT) team still provides governance, security, data strategy, reusable components and support for complex integrations. What shrinks is the IT backlog. Not every small departmental app, form or workflow needs a professional developer to build it from scratch.

An app built once runs on iOS, Android and Windows devices and in any web browser, with no extra configuration. There is no separate build per device.

There are two kinds of app, canvas apps and model-driven apps, and the exam expects you to pick between them from the scenario.

| | Canvas app | Model-driven app |
|---|---|---|
| Layout | You place every control; complete control over design | Much of the interface is set by the components you add, such as forms, views and dashboards |
| Data | Connects to a very large catalogue of data sources | Needs a data model in Dataverse |
| Best when | The experience is tailored to a specific role, device or task | The process depends on structured data, related records, dashboards, security and consistent forms |
| Typical use | A simple mobile app for frontline staff | Case management, project tracking, sales pipelines |

You do not always choose one. Many organisations use both over the same Dataverse data: a canvas app gives frontline users a simple mobile experience, and a model-driven app gives managers a governed view.

Copilot in Power Apps lets you describe the app you need in everyday language. It builds a starting point, including a Dataverse table with suggested columns and sample data. As you clarify what you need, it updates the app and adjusts the data model. You review and refine; you do not just accept.

> **Trap.** "Pixel-perfect control of every screen" is a canvas app. "Generated from the data model, with forms and views" is a model-driven app. Swap the two and the option looks right while being wrong.

<details>
<summary><b>Self-check — Power Apps</b></summary>

1. A business user builds a working app in Power Apps. What does the IT team still provide?
2. A sales team needs related records, dashboards and consistent forms over structured data. Which kind of app fits?
3. A warehouse team needs a simple, tailored phone app for one task. Which kind of app fits?
4. Does an app built in Power Apps need a separate version for Android and for iOS?

Answers: (1) governance, security, data strategy, reusable components and support for complex integrations; (2) a model-driven app; (3) a canvas app; (4) no, it runs on iOS, Android, Windows and in a browser without extra configuration.
</details>

---

## Power Automate: moving work between steps, systems and people

Microsoft Power Automate is how you automate processes: a cloud-based service for building flows that connect applications and services and take action for you. Its value is strongest when a process has multiple steps, multiple systems and multiple people. An approval that collects a form, notifies a manager, updates a record and files a document is a typical example.

Automation improves four things. Work moves faster, because the next step starts on its own. Accuracy improves, because data is captured once and reused instead of retyped. Visibility improves, because every step can be tracked. Consistency improves, because the same rules apply every time.

There are two kinds of flow to tell apart.

**Cloud flows** run in the cloud and reach services through connectors. A cloud flow can start three ways: automatically when an event happens, such as an email arriving; on a schedule; or on demand when someone selects a button. They are the right choice when work moves between cloud services, apps, approvals and data sources.

**Desktop flows** automate work on a computer's desktop. They use robotic process automation (RPA) to record and replay actions on screen. That makes them the answer for legacy applications that have no application programming interface (API), local files and repetitive screen-based tasks with no modern connector.

You do not have to choose one for a whole process. A cloud flow can receive a request, collect approvals and then trigger a desktop flow to finish the work inside a legacy application.

You can also describe a flow in plain language and have AI draft it. The maker then reviews the steps, connects the services and tests the flow before publishing it.

> **Trap.** "The application has no API" or "only a screen to type into" means a desktop flow. A cloud flow cannot drive a screen, however automatic the option makes it sound.

<details>
<summary><b>Self-check — Power Automate</b></summary>

1. Name the three ways a cloud flow can start.
2. Invoices must be keyed into a 20-year-old desktop application that has no API. Which kind of flow?
3. A process needs a manager's approval in Teams and then an entry in that same legacy application. How do you build it?
4. Copilot has drafted a flow from your description. What happens before it goes live?

Answers: (1) automatically on an event, on a schedule, or on demand from a button; (2) a desktop flow, using RPA; (3) a cloud flow for the approval that triggers a desktop flow for the legacy step; (4) the maker reviews the steps, connects the services and tests it, then publishes.
</details>

---

## Dataverse: one governed home for the data

Microsoft Dataverse is where you organize business data: a single, secure place where your apps, flows, websites and agents share the same business data. Its business value is one trusted, governed place for that data, instead of copies scattered across spreadsheets, shared folders and email attachments. The same record can be used by a Power Apps app, updated by a Power Automate flow, shown on a Power Pages site and referenced by a Copilot Studio agent.

Data lives in tables made of rows and columns, and each column holds one type of data. Dataverse does not start empty. Standard tables such as accounts, contacts, activities and cases come ready to use, and you add custom tables for your own needs.

Dataverse is more than a database. It is a data platform with security, business logic and integration built in.

- **Security** is role-based, so people see only what they are allowed to. Field-level security can restrict a single column. Audit logging tracks changes for compliance.
- **Business rules** such as validation, calculated fields and rollup fields are defined once in Dataverse and enforced whichever app or flow touches the data.
- **Environments and application lifecycle management (ALM)** support come with it.

It also helps AI. Well-organised data in Dataverse lets AI experiences give more relevant answers, trigger the right actions and stay inside your security model.

| | A spreadsheet or simple list | Dataverse |
|---|---|---|
| Structure | Rows and columns | Typed columns, standard and custom tables, relationships |
| Security | Whatever the file's sharing allows | Role-based, down to a single column, with auditing |
| Rules | Rebuilt by whoever uses it | Defined once, enforced for every app and flow |
| Sharing | A copy per team | One record used by apps, flows, sites and agents |

Dataverse gives the most value when an organisation needs more than a simple list or spreadsheet. That phrase is the tell in a scenario.

<details>
<summary><b>Self-check — Dataverse</b></summary>

1. Three teams keep their own copy of the customer list in separate spreadsheets. What value does Dataverse bring?
2. Only the payroll team may see one salary column in a table. Which Dataverse capability does this?
3. A discount rule must apply the same way in an app and in a flow. Where do you define it?
4. Name two standard tables that come ready to use.

Answers: (1) one trusted, governed copy that every app, flow, site and agent uses; (2) field-level security; (3) once, in Dataverse, as a business rule; (4) any two of accounts, contacts, activities and cases.
</details>

---

## Connectors: reaching other services without writing code

Connectors are prebuilt interfaces that let apps, flows and other parts of the platform read data from, write data to and trigger actions in other services. Their value is that you integrate services and data for apps and flows without anyone writing custom API code. Once you sign in, the connector handles the authentication, data formatting and error handling. Power Platform offers a very large catalogue of prebuilt connectors.

| | What it means | Example or rule |
|---|---|---|
| Trigger | An event in the other service that starts a flow | A new email arrives |
| Action | Something your app or flow does | Create a record, send an email |
| Standard connector | Included with most licences | The most widely used services |
| Premium connector | Needs a premium licence | Specialised enterprise services |

No prebuilt connector does not mean no connection. If the service exposes an API, you build a custom connector, which is a wrapper around a representational state transfer (REST) API. You can describe it with an OpenAPI definition or a Postman collection, or start from scratch. If the system has no API at all, only a screen, the answer moves to a desktop flow.

```mermaid
flowchart TD
    B{"Prebuilt<br/>connector?"} -- "Yes" --> C["Use it"]
    B -- "No" --> D{"Has an API?"}
    D -- "Yes" --> E["Custom<br/>connector"]
    D -- "No" --> F["Desktop<br/>flow"]
```

> **Trap.** "Power Platform cannot reach a service without a prebuilt connector" is wrong. A custom connector reaches any service with an API.

<details>
<summary><b>Self-check — Connectors</b></summary>

1. What three things does a connector handle for you once you have signed in?
2. Is "when a file is added to a folder" a trigger or an action?
3. Your company's own web service has an API but no prebuilt connector. What do you build?
4. Are all connectors included with every Power Platform licence?

Answers: (1) authentication, data formatting and error handling; (2) a trigger; (3) a custom connector; (4) no, standard connectors come with most licences and premium connectors need a premium licence.
</details>

---

## Power Pages: taking the process outside the company

Microsoft Power Pages is a low-code software as a service (SaaS) platform for creating, hosting and running business websites that face outward. Its value is a secure way to extend a business process to people outside the company: customers, suppliers and partners. If the users are inside the organisation, you are building an app with Power Apps instead.

A Power Pages site does not keep a separate copy of the data. It reads and writes the same Dataverse tables that your apps, flows and agents use, so a request submitted on the site is the same record staff work on inside.

Not everything on the site is public. Role-based permissions control what each visitor sees. Signed-in users can see their own records and track their requests. Anonymous visitors see only what you choose to show.

The payoff is fewer routine requests, because outside users answer their own questions and finish common tasks themselves. Responses get faster too, because a form submission can trigger a Power Automate flow straight away.

Copilot in Power Pages builds page layouts, forms and site text from a description. When you describe a form, it creates both the form and the Dataverse table that stores what visitors submit.

---

## Copilot and Copilot Studio: help for makers, agents for users

Generative AI creates new content, such as text, data models and code, from patterns learned from large datasets. In Power Platform, it changes how you build. You describe what you want in your own words, Copilot drafts a starting point, and you refine it until it matches.

```mermaid
flowchart TD
    A["You describe it"] --> B["Copilot drafts<br/>a starting point"]
    B --> C["You review<br/>and refine"]
    C -- "not yet" --> B
    C --> D["You test<br/>and publish"]
```

Each Copilot is context-aware: it knows which tool you are in and helps with that tool. In Power Apps it drafts an app and its table. In Power Automate, AI drafts flows from a description. In Power Pages it drafts pages and forms. In Dataverse it suggests tables, columns and relationships, and proposes a structure when you import data from Excel or SharePoint. Whatever it produces is a starting point for human review, not a final decision.

Copilot Studio is different. It is a low-code tool for building your own agents: AI assistants that understand natural language, answer from your data and take action. An agent can:

- answer questions from knowledge in websites, SharePoint documents, Dataverse and custom knowledge bases;
- take action, such as logging a support ticket, by triggering a Power Automate flow;
- hand the conversation to a person when it goes beyond what the agent can handle.

Its value is that it brings together three things that normally live apart: approved knowledge, business data and process automation. Agents go where people already work: Microsoft Teams or Microsoft Copilot for employees, a Power Pages website for customers, and also SharePoint sites and mobile apps. Copilot Studio also builds autonomous agents, which work in the background without waiting to be asked.

| | Copilot in a Power Platform tool | A Copilot Studio agent |
|---|---|---|
| Who uses it | The maker, while building | Employees or customers, after you deploy it |
| What it does | Drafts apps, flows, pages and tables for review | Answers questions, takes actions, escalates to a person |
| Where it lives | Inside the tool you are working in | Teams, Microsoft Copilot, websites, SharePoint, mobile apps |

> **Trap.** Answering and acting are two abilities of one agent, not two kinds of agent. Knowledge lets it answer; an action calls a Power Automate flow to do the work.

<details>
<summary><b>Self-check — Copilot and Copilot Studio</b></summary>

1. Staff want to ask human resources policy questions in Teams and get answers from SharePoint documents. What do you build, and with which tool?
2. The same assistant must also submit a leave request. How does it do that?
3. A maker has AI draft a flow from a description. Is the result ready to publish?
4. What does "context-aware" mean for Copilot in Power Platform?

Answers: (1) an agent, built in Copilot Studio, with SharePoint as a knowledge source and deployed to Teams; (2) by triggering a Power Automate flow as an action; (3) no, it is a starting point the maker reviews, connects and tests; (4) it knows which tool you are in and gives help for that tool.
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

- **Power Apps does not remove IT.** IT keeps governance, security, data strategy and complex integrations. The backlog shrinks; the team does not.
- **Canvas is layout, model-driven is data model.** Full control of every screen is canvas. Interface shaped by forms and views over Dataverse is model-driven.
- **Cloud flows are not only manual.** They start on an event, a schedule or a button.
- **No API means a desktop flow.** An API with no prebuilt connector means a custom connector.
- **Power Pages is for people outside the company,** and it uses the same Dataverse data as everything else.
- **Dataverse security goes down to a single column,** and its rules apply to every app and flow.
- **Not every connector comes with every licence.** Premium connectors need a premium licence.
- **Copilot drafts, people decide.** Treat every Copilot output as a draft to review.
- **Process mining analyses a process; it does not run it.** It is not on the current outline, so treat it as a distractor when the question is about automating work.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 PL-900 Practice Tests on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-practice-tests-k/?referralCode=476A9DB9D3ADC55CD558) · [🎬 PL-900 video course on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-exam-prep/?referralCode=460CC1C3F4D64A45DBC9) · [← PL-900 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
