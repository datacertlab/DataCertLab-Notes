# Domain 5 — Describe features and capabilities of agents in Microsoft Copilot Studio

This domain is 20–25 percent of the exam. It covers how to build agents in Microsoft Copilot Studio, from their use cases to their knowledge sources, their tools, including Model Context Protocol (MCP) servers, and the channels you publish them to. It then covers how to manage agents: monitoring usage and adoption, and agent evaluation.

Most questions give a scenario and ask which kind of agent, which knowledge source, which tool, which channel or which measure fits it.

---

## What this domain actually asks

**Who starts the conversation decides the agent type.** If a user asks and the agent answers, it is a conversational agent. If the agent acts on its own, on a schedule or when something happens, it is an autonomous agent.

**Knowledge reads, tools act.** An agent answers from knowledge and takes action with tools. When a scenario says "look up the policy", think knowledge. When it says "create the ticket", think tool.

**Monitoring is real use; evaluation is a test.** Session outcomes, satisfaction and active users describe how people use a deployed agent. Test sets and test methods describe how you check its answers before and after a change.

---

## Use cases for agents

An agent is an AI-powered application that can hold a conversation, use knowledge and take action, for users or on its own initiative. Copilot Studio supports two broad categories.

| | Conversational agent | Autonomous agent |
|---|---|---|
| Starts when | A user asks a question or makes a request | A schedule, a trigger event or a step in a process |
| Works through | Natural language dialogue | Actions, with no one starting each one |
| Use cases | Human resources (HR) self-service, information technology (IT) helpdesk, customer service, sales support, knowledge management | Lead qualification, contract processing, invoice and expense processing, supply chain monitoring, compliance |

Autonomous agents suit repetitive, rule-based or data-intensive work that would otherwise need someone's constant attention.

<details>
<summary><b>Self-check — Use cases</b></summary>

1. Employees ask an agent about their vacation balance in Teams. Conversational or autonomous?
2. An agent watches new leads, scores them and routes the best ones to sellers. Conversational or autonomous?

Answers: (1) conversational; (2) autonomous.
</details>

---

## Knowledge sources

Knowledge gives an agent something to read and reason over. A knowledge source is any content an agent can search when answering a question.

| Knowledge source | What it gives the agent |
|---|---|
| SharePoint sites and documents | Policies and documents; the most common source for internal agents |
| Public websites | Product documentation, marketing and support pages, for customer-facing agents |
| Uploaded files | PDFs, Word documents or spreadsheets, with no connected repository |
| Dataverse | Business records in Dataverse tables |
| Connectors | Content in external systems such as ServiceNow or Salesforce |

A public website source searches with Bing, but it only returns results from the websites you provide. SharePoint, Dataverse and connector sources use the agent user's own Microsoft Entra sign-in, so people see answers from content they can access. You can combine several sources in one agent, such as an internal SharePoint site with a public documentation site.

Copilot Studio uses retrieval-augmented generation (RAG). It retrieves the most relevant passages from your knowledge sources and adds them to the question. The model then generates an answer grounded in that content, citing sources where it can, instead of relying on its general training. Microsoft does not use your prompts, responses or knowledge data to train its foundation models.

<details>
<summary><b>Self-check — Knowledge sources</b></summary>

1. A maker has a handful of PDF manuals and no SharePoint site. How do they become knowledge?
2. A customer-facing agent must answer from the company's public support pages only. Which source?
3. Why are an agent's answers based on your documents rather than on the model's general knowledge?

Answers: (1) upload the files directly to the agent; (2) a public website source, which returns results only from the sites you provide; (3) retrieval-augmented generation grounds the answer in the retrieved content.
</details>

---

## Tools, including MCP servers

Knowledge lets an agent answer. Tools let it act. Tools include:

- **Power Platform connectors**: read from and write to connected systems in real time.
- **MCP servers**: covered below.
- **Child agents**: a primary agent calls specialised agents as tools, so a coordinating agent routes requests to specialists.
- **Custom prompts**: maker-defined templates that shape the agent's output.
- **Computer use**: works the screens of a legacy system with no application programming interface (API) by simulating mouse clicks and keyboard input.

### How the agent chooses

New agents use **generative orchestration** by default. The agent's model decides at runtime which knowledge sources and tools to use, and it can combine them in one answer. A clear description on each tool tells it when to call that tool. The alternative is **classic orchestration**, where the agent triggers the topic whose trigger phrases best match what the user typed.

```mermaid
flowchart TD
    A["User message"] --> B{"Generative<br/>orchestration?"}
    B -- "Yes" --> C["Model picks<br/>knowledge, tools"]
    B -- "No" --> D["Topic with best<br/>trigger phrases"]
    C --> E["Grounded<br/>response"]
    D --> E
```

### MCP servers

Model Context Protocol (MCP) is an open standard for how AI agents and models talk to external data and services. Copilot Studio supports MCP servers as a tool type. Connecting one gives the agent:

- **tools**: functions the model can call to act;
- **resources**: file-like data the agent can read for context.

An MCP server declares its operations, their parameters and what they return. The orchestrator decides at runtime which operations to call and in what order. You do not hard-code each call.

| | MCP server | Connector tool |
|---|---|---|
| Setup | Give the server URL and authentication once | Configure the action and its inputs |
| At runtime | The orchestrator composes the operations it needs | The agent calls the action as described |
| Governed by data policies | Yes | Yes |

Microsoft provides a Dataverse MCP server: once connected, the agent chooses its operations, with no setup per operation. Third-party MCP servers, such as ones for ServiceNow or GitHub, are connected with a URL and authentication, and their capabilities are discovered automatically.

MCP connections run on Power Platform connectors, so data policies apply. If an admin blocks the connector an MCP server relies on, the agent cannot use that server's tools. The same holds for any connector: once blocked, an agent cannot use it as a tool or a knowledge source.

<details>
<summary><b>Self-check — Tools and MCP servers</b></summary>

1. An agent must create a support ticket in Dataverse. Knowledge or tool?
2. A maker wants an agent to list, create and update ServiceNow incidents without configuring each operation. What do they connect?
3. An admin blocks the connector a ServiceNow MCP server relies on. What happens to the agent's ServiceNow tools?
4. Which orchestration do new agents use by default?

Answers: (1) a tool; (2) the ServiceNow MCP server; (3) the agent can no longer use them; (4) generative orchestration.
</details>

---

## Publishing agents by using channels

One agent can be published to several channels at the same time.

| Channel | How users reach the agent |
|---|---|
| Microsoft Teams | A bot, in a direct message or added to team channels |
| Microsoft 365 Copilot | From Word, PowerPoint, Teams and Outlook |
| Website | A chat widget on an internal or external website |
| SharePoint | A chat panel on SharePoint pages |
| Custom apps | Developers connect mobile apps and contact center platforms through the Direct Line API |

Authenticate with Microsoft is on by default, so agents use Microsoft Entra sign-in in Teams, Power Apps and Microsoft Copilot with no extra setup.

To build an agent, you describe its purpose, write its instructions, add knowledge and tools, build topics for conversations that must follow an exact path, and test in the test panel. Instructions are written in plain language. They set the agent's role, scope and tone, and what to do when it cannot answer.

Publish an agent only for yourself first, and test the published version before releasing it to more people. The demo website lets your team and stakeholders try the agent, but it is not intended for production. Customers get the agent through a live website channel.

<details>
<summary><b>Self-check — Channels</b></summary>

1. Staff want to use an agent from inside Word and Outlook. Which channel?
2. A team wants to share the agent with stakeholders for feedback before launch. What can they use, and is it for customers?
3. A company's own mobile app must host the agent. How is it connected?

Answers: (1) Microsoft 365 Copilot; (2) the demo website, which is not for production use; (3) through the Direct Line API.
</details>

---

## Monitoring usage and adoption

The Monitor page in Copilot Studio shows how a deployed agent is used, for conversational and autonomous agents. The overview gives figures such as total sessions and the rates of engagement, resolution, escalation and abandonment.

- **Session outcomes**: an engaged session ends as **Resolved**, **Escalated** or **Abandoned**, and the chart also shows Unengaged sessions. A session is Escalated when the Escalate topic triggers or a Transfer to agent node runs.
- **Topics**: which topics trigger most, and which have high abandonment or escalation and need work.
- **Customer satisfaction (CSAT)**: scores and trends, if the agent ends conversations with a satisfaction survey.
- **Active users**: adoption over time. An active user is a unique user who used the agent at least once in the period, shown as daily and monthly active users. These figures need the agent to require authentication.
- **Custom metrics**: you describe what to track in natural language, and Copilot Studio calculates it from transcripts.

For a view across the whole tenant, the separately installed Copilot Studio Kit has an Agent Inventory of every agent in every environment.

Read the figures as signals. High abandonment on a topic means users are not finding help there. A falling escalation trend shows the agent becoming more capable.

<details>
<summary><b>Self-check — Monitoring</b></summary>

1. A manager asks whether more people are using the agent this month. Which figure?
2. Active user figures are empty for an agent. What is the likely cause?
3. A session ends with a Transfer to agent node. Which outcome is it?

Answers: (1) active users, daily and monthly; (2) the agent does not require authentication; (3) Escalated.
</details>

---

## Agent evaluation

Agent evaluation tests an agent with test sets that simulate real-world use, and measures the accuracy, relevance and quality of its answers. It is automated and repeatable, so it covers more questions faster than trying cases one at a time in the test chat.

A test set holds test cases. A single-response test set holds up to 100, and Copilot Studio runs every case against the agent. You write the cases yourself, import them from a spreadsheet, or have AI generate them from the agent's design and resources. Single-response evaluations test individual answers. Conversational, multi-turn evaluations test whether the agent keeps context, handles follow-ups and completes multi-step processes.

| Test method | What it checks |
|---|---|
| Answer quality | How good the response is, with no expected answer |
| Meaning match | How well its meaning matches an expected answer |
| Text match | How closely its text matches an expected answer |
| Exact match | Whether it is exactly the expected answer |
| Keyword match | Whether expected keywords or phrases appear |
| Tool use | Whether the expected tools or topics were used |

Evaluation also includes safety evaluators for hatefulness and unfairness, sexual content, violence and self-harm. Results stay in Copilot Studio for a limited time, so export them to a CSV file to keep them.

```mermaid
flowchart TD
    A["Build and test<br/>in test panel"] --> B["Evaluate with<br/>test sets"]
    B --> C["Stakeholder<br/>reviews results"]
    C --> D["Deploy and<br/>publish"]
    D --> E["Monitor and<br/>re-evaluate"]
    E --> A
```

Run a formal evaluation before deploying. Have a business stakeholder review the results with the maker, because automated grading may miss organisational standards. Results show an overall pass rate, each case's result and a side-by-side comparison of versions, so you can confirm a change improved quality without breaking anything. After deployment, scheduled re-evaluations catch regressions before they reach many users.

<details>
<summary><b>Self-check — Evaluation</b></summary>

1. You have no expected answers yet but want a score for each response. Which test method?
2. Every response must mention the refund policy by name. Which test method?
3. You need to confirm the agent called the ticketing tool. Which test method?
4. Where do test cases come from?

Answers: (1) answer quality; (2) keyword match; (3) tool use; (4) written by hand, imported from a spreadsheet, or generated by AI.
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

- **An agent that acts without being asked is autonomous.**
- **Knowledge answers; tools act.**
- **New agents use generative orchestration;** classic matches trigger phrases to topics.
- **MCP servers are an open standard;** the orchestrator composes their operations at runtime.
- **Data policies reach MCP servers too,** because they run on connectors.
- **The demo website is not for customers.**
- **Active users need the agent to require authentication.**
- **Answer quality needs no expected answer;** the match methods do.
- **Tool use checks orchestration, not wording.**
- **Monitoring is real use; evaluation is a test set.**

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 PL-900 Practice Tests on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-practice-tests-k/?referralCode=476A9DB9D3ADC55CD558) · [🎬 PL-900 video course on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-exam-prep/?referralCode=460CC1C3F4D64A45DBC9) · [← PL-900 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
