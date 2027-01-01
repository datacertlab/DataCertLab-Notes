# Domain 3 — Demonstrate the capabilities of Power Apps

This domain is 20–25 percent of the exam. It covers four ways to build with Power Apps, which are canvas apps, model-driven apps, code apps and plan agents, and the AI ways to build them. Most questions describe who is building and what the data needs, then ask which kind of app or which step comes next.

The order follows the guide, with one move: code apps come before plan agents, so all four kinds of app sit side by side before the tool that proposes them.

---

## What this domain actually asks

**Choose the app type by who builds it and what the data needs.** A maker who wants full control of each screen, or data from several sources, builds a canvas app. A process over structured Dataverse data, with forms, views and dashboards, is a model-driven app. A professional developer who needs a custom web framework writes a code app.

**Copilot builds the tables first.** Building an app with Copilot always starts with Dataverse tables and sample data. You refine those by conversation, then Copilot builds the app on top. An option that skips the data step is wrong.

**Know what each plan agent does.** Plan designer is a team of agents, each with one job: the solution as a whole, the processes, the data, and the user experiences.

---

## Canvas apps

You build a canvas app on a blank canvas. You place controls, images, forms and galleries exactly where you want them, connect one or more data sources, and add logic in Power Fx. Canvas apps suit apps built for a specific task, and the maker has complete control over both the interface and the data it connects to.

A canvas app can combine data from a wide variety of Microsoft and third-party sources in one app. It can run in a browser, on iOS and Android through the Power Apps mobile app, and offline where the connection is unreliable. It can also be embedded in SharePoint sites, reports in Power BI (Microsoft's business intelligence (BI) service), model-driven apps and Microsoft Teams. Reusable components keep the design consistent across apps.

There are three ways to start:

- **From blank**: an empty design surface. You choose a responsive, tablet or phone size.
- **From data**: point Power Apps at a Dataverse table, a SharePoint or Microsoft Lists list, an Excel workbook in OneDrive or SharePoint, or a SQL Server or Azure SQL database. You get a working app with browse, detail and edit screens.
- **With Copilot**: describe the app, covered in the AI section below.

The use cases for canvas apps are where a tailored experience matters and data may come from several places. Typical uses are field inspections on a phone, capturing photos, signatures and global positioning system (GPS) locations.

<details>
<summary><b>Self-check — Canvas apps</b></summary>

1. Inspectors need a phone app that captures photos and signatures and works with no signal. Which app type?
2. A team has a SharePoint list and wants an app on it today. What is the fastest way to start?
3. Where can a canvas app be embedded?

Answers: (1) a canvas app, using the Power Apps mobile app and offline mode; (2) create the canvas app from the list, which gives browse, detail and edit screens; (3) SharePoint sites, Power BI reports, model-driven apps and Microsoft Teams.
</details>

---

## Model-driven apps

A model-driven app starts from the data, not the screen. You define the tables, columns, relationships and business logic in Dataverse. Then the app designer assembles the app from the tables, views, forms, dashboards and charts you choose. Much of the layout is set by those components, so the effort goes into the data model rather than the design. You cannot create a model-driven app without a Dataverse data model.

Microsoft's own Dynamics 365 Sales, Customer Service and Field Service are model-driven apps built on Dataverse. They show the use cases the type is built for: complex, related business data at scale, worked on by people in different roles under shared rules.

What you get without designing it:

- A responsive interface that works in browsers and on tablets and phones.
- The forms and views configured in Dataverse, appearing in every app that includes the table.
- Dashboards and charts, with no separate Power BI integration needed.
- Business process flows: guided, stage-based steps across the top of a record, such as lead qualification.
- Dataverse security, including security roles, row-level and column-level security, with no extra app setup.
- An activity timeline on each record for emails, calls, tasks, appointments and notes.
- Offline use through the Power Apps mobile app.

| | Canvas app | Model-driven app |
|---|---|---|
| Starts from | The screen | The Dataverse data model |
| Data | Many Microsoft and third-party sources | Dataverse only |
| Layout | You place every control | Largely set by the components you add |
| Screen sizes | You design for each one | Adapts automatically |
| Business process flows | Not natively supported | Built in |
| Security | Set at the app level | Inherits Dataverse security |

<details>
<summary><b>Self-check — Model-driven apps</b></summary>

1. Sellers need a guided set of stages across the top of each opportunity. Which feature, and which app type has it built in?
2. A model-driven app must hide salary data from most users. Where is that controlled?
3. Can you build a model-driven app on a SharePoint list?

Answers: (1) a business process flow, built into model-driven apps; (2) in Dataverse security, which the app inherits; (3) no, a model-driven app needs a Dataverse data model.
</details>

---

## Code apps

Canvas and model-driven apps cover most needs. Code apps are for requirements the low-code tools cannot meet. A code app is a custom business web app that a professional developer builds in a code-first integrated development environment (IDE) such as Visual Studio Code, with a framework such as React or Vue, and full control over the interface and logic.

Code apps are not built in the Power Apps maker portal. Developers build them locally, keep them in Git, and publish them with the Power Platform command-line interface (CLI). The value is custom code that still runs on the governed platform. A code app:

- calls Power Platform data sources and connectors directly from JavaScript;
- follows the organisation's policies, such as sharing limits, conditional access and data loss prevention;
- packages into solutions and moves through pipelines like any other app.

An admin enables code apps for an environment with an environment setting. People who use a code app need a Power Apps Premium licence.

The use cases are interfaces canvas controls cannot reproduce, and moving an existing React, Angular or Vue web app onto Power Platform without rewriting it.

Do not confuse code apps with the Power Apps Component Framework (PCF). PCF is for building one reusable control, in TypeScript, that goes inside canvas and model-driven apps. A code app is a whole app.

| Approach | Who builds it | When to use it |
|---|---|---|
| Canvas app with Copilot | Citizen developers, business analysts | Task-specific and mobile apps, several data sources |
| Model-driven app with Copilot | Business analysts, makers | Data management and complex processes |
| Power Apps Component Framework | Professional developers | A custom control reused in canvas and model-driven apps |
| Code app | Professional developers | A fully custom web app with platform governance |

```mermaid
flowchart TD
    A{"Custom code<br/>and framework?"} -- "Yes" --> B["Code app"]
    A -- "No" --> C{"Process over<br/>Dataverse data?"}
    C -- "Yes" --> D["Model-driven<br/>app"]
    C -- "No" --> E["Canvas app"]
```

<details>
<summary><b>Self-check — Code apps</b></summary>

1. A development team has a React app and wants it governed by Power Platform without a rewrite. What do they build?
2. Where is a code app built, and how is it published?
3. A team needs one custom slider control in several canvas and model-driven apps. Code app or PCF?

Answers: (1) a code app; (2) locally in a code-first IDE such as Visual Studio Code, published with the Power Platform CLI; (3) the Power Apps Component Framework (PCF).
</details>

---

## Plan agents

Plans in Power Apps, also called Plan designer, is a copilot-first way to design a whole solution. Its use cases are business problems that need several components working together. You describe a business problem in plain language and can attach images, such as a process diagram or a screenshot of a legacy app. Plans then generates a complete solution: Dataverse tables, canvas and model-driven apps, Power Pages sites, Power Automate flows and Copilot Studio agents.

The work is done by plan agents, a team of specialised AI agents, each with one job.

| Plan agent | What it does |
|---|---|
| Solution agent | Ties the plan into one coherent, end-to-end solution |
| Process agent | Maps the workflows, and where flows or Copilot Studio agents should automate steps |
| Data agent | Proposes the Dataverse tables, columns and relationships |
| Experience agent | Decides which canvas or model-driven apps to build and what screens each needs |

A plan is not one-shot. You rate each section, and the agents revise their suggestions. Before the solution is generated, business users check the plan against how work really happens, and the information technology (IT) team reviews security, data access, connectors and governance.

<details>
<summary><b>Self-check — Plan agents</b></summary>

1. Which plan agent proposes the tables and relationships?
2. Which plan agent decides that dispatchers need a model-driven app and drivers a mobile canvas app?
3. What can you attach to a plan request besides text?

Answers: (1) the Data agent; (2) the Experience agent; (3) images, such as a process diagram or a screenshot of a legacy app.
</details>

---

## Building canvas and model-driven apps with AI

Both app types start in the same place, and the first thing Copilot builds is data, not screens. Building an app this way needs a Dataverse database in the environment.

```mermaid
flowchart TD
    A["Start with data,<br/>Create new data"] --> B["Describe what<br/>to track"]
    B --> C["Copilot makes tables<br/>and sample data"]
    C --> D["Refine tables<br/>by conversation"]
    D --> E["Save and<br/>open app"]
```

On the Power Apps home screen, you select Start with data, then Create new data. You describe the information the app should collect, track or show. Copilot creates one or more Dataverse tables, with columns, data types and sample data, so you can see how the app will look with realistic records. In the Create new tables workspace you refine the model by conversation: add or remove columns, change data types, add a related table.

**For a canvas app**, Save and open app makes Copilot build the app on those tables: a browse screen, a detail screen and an edit screen. That is a complete create, read, update and delete (CRUD) app. In Power Apps Studio you keep refining by conversation, adding screens, changing styling or configuring navigation.

**For a model-driven app**, you choose Model-driven app from the Save and open app menu. Copilot generates the tables, columns and relationships, then builds an app with forms, views and navigation for them. You customise it in the model-driven app designer, for example adding tables or configuring dashboards. A model-driven app is built from pages:

- **Dataverse table**: the most common page type.
- **Dashboard, web resource and navigation link**: for dashboards, embedded web content and links.
- **Custom page**: a canvas-style page you build yourself.
- **Generative page**: you describe the page in natural language, and the app agent builds it.

<details>
<summary><b>Self-check — Building apps with AI</b></summary>

1. What does Copilot create before it builds any screens?
2. Where do you change the generated tables before the app is built?
3. You want Copilot's result as a model-driven app rather than a canvas app. Where do you choose that?
4. A maker describes a page and an agent builds it inside a model-driven app. Which page type is that?

Answers: (1) Dataverse tables with columns, data types and sample data; (2) in the Create new tables workspace, by conversation with Copilot; (3) from the Save and open app menu; (4) a generative page.
</details>

---

## The vibe experience

The guide names creating AI-powered apps by using the new vibe experience in Power Apps. You describe your business needs in natural language, and AI builds a complete solution: the plan, the data model, the business logic and the interface. All of it lives in one workspace, so a change to the plan, data or app is reflected in the other two. It is aimed at business analysts, citizen developers and professional developers who want a line-of-business app quickly.

> **Current state.** Microsoft is retiring Power Apps Vibe at the end of 2026, and makers move its apps to Copilot Studio or Copilot Cowork. **This does not change the exam answer.** The vibe experience is named in the current exam guide. Answer from what it does: one AI workspace where plan, data and app are built together from a description.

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

- **Model-driven layout comes from components, not from placing controls.** Full control of each control is canvas.
- **No Dataverse, no model-driven app.**
- **Business process flows are built into model-driven apps,** not canvas apps.
- **Code apps are built outside the maker portal,** in a code-first IDE, and published with the CLI.
- **A single reusable control is PCF; a whole custom app is a code app.**
- **Copilot builds tables before screens,** and needs a Dataverse database.
- **Model-driven or canvas is chosen at Save and open app.**
- **A custom page you build; a generative page an agent builds.**
- **Plan designer is a team of agents,** each with one job, and its plan is iterated and reviewed before anything is generated.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 PL-900 Practice Tests on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-practice-tests-k/?referralCode=476A9DB9D3ADC55CD558) · [🎬 PL-900 video course on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-exam-prep/?referralCode=460CC1C3F4D64A45DBC9) · [← PL-900 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
