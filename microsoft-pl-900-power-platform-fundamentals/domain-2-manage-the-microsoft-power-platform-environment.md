# Domain 2 — Manage the Microsoft Power Platform environment

This domain is 20–25 percent of the exam. It has two halves. The first is Dataverse as a data platform: tables, columns, relationships, forms, views and the logic that runs on them. The second is running the platform: environments, the security model, privacy and accessibility, monitoring, and moving solutions from development to production.

The questions are mostly about choosing the right building block. Which kind of relationship, which form, which role, which environment, which tool for the job. Learn the names precisely, because the wrong options are usually the neighbouring name.

---

## What this domain actually asks

**Name the building block exactly.** A quick view form and a quick create form are different things. So are a lookup column and a choice column, and a public view and a personal view. Most wrong options in this domain are a real feature placed in the wrong spot.

**Know what governs what.** Security roles decide what a person can do and see. Data loss prevention policies decide which connectors an app or flow can combine. Environments decide where things live and who can reach them. When several data policies apply, the most restrictive one wins. Environment Admin is the full admin role only where there is no Dataverse; with Dataverse, it is System Administrator.

**Follow the solution.** You build in an unmanaged solution in a development environment. You deploy it as a managed solution to test and production, and a pipeline does the moving. Nothing is built directly in production.

---

## Dataverse against a traditional database

Traditional databases, relational systems such as SQL Server or Oracle Database, store tables of rows and columns too. The difference is how much they leave to you. Administrators design the schema, plan indexing and keep referential integrity by hand. Security is typically custom scripts, stored procedures and manually set permissions. Building an app on it usually needs professional developers to write queries, application programming interfaces (APIs) and user interfaces.

Dataverse builds those things in. Its tables carry rich metadata, predefined relationships and business logic. Role-based access control, row-level restrictions and column-level security come out of the box. It scales automatically without manual tuning. And because it supports low-code and no-code development through Power Apps, business users can build apps on it.

Dataverse sits on the Common Data Model (CDM), a standardised schema with predefined definitions for common business concepts such as accounts, contacts, products and cases. Microsoft products share it, so data created in one application can be used in another without transformation. Between traditional systems, the same job often needs a custom extract, transform, load (ETL) pipeline.

Dataverse also grounds AI. Business data stored there is available as knowledge for agents built in Copilot Studio. The Dataverse Model Context Protocol (MCP) server lets agents query that data conversationally instead of through a custom API integration.

---

## Tables, columns and relationships

A table is the primary building block for storing data. Each row is one record, and each column is one attribute of it. Dataverse comes with standard tables aligned to the Common Data Model, such as Account, Contact, Opportunity and Case, ready to use. You create custom tables for business data the standard ones do not cover.

A table carries more than rows and columns. It also holds its relationships, the forms used to enter data, the views that list records, charts and dashboards, and business rules and Power Fx logic.

Each column has a name, a data type and optional validation rules. Four types come up repeatedly:

- **Choice**: a predefined list of options, such as a status of Active, Inactive or Pending.
- **Lookup**: a reference to a row in another table. This is how relationships are built.
- **Formula**: a value computed automatically from other columns with Power Fx.
- **File and image**: binary data such as attachments, photos and documents.

Relationships connect tables so that a record in one can reference a record in another. Dataverse has two kinds.

| | One-to-many (1:N) | Many-to-many (N:N) |
|---|---|---|
| Shape | One parent row, many child rows | Many rows on each side |
| Example | One account, many contacts | Employees and projects |
| How Dataverse builds it | A lookup column on the child table | An automatically created intersect table |

A many-to-one relationship is not a third kind. It is a one-to-many relationship seen from the child's side.

<details>
<summary><b>Self-check — Tables, columns and relationships</b></summary>

1. A table must record which of five fixed regions a customer belongs to. Which column type fits?
2. Each order must point to the customer who placed it. Which column type, and which relationship?
3. Students take many courses and courses have many students. How does Dataverse store the links?
4. Name two standard tables you get without building anything.

Answers: (1) a choice column; (2) a lookup column on the order table, giving a one-to-many relationship from customer to orders; (3) in an automatically created intersect table for a many-to-many relationship; (4) any two of Account, Contact, Opportunity and Case.
</details>

---

## Forms and views

Forms are how a model-driven app shows one record. Views are how it lists many.

| Form type | What it is for |
|---|---|
| Main | The main interface for viewing and working with a record |
| Quick create | A basic form for adding a new record fast |
| Quick view | Sits inside a main form and shows a related row through a lookup, without leaving the form |
| Card | A compact form used in views, suited to mobile devices |

A view controls which records and columns appear in a list. There are three types. A personal view belongs to one user and stays private unless they share it. A public view is general-purpose: every app user can open it from the view selector, and it can appear in a subgrid on a form or as a list on a dashboard. A system view is a special view the application depends on. It exists for system tables or is created automatically with a custom table, and a system administrator or system customizer edits it.

<details>
<summary><b>Self-check — Forms and views</b></summary>

1. On a case form, staff want to see the customer's phone number and email without opening the customer record. Which form type?
2. Sales staff want to add a new contact in a few seconds while on a call. Which form type?
3. A manager builds a list of their own overdue tasks. Who else can see it by default?

Answers: (1) a quick view form; (2) a quick create form; (3) nobody, because it is a personal view until they share it.
</details>

---

## Business logic: business rules, Power Fx and flows

Dataverse gives you several places to put logic, and the point of all of them is the same. The rule is enforced consistently, whichever app or tool touches the data.

**Business rules** are the most accessible option. You build conditions and actions in a visual, no-code designer, and they run when a record is created or updated. A business rule can set a column's value, make a column required or optional, show or hide a column, show an error or warning, and stop a record being saved when the data is invalid. A rule defined on the table applies in both canvas and model-driven apps that use the table. Not every action works in canvas apps, though: show or hide, lock or unlock, and recommendations work only in model-driven apps.

**Power Fx** is the low-code formula language of Power Platform. You write it in an Excel-like formula bar, and formulas recalculate automatically the way a spreadsheet does. It started in canvas apps and is now part of Dataverse. A formula column uses it to calculate a value, built much as you would build an Excel formula. It also lets makers write reusable logic that runs on the server, beyond what business rules can do.

**Power Automate** takes over when the logic crosses application boundaries: sending an email, creating a record in another system or running a multi-step approval. Automated cloud flows run when a Dataverse record is created, updated or deleted. Instant flows are started by a user, for example from a Power Apps form or a Teams message. Scheduled flows run on a timetable.

| | Business rule | Power Fx | Power Automate flow |
|---|---|---|---|
| Built with | Visual, no-code designer | Excel-like formulas | Flow designer with connectors |
| Good for | Set, require, show, hide or validate a column | Calculated values and logic beyond rules | Email, other systems, approvals |
| Reach | The table, in apps that use it | Columns, apps and server-side logic | Across apps and services |

```mermaid
flowchart TD
    A{"Leaves<br/>Dataverse?"} -- "Yes" --> B["Flow"]
    A -- "No" --> C{"Column<br/>rule?"}
    C -- "Yes" --> D["Business<br/>rule"]
    C -- "No" --> E["Power Fx"]
```

<details>
<summary><b>Self-check — Business logic</b></summary>

1. A discount column must be required whenever an order is over a set value, in every app. What do you build?
2. When a case is closed, the customer must get an email. What do you build?
3. A total column must always equal quantity times unit price. Which column type?
4. A business rule hides a column. Does that action work in a canvas app?

Answers: (1) a business rule on the table; (2) an automated cloud flow in Power Automate; (3) a formula column using Power Fx; (4) no, show and hide work only in model-driven apps.
</details>

---

## Building tables with Copilot

The guide asks how AI helps you create and edit tables, columns and relationships. In the Power Apps maker portal, you select Tables, then Start with Copilot, and describe the data you want to track in plain language. Copilot generates a draft table with suggested column names, data types and sample data, and can create relationships along with the tables.

The draft is a starting point. You refine it by carrying on the conversation, for example asking Copilot to add a required column, change a column's type or relate the table to another one. Describe an association, such as "each employee completes many courses and each course has many employees", and Copilot suggests the relationship type and proposes the intersect table. When you are happy, you save, and the table is available across the environment.

Copilot also helps when data arrives from outside. When you import a spreadsheet or connect an external source, it analyses the incoming structure and suggests how to map it to existing Dataverse columns.

---

## Environments

An environment is a container for an organisation's business data, apps, flows, agents and other resources. You use environments to separate resources by role, security need, audience or development stage, most often development, test and production.

Three facts about every environment carry a lot of exam weight:

- It belongs to one Microsoft Entra tenant, and only users in that tenant can reach its resources. It is also bound to one geographic location.
- It has zero or one Dataverse database, never more.
- An app in an environment can connect only to data sources deployed in the same environment.

| Type | What it is for | Points to remember |
|---|---|---|
| Production | Permanent work the organisation depends on | Needs available database capacity to create |
| Default | Created automatically for each tenant; experimentation | Every new Power Apps user is added as a maker; no backup guarantees; not for production |
| Sandbox | Development and testing, apart from production | Can be copied and reset |
| Trial | Short-term testing | Expires after a short period |
| Developer | One person's own development | Owner only; no security groups |

> **Current state.** Microsoft is changing two environment types. Unmanaged developer environments are deprecated, and the developer type continues only as a managed developer environment. Dataverse for Teams environments are deprecated too. **This does not change the exam answer.** Learn the developer environment as the training describes it: personal, for one owner. Dataverse for Teams is not named in the current outline, so treat it as a distractor.

**Managed Environments** is a suite of premium governance capabilities you switch on for an environment of any type. It is not an environment type of its own. With it, admins can:

- limit how widely makers share canvas apps;
- get weekly usage insights on the most-used apps, the most active makers and inactive resources;
- enforce solution checker, so solutions that break best-practice rules are blocked before deployment;
- route makers to their own developer environments instead of the shared default environment;
- group environments and apply the same policies across the group.

<details>
<summary><b>Self-check — Environments</b></summary>

1. A team wants to test a new version safely and be able to reset the environment afterwards. Which type?
2. Why should you not build a business-critical app in the default environment?
3. Can one environment hold a Dataverse database for sales and another for service?
4. An admin wants to stop makers sharing canvas apps with the whole organisation. What do they turn on?

Answers: (1) a sandbox environment; (2) it is for experimentation, every maker is in it, and it has no backup guarantees; (3) no, an environment has at most one Dataverse database; (4) Managed Environments, and its limit-sharing control.
</details>

---

## The security model

Security in Power Platform works in layers. First Entra ID establishes who you are. Then security roles decide what you can do and see. Finally, data policies decide which connectors your apps and flows may combine.

```mermaid
flowchart TD
    A["Sign in with<br/>Entra ID"] --> B["MFA and<br/>conditional access"]
    B --> C["Security roles:<br/>what you can do"]
    C --> D["Data policies:<br/>which connectors"]
```

**Sign-in.** Microsoft Entra ID is the identity platform for Power Platform, shared with Microsoft 365, Azure and Dynamics 365. It supports multifactor authentication (MFA), which asks for a second factor as well as the password. Conditional access policies add rules based on context, such as requiring MFA outside the corporate network.

**Security roles.** After sign-in, role-based access control (RBAC) decides what a user can do. A security role is a collection of privileges. Access is controlled at the environment level, the app level and, where there is Dataverse, the record level. A user can hold several roles, and their effective permissions are the union of them all. Predefined roles follow the principle of minimum required access.

| Role | Where it applies | What it gives |
|---|---|---|
| Environment Admin | Environments without Dataverse | Every administrative action |
| Environment Maker | Any environment | Create apps, connections and flows; no data access |
| System Administrator | Environments with Dataverse | Full admin privileges |
| System Customizer | Environments with Dataverse | Create or update tables, with Environment Maker |

A tenant-level role such as Power Platform administrator does not by itself grant access to Dataverse data. That needs the System Administrator role in the specific environment.

**Data loss prevention policies.** The admin center now calls them data policies. They control how data flows between connectors in apps and flows. Each connector goes into one of three groups: Business, Non-business or Blocked. An app or flow cannot move data between connectors in different groups, and Blocked connectors cannot be used at all within the policy's scope. Policies can be set for the whole tenant or for one environment. When several apply to the same environment, they are evaluated together and the most restrictive classification wins.

**Encryption and AI governance.** Data is encrypted at rest with Microsoft-managed keys by default, and you can supply customer-managed keys for Dataverse. Data in transit is protected with Transport Layer Security (TLS). Admins also control which users and environments can use Copilot features, and which external AI models agents can use.

<details>
<summary><b>Self-check — Security model</b></summary>

1. An environment has a Dataverse database. Which role gives a user full admin rights in it?
2. A maker can create flows but cannot see any records. Which role do they probably hold?
3. A tenant policy classes a connector as Business and an environment policy classes it as Blocked. Can a flow in that environment use it?
4. A user holds two security roles. What are their effective permissions?

Answers: (1) System Administrator; (2) Environment Maker; (3) no, the most restrictive classification wins; (4) the union of both roles.
</details>

---

## Data privacy and accessibility

Power Platform supports privacy and compliance with a few named resources. The Microsoft Trust Center is the central hub for Microsoft's security, privacy and compliance commitments, with audit reports and certifications. The Service Trust Portal explains how Power Platform supports particular regulatory frameworks.

Data residency comes from environments. An environment targets a geographic region, and the Dataverse data in it stays in that region.

A person can ask for their data to be found, exported or deleted. This is a data subject request (DSR). Admins follow the guidance for the product that stores the data, and Dataverse has its own guidance for this.

Microsoft Purview holds activity logs for Power Apps, Power Automate, Power Pages, Copilot Studio, Dataverse, connectors and admin actions. Security and compliance teams use them to investigate unusual activity, prove an audit trail and track configuration changes.

For accessibility, canvas apps support keyboard navigation and screen readers. The Accessibility checker in Power Apps Studio finds accessibility issues, including screen-reader and keyboard problems, and explains each one with a suggested fix. Across the platform, Microsoft targets conformance with the Web Content Accessibility Guidelines (WCAG).

---

## Monitoring and analytics

Each monitoring tool answers a different question, so match the tool to the person asking.

| Tool | Who uses it | What it shows |
|---|---|---|
| Monitor in the Power Platform admin center | Admins and makers | Operational health of apps, flows and agents, from daily logs, not real time |
| Live monitor | A maker | The stream of events in one app session, to troubleshoot it |
| Dataverse and tenant-level analytics | Admins | Adoption and usage across the organisation and its environments |
| Monitor page in Copilot Studio | Agent makers | Key metrics and usage for one agent |

Managed Environments add one more: weekly usage insights emailed to admins.

---

## Application lifecycle management with pipelines

Application lifecycle management (ALM) is managing an app's whole journey: design, development, testing, deployment, maintenance and retirement. In Power Platform it is built on solutions. A solution is a container that packages an app's components, such as tables, apps, flows, agents and environment variables, into one unit you can deploy.

Solutions come in two kinds. You build in an unmanaged solution in a development environment. You deploy a managed solution to test and production, and you cannot edit components directly inside it. A typical setup has three environments: development, test and production. The rule that ties it together is simple: never develop directly in production.

Moving solutions by hand, exporting and importing between environments, is slow, error-prone and hard to audit. Pipelines in Power Platform automate it inside the product, in a way that is approachable for makers, admins and developers alike.

```mermaid
flowchart TD
    A["Development<br/>(unmanaged)"] --> B["Test<br/>(managed)"]
    B --> C["Production<br/>(managed)"]
```

An admin sets up the pipeline: a host environment plus the environments for each stage. Makers then deploy from their development environment through a guided interface. The pipeline validates the solution against the target first, catching problems such as missing dependencies. Every deployment is logged in the host, so you can see what was deployed, when and by whom. A pipeline carries the solution and its configuration, such as environment variables, but not the data in Dataverse tables. Apart from developer environments and the host, every environment in a pipeline must be a Managed Environment.

Two features handle sensitive targets. With delegated deployments, a stage runs as a service principal or the stage owner, so makers can deploy to production without having access to it. An approval gate holds the deployment until a named approver approves it.

Environment variables hold settings that differ between environments, so the same solution moves from development to production without manual changes. Teams with their own DevOps practice can extend pipelines with Power Platform Build Tools for Azure DevOps or GitHub Actions for Power Platform.

<details>
<summary><b>Self-check — ALM with pipelines</b></summary>

1. Which kind of solution do you deploy to production, and why?
2. A pipeline moves a solution to test. Do the customer records in development go with it?
3. Makers must deploy to production without having access to it. Which pipeline feature?
4. An API address differs between test and production. How does the solution handle it?

Answers: (1) a managed solution, because its components cannot be edited directly there; (2) no, solutions do not carry Dataverse table data; (3) delegated deployments, optionally with an approval gate; (4) with an environment variable.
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

- **One-to-many uses a lookup column; many-to-many uses an intersect table.** Many-to-one is the same relationship seen from the child.
- **Quick view shows a related record; quick create adds a new one.**
- **Some business rule actions are model-driven only:** show or hide, lock or unlock, recommendations.
- **Business rules stay inside Dataverse.** Email, other systems and approvals are flows.
- **The default environment is not for production.** Every maker is in it, and it has no backup guarantees.
- **An environment has at most one Dataverse database,** and its apps reach only data sources in the same environment.
- **Managed Environments is a set of features, not an environment type.**
- **Environment Maker cannot see data.** Creating tables needs System Customizer as well.
- **Environment Admin is for environments without Dataverse;** System Administrator is the full admin role with Dataverse.
- **A tenant admin role does not open Dataverse data.**
- **Data policies decide connectors, not records.** The most restrictive policy wins.
- **Pipelines move solutions, not data.** Production gets a managed solution, never direct development.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 PL-900 Practice Tests on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-practice-tests-k/?referralCode=476A9DB9D3ADC55CD558) · [🎬 PL-900 video course on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-exam-prep/?referralCode=460CC1C3F4D64A45DBC9) · [← PL-900 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
