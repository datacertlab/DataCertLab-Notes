# Domain 1 — Create a foundation for intelligent applications

This domain is 25–30 percent of the exam. It covers two jobs that come before any app exists: designing the solution, and building the data model it stands on.

Most questions describe a business, state one or two requirements and ask what you should recommend or configure. The sections follow the guide's order. The first half chooses components, environments and a deployment route. The second half builds tables, columns, relationships, views, forms and security in Dataverse.

---

## What this domain actually asks

**Match the requirement to the component before you think about features.** Who uses it, what data it holds, whether a person or the system acts, and whether people use natural language will rule out most options.

**Know which choices are permanent.** Table ownership, a schema name and a column's data type are fixed once you save. So is a publisher prefix once items use it. Questions often ask what you must decide at the start.

**Look for the step that is missing.** Many scenarios describe a setup that is nearly right. Auditing is on for the table but not for the environment. A column is secured but nobody has a profile. A solution is ready but its base solution isn't installed. The answer is the missing half, not a different feature.

---

## From requirements to components

**Analyze requirements to identify components and options for implementation by asking four questions.** Who uses it? What data is involved? Is the process human-driven or automated? Does it involve natural language?

| Requirement | Component | The separator |
|---|---|---|
| Focused task, often on a phone, with a precise layout | Canvas app | You design the screen |
| Many related records, such as case management | Model-driven app | Generated from the data model |
| Customers, partners or the public need access | Power Pages | External-facing site with secure sign-in |
| Logic across services that have connectors | Cloud flow | Cloud flows run without a person |
| An application with no API | Desktop flow | Works through the application itself |
| Questions in natural language, or work without constant human input | Copilot Studio agent | Conversation or autonomy |

When a process needs a human decision, use approvals, which are built into Power Automate. They give a structured step where a person responds, so you don't need a custom screen for it.

Two AI options are easy to confuse. A **document processing model** pulls fields out of invoices, receipts, forms and images. A **prompt** generates, classifies, summarises or translates text. If the requirement is "get the total from each scanned invoice", you want the model.

Store data that apps, flows and agents share in Dataverse. It is the common foundation, so no component needs its own copy.

Some processes mix people and agents. In an agent-assisted process, the agent handles the routine steps and escalates to a person only when the situation needs judgement.

<details>
<summary><b>Self-check — Components</b></summary>

1. Suppliers outside your company must check the status of their orders. Which component?
2. A finance tool from the 1990s has no API. What automates data entry into it?
3. Inspectors record one form per visit on a phone, and the layout must match a paper form. Which app type?

Answers: (1) Power Pages, because the users are external; (2) a desktop flow; (3) a canvas app, because you control the layout.
</details>

---

## Start with a plan

**Plans turns a description of a business problem into a proposed solution.** You describe the use case in natural language, and you can add images such as a process diagram or a screenshot of an old app. Your environment must include a Dataverse database.

Three agents work in turn, and you review each result before the next begins.

```mermaid
flowchart TD
    A["Describe the<br/>business problem"] --> B["Requirement Agent:<br/>roles and needs"]
    B --> C["Data Agent:<br/>tables and<br/>relationships"]
    C --> D["Solution Agent:<br/>apps, flows,<br/>agents"]
    D --> E["Save the plan<br/>and its tables"]
    E --> F["Create the<br/>apps and flows"]
```

Write the prompt around the business problem and the people involved, not just the technology you want. "Employees submit leave requests and managers approve them" works better than "build a canvas app with a form".

Nothing can be created until you save the plan and its tables. Saving stores the plan in a solution, which makes it ready to move between environments later. You can then replace a proposed app with an existing one, or add an existing app to the plan.

Two proposals have conditions. A Power Pages site needs the System administrator role and permission to register an app in Microsoft Entra. A business intelligence (BI) dashboard in Power BI can be recommended, but connecting a report with the plan's context isn't supported.

Several makers can open a plan together, but only one can edit at a time. A co-owner can use, edit and share the plan but can't delete it or change its owners. For someone without access to Power Apps, export the plan to PDF.

<details>
<summary><b>Self-check — Plans</b></summary>

1. The technology proposal looks right, but you can't create the app yet. What is missing?
2. Which agent proposes the columns and relationships?
3. A director without Power Apps access wants to review the requirements. What do you send?

Answers: (1) you haven't saved the plan and its tables; (2) the Data Agent; (3) a PDF export of the plan.
</details>

---

## Built-in agents

**Evaluate built-in agents before you build one.** Microsoft supplies some capabilities ready to use, and a question often turns on whether a custom agent is needed at all.

| Option | What it does | Choose it when |
|---|---|---|
| Form fill assistance | Suggests column values that the user reviews and accepts | Data entry is slow |
| Natural language grid and view search | Finds, filters and sorts records | Users struggle with filters |
| Managed agent in Copilot Studio | Prebuilt agent you install, connect and configure | A common business scenario already has one |
| Autonomous agent in the agent feed | Works on its own and posts tasks for review | People should supervise, not do, the work |
| App assistant agent | Adds custom topics and knowledge inside the app | Users ask questions in the app's chat |
| Agent on a Power Pages site | Answers visitors on an external site | Customers need self-service |

The first two are part of model-driven apps and are distinct from custom agents you build in Copilot Studio.

Autonomous agents and app assistant agents are easy to swap by mistake. The **autonomous agent** does work and puts tasks in the agent feed, where users review results or step in. The **app assistant agent** supports conversation.

A few conditions decide questions here. Agent supervision is available only in model-driven apps, not canvas apps. By default, only the System Administrator and System Customizer roles can use the agent feed. An app assistant agent is associated with the app when you save and publish the app. Removing an agent from an app leaves it in the environment. On a Power Pages site, you assign web roles to control who can use the agent.

<details>
<summary><b>Self-check — Built-in agents</b></summary>

1. Sales staff can't see the agent feed in a model-driven app, but administrators can. Why?
2. You configured an app assistant agent, and users don't have it. What do you do?
3. Users want to type "open orders over 5,000 from last month" above a grid. Do you need a custom agent?

Answers: (1) the feed is limited to the System Administrator and System Customizer roles by default; (2) save and publish the app; (3) no, natural language grid and view search does this.
</details>

---

## Extensibility options

**Recommend extensibility options only when the built-in ones fall short, and pick the one that matches the gap.** Ask what is missing: a connection, logic, a control or a model.

```mermaid
flowchart TD
    A["API, no<br/>connector?"] --> B["Yes: custom<br/>connector"]
    A --> C["No: new<br/>control?"]
    C --> D["Yes: code<br/>component"]
    C --> E["No: rule in<br/>every app?"]
    E --> F["Yes: plug-in;<br/>no: form script"]
```

A **custom connector** is a wrapper around a Representational State Transfer (REST) API for a service that has no prebuilt connector. Once built, it is available in Power Apps, Power Automate and Copilot Studio. If the API is private to your network, connectivity goes through an on-premises data gateway.

The **Power Apps component framework** lets developers create code components for both model-driven and canvas apps. A component can replace a column's standard control on a form, for example with a slider.

For logic, try the declarative options first, such as a business rule. Move to code when they don't meet the need.

| Option | Where it runs | Use it for |
|---|---|---|
| Plug-in | On the server, when a Dataverse data operation raises an event | Complex or transactional rules that hold whichever app writes the data |
| JavaScript | In a model-driven app's form | Form behaviour beyond business rules and Power Fx |
| Custom API | In the Dataverse API | One named business operation that flows or external systems call |

A **synchronous** plug-in makes the data operation wait until its code finishes. An **asynchronous** plug-in runs after the operation finishes, so users don't wait for it.

Two options cover data and AI. A **virtual table** shows data from an external system as a Dataverse table without copying it. **Bring your own model** connects a prompt to a model deployed in Azure AI Foundry when the built-in models don't suit a specialised need.

<details>
<summary><b>Self-check — Extensibility</b></summary>

1. A credit check must run whenever an order is saved, from any app or import. Which option?
2. Makers want to call a partner's REST API from apps and flows. Which option?
3. Users complain that saving is slow since a plug-in was added. What could change?

Answers: (1) a plug-in, because it runs server-side whichever app writes the data; (2) a custom connector; (3) register it to run asynchronously if the user doesn't need its result before the save completes.
</details>

---

## Environment types

**Recommend environment types by who depends on the environment and what you need to do to it.**

| Type | Use it for | Watch for |
|---|---|---|
| Production | Permanent work that people depend on | Can't be reset |
| Sandbox | Development and testing, with copy and reset | Reset deletes everything in it |
| Developer | One person building and testing | Can't run or share production apps |
| Trial | Short-term testing | Expires after 30 days |
| Default | Exploration and light personal use | Everyone is a maker; no backup guarantees |

The **default environment** causes the most trouble. Every new Power Apps user is added to its maker role automatically. It gives no backup guarantees, it shouldn't hold production workloads, and you can't delete it.

Only a sandbox can be reset. A reset permanently deletes components such as canvas apps, flows, custom connectors and connections. You can change an environment from production to sandbox or from sandbox to production. In administration mode, only users with the System Administrator or System Customizer role can sign in.

Each environment has zero or one Dataverse database. It is bound to a geographic location, and so is everything you create in it.

**Managed Environments** isn't another type. It is a set of premium governance capabilities that admins can use with any type of environment.

For a deployment route, keep at least one test environment separate from development and production. Check versions across regions too: you can't reliably import a solution into an environment on an older version than its source.

> **Currency note.** Microsoft is retiring Dataverse for Teams environments and unmanaged developer environments. The developer type itself continues as a managed environment. This doesn't change the exam answer: a developer environment is still the single-user choice.

<details>
<summary><b>Self-check — Environments</b></summary>

1. A business-critical app runs in the default environment. What do you recommend, and why?
2. A test environment must be cleared for a new project. What must its type be?
3. Admins want sharing limits and usage insights on an existing sandbox. Do they need a new environment type?

Answers: (1) move it to a production environment, because the default one gives no backup guarantees and isn't for production workloads; (2) sandbox; (3) no, they turn on Managed Environments for it.
</details>

---

## Solutions and ALM strategy

**Build in an unmanaged solution and deploy a managed one.** That sentence answers a large share of the questions on deploying a Microsoft Power Platform solution and its application lifecycle management (ALM) strategy.

| | Unmanaged solution | Managed solution |
|---|---|---|
| Used in | Development | Test, production and other downstream environments |
| Editing | Components can be changed | Not directly; add the component to an unmanaged solution first |
| Export | Yes, as managed or unmanaged | Can't be exported |
| Deleting it | Removes only the container; customisations stay | Removes its customisations and the data in its custom tables |

You can't import a managed solution into the environment that holds its unmanaged original, so testing needs a separate environment. Solutions don't contain business data either, so records have to move another way.

### Set the solution up well

Create your own publisher rather than use the default one. Its prefix helps avoid naming collisions. Set the prefix before you create anything, because names can't be changed afterwards.

When you add a table to a solution, ask whether the target already has it. If it does, add only the objects you changed. If it doesn't, include all objects, or the import fails with a missing dependency error. A solution that requires a base solution can't be installed until that base is there.

### Choose the import action

```mermaid
flowchart TD
    A["Delete<br/>dropped<br/>parts?"] --> B["No:<br/>Update"]
    A --> C["Yes: keep<br/>old version<br/>for now?"]
    C --> D["No:<br/>Upgrade"]
    C --> E["Yes: Stage<br/>for Upgrade"]
```

**Upgrade** is the default. It deletes components that aren't in the newer version. **Stage for Upgrade** delays that deletion, so both versions sit side by side while you migrate data. **Update** leaves the missing components in place. A **patch** contains only additions and edits for a parent solution and can't delete components.

### Layers

All unmanaged solutions in an environment share a single unmanaged layer. When managed solutions change the same component, model-driven apps, forms and site maps are merged. For every other component, the top layer wins.

### Pipelines

Pipelines let makers deploy from the development environment without exporting files. They run from an unmanaged solution, not from the default solution, a managed solution or a target environment, and they deploy it as managed. Each run checks the solution against the target first, so missing dependencies appear before deployment. Connections, connection references and environment variables are deployed too.

The same artifact passes through the stages in order, so nobody can skip quality assurance (QA) with a late change. Pipelines can't deploy to a different tenant. Use Azure DevOps or GitHub for that.

### Values that change between environments

| Component | Holds | Example |
|---|---|---|
| Environment variable | A value that differs in each environment | A SharePoint site and list |
| Connection reference | A pointer to the connection for a connector | The account a flow uses for SharePoint |

With these, the app or flow moves without being modified. An environment variable's current value is used even when it has a default; the default applies only when there is no current value. Remove the current value before export, and the import asks for a new one. A variable of type Secret needs Azure Key Vault set up.

Import a custom connector in its own solution, before the connection references or flows that use it.

Before you export, run **solution checker** on the unmanaged solution. It is a static analysis against best practice rules. A clean report doesn't guarantee that the import will succeed.

<details>
<summary><b>Self-check — Solutions</b></summary>

1. Version 2 of a solution no longer has a column, and production should lose it too. Which import action?
2. A flow must use a different SharePoint site in test and production. What do you add to the solution?
3. Someone deletes the unmanaged solution in development. Are the tables gone?
4. A maker wants to pipeline a solution to a subsidiary's tenant. What do you recommend?

Answers: (1) Upgrade; (2) environment variables for the site and list; (3) no, only the container is deleted; (4) Azure DevOps or GitHub, because pipelines stay in one tenant.
</details>

---

## Tables and the data workspace

**Use the data workspace to create and edit tables, connect them and see them as a diagram.** You can start with Copilot, a SharePoint list, an Excel or CSV file, or a blank table. Copilot generates tables together with their relationships. A file or list also brings in its data.

The data workspace has gaps. It can't create many-to-many relationships, and it can't create rich text, customer, autonumber or formula columns. Create those from the table's own pages. **Remove** also has two meanings: an existing table only leaves the designer, but a new table is deleted with its rows.

### Pick the table type

| Type | Use it when | Separator |
|---|---|---|
| Standard | Most business data | The normal choice |
| Activity | Rows have a start, due date or duration, such as a call | Owned only by a user or team |
| Virtual | Data stays in an external source | Not stored in Dataverse |
| Elastic | Tens of millions of rows or more | Very large volume |

"Standard tables" also means the tables that come with Power Apps and Dynamics 365 apps, such as Account and Contact. Custom tables are the ones makers create. To modify standard tables, check that the table is marked customisable; its managed properties decide how far you can go. After renaming one, look for messages that still use the old name.

### Table properties

**Set ownership with care, because it can't be changed after the table is created.** With user or team ownership, access can differ from person to person. With organization ownership, access is controlled for the whole organization. The schema name is fixed once you save, but the display name can still change.

| Property | What it gives you | Can you turn it off? |
|---|---|---|
| Track changes | Detects changed rows for synchronisation; needed by Azure Synapse Link | Yes |
| Auditing | A history of changes to rows | Yes |
| Duplicate detection | Lets you create duplicate detection rules | Yes |
| Notes, activities, connections, queues | Notes and files, related activities, links, shared work lists | No |

To let users find a table's records in search, turn on **Appear in search results**. To let them add notes and files, enable attachments.

Auditing needs three switches: the environment first, then the table and the column. Even then, it doesn't record who read or exported data.

A system administrator can delete a custom table that isn't part of a managed solution. All its data goes with it.

<details>
<summary><b>Self-check — Tables</b></summary>

1. Auditing is on for a table, but no history appears. What do you check?
2. A table was created with organization ownership, and now users must see only their own rows. Can you change it?
3. A connected system must synchronise only what changed. Which property?
4. You need a table over data that must stay in an external database. Which type?

Answers: (1) auditing for the environment and for the column; (2) no, ownership is fixed, so you create a new table; (3) Track changes; (4) a virtual table.
</details>

---

## Columns

**Create and modify columns with the data type in mind, because it is the part you can't change.** The one exception is that a text column can become autonumber. The column's name is fixed too, though its display name isn't.

| Choose | Over | When |
|---|---|---|
| Decimal | Floating point | Reports need exact totals or queries test for equality |
| Multiline Text | Text or Text Area | More than 4,000 characters |
| Choices | Choice | Users select more than one value |
| Global choice | Local choice | Several columns share the same options |

Decimal numbers are stored exactly, while floating point numbers store a close approximation.

A multi-select **Choices** column has a cost. It can't be used in business rules, charts, rollup columns or calculated columns. Use a local choice when only one column needs the options.

### Dates

| Behaviour | What users see | Example |
|---|---|---|
| User local | The value in their own time zone | A meeting time |
| Time zone independent | The same date and time everywhere | Hotel check-in |
| Date only | The same date everywhere, no time | A birthday |

User local is the default for date and time columns. Avoid it with a date-only format, because people in different time zones might see different dates. You can change a custom column from User local to another behaviour once.

### Required, unique and automatic

A record can't be saved without a value in a **required** column. The exception is a required column that sits only on a hidden tab or section: it doesn't block saving. To make a column required only in some cases, use a business rule or a form script. File columns ignore the required setting.

**Autonumber** columns generate a value when the row is created. Expect gaps, because a number given to a cancelled row isn't used.

An **alternate key** identifies a row by your own columns, such as an account number. Use one when an external system doesn't store Dataverse's row IDs.

A table can have several images but only one primary image, which a model-driven app can show on the form.

<details>
<summary><b>Self-check — Columns</b></summary>

1. An anniversary shows a day early for some users. Which behaviour was probably chosen?
2. A quantity was saved as text. Can you change the column to a whole number?
3. A multi-select column must drive a business rule. What is wrong with that plan?
4. An external system sends updates by invoice number. What do you define?

Answers: (1) User local with a date-only format; (2) no, create a new column; (3) business rules can't use Choices columns; (4) an alternate key on the invoice number.
</details>

---

## Relationships

**Adding a lookup column creates a one-to-many relationship.** The lookup sits on the related, or child, table. A many-to-one relationship is the same thing seen from the child. When many rows on each side can match many on the other, such as students and courses, use a many-to-many relationship, which works through a relationship table.

### Relationship behaviour

Behaviour decides what happens to related rows when something happens to the primary row.

| Setting | Effect on related rows |
|---|---|
| Restrict | The primary row can't be deleted while related rows exist |
| Remove Link | The delete goes ahead and the lookup is cleared |
| Cascade All | The action applies to all of them |
| Cascade Active | The action applies only to active ones |
| Cascade User Owned | The action applies to those with the same owner as the primary row |

Read the scenario for the word that decides it. "Reassign only open tasks" is Cascade Active. "Keep the tasks but let the account go" is Remove Link.

A relationship that cascades actions like these is **parental**. Usually only one relationship between two tables can be parental. A custom table also can't be the primary table in a cascading relationship with a related system table.

### Around the lookup

- **Privacy.** Anyone who can open a row can see the primary name of a looked-up row, even without permission to view that row. Keep sensitive data out of the primary name column.
- **Requirement.** Business Required blocks saving without a value. Business Recommended only marks the column.
- **Mapping.** Column mapping sets default values when a child row is created from its parent. Later changes to the parent aren't copied.
- **Deleting.** Remove the lookup from any form before you delete the relationship.

<details>
<summary><b>Self-check — Relationships</b></summary>

1. Customers with open invoices must not be deleted. Which setting?
2. An account's address changed, but its contacts kept the old one, despite column mapping. Is that a fault?
3. Users who can't open patient records still see patient names in a lookup. Why?

Answers: (1) Restrict on delete; (2) no, mapping only sets defaults at creation; (3) the primary name is visible to anyone who can open the row with the lookup.
</details>

---

## Prompt columns and row summaries

**A prompt column stores an AI result in the table. A row summary shows one to the user.** That difference decides most questions on the two.

| | Prompt column | Row summary |
|---|---|---|
| Result | Saved in a column, ready for flows and reports | Shown on main forms and views |
| Set up on | A column with the Prompt data type | The table, under Customizations |
| Scope | One value for each row | All main forms and views of the table |
| Before you start | Copilot and AI prompts turned on | An admin enables Row summaries, and the table has a row |

### Configure prompt columns

A prompt column runs when a row is created, or when a column the prompt references is updated. If you change the prompt itself, existing values stay as they are until a referenced column is next updated. To fill older rows, apply the prompt to existing records in bulk.

Some columns can't be inputs: formula, file, image and other prompt columns are ignored.

To save credits, add a filter condition so the prompt runs only for rows that need it. To stop it completely, clear **Allow prompt column execution**.

When a value is missing, look at the prompt column's Status and Details columns. Common causes are a user without permission on an input column, or no Copilot credits left.

### Configure row summaries

You write a prompt that says which columns to include, test it and apply it. It then covers every main form and view for the table.

- To use each user's language, add the **LanguageCode** input and an instruction to respond in it. Otherwise the summary uses the language of the prompt.
- Row summaries don't do calculations or date work, such as counting days open. Do that in a calculated column or business logic.
- To move one between environments, add its **AI Skill Config** component to the solution.
- Turning off **Show row summary** hides it and keeps the prompt.
- Case, Lead and Opportunity have their own summaries from Dynamics 365, so this feature isn't available for them.

<details>
<summary><b>Self-check — Prompt columns and row summaries</b></summary>

1. A flow must route feedback by its AI-detected sentiment. Prompt column or row summary?
2. You improved the prompt, but old rows still show the old result. Why?
3. A summary appears in English for French users. What is missing?
4. The row summary didn't arrive in the test environment with the table. What was left out?

Answers: (1) a prompt column, because the result is stored; (2) existing values change only when a referenced column is updated; (3) the LanguageCode input and its instruction; (4) the AI Skill Config component.
</details>

---

## Public views and main forms

### Configure public views

**A view decides which rows and columns appear in a list, and in what order.** It holds the columns, their order and width, the default sort and the default filters.

| View | What it controls |
|---|---|
| Public | Lists every app user can pick, once made available; also used in subgrids and dashboards |
| Personal | One user's own list, private unless shared |
| Quick Find | Which columns are searched |
| Lookup | What users see when they pick a row for a lookup |
| Associated | The related tables listed for a record |

If users can't find a row by its reference number, add that column to the Quick Find view. Adding it to a public view only displays it.

Any public view can be the table's default. A user who pins another view sees that one instead. To sort by a second column, hold **Shift** as you choose it. Then save and publish, or nobody else gets the change.

You can't turn a personal view into a public one. Quick Find and Lookup views don't appear in the view selector and can't be deleted. A view never grants access: users see only rows their security roles allow.

### Configure main forms

| Form | Purpose |
|---|---|
| Main | View and work with a row |
| Quick create | Add a new row with few columns |
| Quick view | Show data from a looked-up row, inside the main form |
| Card | Compact layout for mobile |

A main form has tabs, tabs have sections, and sections have columns. A **subgrid** lists related rows or shows a chart. The **timeline** shows activities such as tasks, calls and emails.

Several main forms can exist for one table. **Security roles** decide who can use each one. **Form order** decides which available form opens by default. The **fallback form** is for users whose roles have no form assigned. Quick create, quick view and card forms can't be assigned to roles, so everyone gets the one at the top of the order.

Hiding a column on a form isn't security. If the data is sensitive, secure the column.

<details>
<summary><b>Self-check — Views and forms</b></summary>

1. A form should show the phone number of the contact chosen in a lookup. What do you add?
2. Managers and agents need different layouts for the same table. What do you create?
3. Quick find ignores the serial number, although the main list shows it. What do you change?

Answers: (1) a quick view form; (2) two main forms, each assigned to a security role; (3) the Quick Find view.
</details>

---

## Security

**Configure security by adding access, because Dataverse never subtracts it.** Privileges are cumulative. A user gets the broadest access that any role or team gives, and a second role can't take it away. To reduce access, change or remove the role that grants it.

### Access levels

Each privilege in a security role has an access level, measured against business units. Every user belongs to a business unit.

| Level | Rows covered |
|---|---|
| User | Their own, plus rows shared with them or their team |
| Business Unit | Every row in their own business unit |
| Parent: Child Business Unit | Their business unit and all units below it |
| Organization | Every row |

Organization-owned tables offer only Organization or None. So if a table needs access by business unit, it must be user or team owned.

### Privileges that get mixed up

- **Append and Append To.** To attach a note to an order, a user needs Append on the note and Append To on the order.
- **Assign and Share.** Assign gives ownership to someone else. Share gives access while you keep yours.

Create a new role by copying a predefined one. **App Opener** has the minimum privileges to run an app. **Environment Maker** can create apps, connections and flows but has no privileges to the data.

### Teams, sharing and managers

An **owner team** can own rows. An **access team** can't own rows or have security roles; it only receives shared access. Share single rows for exceptions, not as the everyday model.

With **manager hierarchy**, by default a manager must be in the report's business unit or its parent. **Position hierarchy** works across business units.

### Column-level security

This takes two steps. Enable security on the column, then create a **column security profile** and assign it to users or teams. If you stop after the first step, only system administrators can access the column.

- The profile doesn't give access to the row. The user must already have that.
- System administrators always see the data, so test with another account.
- Lookup, formula and primary name columns can't be secured, nor can columns in virtual tables.
- If a calculated or prompt column uses a secured column, secure both.
- A masking rule shows part of a value, such as the last four digits.

Solutions can move security roles and column security profiles to the next environment. Create business units and teams there separately.

<details>
<summary><b>Self-check — Security</b></summary>

1. A user must read rows in their division and its sub-divisions. Which level?
2. You added a restrictive role, but the user still sees every contact. Why?
3. A salary column was secured, and now the payroll team sees asterisks. What is missing?
4. Which privileges let someone add a note to a case?

Answers: (1) Parent: Child Business Unit; (2) privileges are cumulative, so the broader role still applies; (3) a column security profile assigned to the payroll team; (4) Append on the note and Append To on the case.
</details>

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

- **"Production needs changes, so deploy it unmanaged."** Deploy managed. Change it in development.
- **"Update removes what you dropped."** Update keeps it. Upgrade deletes it.
- **"The default environment is fine because everyone has access."** That is the reason to avoid it.
- **"An environment variable holds the sign-in."** That is the connection reference.
- **"Set ownership now and change it later."** Ownership is permanent.
- **"Auditing on the table is enough."** Turn it on for the environment and the column too.
- **"Remove Link protects the parent row."** Restrict protects it. Remove Link lets it go.
- **"Mapping keeps child rows in step."** It sets defaults once.
- **"Editing the prompt refreshes the column."** Existing values wait for a change to a referenced column.
- **"Add the column to the public view to make it searchable."** Change the Quick Find view.
- **"Form order controls who can use a form."** Security roles do.
- **"A stricter role reduces access."** Access only adds up.
- **"Hide the column to protect it."** Use column-level security, with a profile.
- **"Business Unit covers the units below."** Parent: Child Business Unit does.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 AB-410 Practice Tests on Udemy](https://www.udemy.com/course/dcl-ab-410-microsoft-intelligent-applications-builder-tests/?referralCode=EACF96A8D8821095BD8E) · [← AB-410 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
