# Domain 1 — Plan and configure agent solutions

This domain is 50–55 percent of the exam, so about half of your questions come from it. It covers how you plan an agent solution in Microsoft Copilot Studio, then how you build its workflows, skills, instructions and behaviour.

Most questions describe an organisation, list its requirements and ask which component, setting or design meets all of them. The sections follow the guide's order: planning first, then workflows, skills, and the agent's own configuration.

---

## What this domain actually asks

**Sort every need into knowledge, a tool or a connected agent.** Answers that already exist in documents are knowledge. Current data, user-specific data and changes in another system are tools. Specialist work with its own owner, data or governance is a connected agent.

**Put anything that must happen the same way every time in a workflow.** The agent reasons and decides when to act. The workflow runs fixed steps with defined inputs and outputs and leaves a step-level record.

**Instructions steer; they don't enforce.** Access is enforced by authentication, permissions, data policies and approvals. A requester's confirmation is also not a manager's approval. When a scenario needs a rule to hold, look for the control that enforces it.

---

## Harness, model and the agent's parts

Three parts shape a Copilot Studio agent. The agent defines the job. The model reasons and generates language. The harness coordinates the work: when to call the model, what to give it and what the agent can use. Agents with similar models can behave differently on different harnesses.

| Harness | Built for | How you design it |
|---|---|---|
| Microsoft Copilot harness | Reasoning-heavy, multistep work | Goals, instructions, knowledge, tools and skills; enhanced orchestration for every agent |
| Standard harness | Predictable, maker-defined paths | Topics and trigger phrases with classic orchestration, or generative orchestration |
| Customer Conversation harness | Customer service over voice and chat | Specialist sub-agents, each with a defined escalation path to a person |

Most features this domain names, such as workflows, skills and memory, belong to the Microsoft Copilot harness. Reasoning and multiple tools aren't exclusive to it, so you choose a harness on the whole capability set, authoring needs and existing investments. Choose early: moving an agent to another harness can mean rebuilding parts of it.

On the Microsoft Copilot harness, the **Build** tab holds the agent's parts: instructions, knowledge, tools, skills, the model, connected agents and memory. Building, previewing, testing and running evaluations can consume Copilot Credits before you publish. On the standard harness, billing starts after publication.

Because the agent plans its own steps, you decide what it may do alone. A practical model has three levels. **Proceed** with low-risk, reversible actions, such as retrieving approved information. **Confirm** before sending a message, creating a request or updating a record. **Escalate** when an action needs human judgement, formal approval or privileged access.

<details>
<summary><b>Self-check — Harness and parts</b></summary>

1. Two agents use the same model but behave differently. What is the most likely reason?
2. A team wants trigger phrases and fixed conversation paths it can reuse from an existing bot. Which harness fits?
3. An agent is about to update a customer record. Which of Proceed, Confirm or Escalate applies?

Answers: (1) they run on different harnesses, and the harness coordinates the work; (2) the standard harness; (3) Confirm.
</details>

---

## Knowledge, tool or connected agent

**Plan integration with enterprise systems by asking what a good response looks like.** Each need asks for one of three things: an answer from content, a result or change in another system, or work that a specialist handles. Those map to knowledge, a tool and a connected agent. Without knowledge, an agent answers only from its general training and its instructions; with knowledge, it grounds answers in your organization's content.

A system's name doesn't decide the answer. A service management system's reference articles are knowledge, while creating or updating its records needs a tool. Keep reads and writes apart, too: permission to read case records doesn't necessarily include permission to change them.

```mermaid
flowchart TD
    A["Specialist<br/>work with<br/>own owner?"] --> B["Yes:<br/>connected<br/>agent"]
    A --> C["No: live<br/>data or a<br/>change?"]
    C --> D["Yes:<br/>tool"]
    C --> E["No: knowledge,<br/>or Foundry IQ<br/>tool if tuned"]
```

Foundry IQ is the exception to "knowledge for answers". When another team already maintains a tuned Foundry IQ knowledge base, you add it to your agent as a tool, so your agent reuses that retrieval setup.

A connected agent runs with its own instructions, knowledge and tools and returns its response to your agent. It is justified when the work has its own domain, needs different access or governance, serves several agents, or another team owns it. If none of those applies, keep the work in your agent, because each extra agent adds design, testing and maintenance.

A skill isn't an integration choice. It shapes how the agent carries out a task rather than connecting it to anything.

### Which kind of tool

| Tool | Fits when | Watch for |
|---|---|---|
| Connector | A supported service has the action you need | Check the specific action exists; one action keeps reach narrow |
| Model Context Protocol (MCP) server | No connector exists, a team already runs a server, or several agents share fast-changing tools | Every tool on the server becomes available; servers per turn are capped |
| Workflow | A fixed, multistep process must run the same way each time | The agent decides when; the workflow decides what happens |
| Foundry IQ, Fabric IQ, Work IQ | Data your organisation already manages in Foundry, Fabric or Microsoft 365 | Work IQ is read-only until an admin turns on writes |

If no MCP server exists yet and a connector covers the need, the connector is quicker. When you add an MCP server, you can turn off individual tools the agent doesn't need. Only a limited number of servers can run at once in a conversation; extra servers are skipped for that turn, so attach only the ones you need.

Foundry IQ connects to a knowledge base a team built and tuned in Microsoft Foundry. Fabric IQ answers analytical questions over Fabric business data, grounded in your semantic model. Work IQ brings in a person's Microsoft 365 context: email, calendar and Teams.

### Descriptions steer the choice

You don't script which capability the agent uses. It chooses from each tool's, skill's and connected agent's name and description, the conversation and its instructions. A small, clearly described set is easier to choose from than a large, overlapping one, so remove what the agent doesn't need.

A good tool description says what the tool returns and when to use it, and rules out its neighbour's job. A description guides the choice but doesn't control access. Permissions and your approval process still decide whether an update can happen. For an MCP server, you write the server's name and description; the server's author writes each tool's description. Describe a connected agent by its specialty, not by a broad label.

Test with requests that should and shouldn't match. A correct-looking answer doesn't show which capability produced it, so open the activity trace on the **Preview** tab.

<details>
<summary><b>Self-check — Integration</b></summary>

1. Users ask "What does the escalation policy say?" and "Submit the approved update for case 204." Which component serves each?
2. Your team's internal case system has no connector, but information technology (IT) already runs an MCP server in front of it. What do you recommend?
3. A tool description says "Use only when approval is recorded." Does that stop an unapproved update?
4. When is a connected agent the wrong choice?

Answers: (1) knowledge for the policy, a tool for the update; (2) the server's case tool; (3) no, permissions and the approval process enforce it; (4) when none of its signs applies, such as the work needing only one more data source.
</details>

---

## Whose identity a tool acts as

**Decide whose identity each tool uses before you look at connection details.** That choice decides what the agent can see and change, and which authentication method you need.

**End-user credentials** mean each user signs in, and the agent reaches only what that user may access. Use them when requests must respect individual permissions, or actions must be recorded under the person who asked. **Maker-provided credentials** mean everyone uses the maker's connection. Use them for systems users can't access themselves, and limit those credentials to what the agent needs.

No single authentication method covers every approach.

| Approach | What to confirm |
|---|---|
| Connector | You can create the connection, and it includes the actions you need |
| MCP server | The server is reachable, and you hold the credentials its method needs |
| Foundry IQ | Access granted in Foundry; one Foundry IQ connection per agent |
| Connected agent | Same environment, Microsoft Copilot harness, published, allowed to connect, owned by or shared with you |

Foundry IQ supports API key, client certificate, service principal or Microsoft Entra ID Integrated authentication. Work IQ needs your tenant enabled, then a connection and sign-in.

Then check the environment. Data policies can block tools and connectors; a blocked tool appears disabled, and only an administrator can change the policy. An administrator can also turn off maker-provided credentials for an environment. Tools then use end-user credentials and users sign in when needed. Finally, check production itself: an approach that works in development might be blocked there.

<details>
<summary><b>Self-check — Identity</b></summary>

1. Case updates must be recorded under the staff member who asked. Which credentials?
2. You plan to use maker credentials, but users are prompted to sign in to every tool. What changed?
3. Another team's agent is published but lives in a different environment. Can you connect it?

Answers: (1) end-user credentials; (2) an administrator turned off maker-provided credentials for the environment; (3) no, a connected agent must be in the same environment.
</details>

---

## Authentication and audiences

**Plan your identity strategy from the audience and the channel, then check what admin policy allows.** Authentication decides whether people sign in before they chat, and whether the agent knows who each user is.

The Microsoft Copilot harness offers two options, on the **Safety & access** tab of the agent's settings. The standard harness adds a third.

- **No authentication**: users chat without signing in. It fits public-facing agents that don't need the user's identity. Never use it for an agent that returns user-specific information.
- **Authenticate with Microsoft**: users sign in with Microsoft Entra ID. It's the recommended option for internal agents that need user-specific data.
- **Authenticate manually**: standard harness only. Users sign in through Entra ID or another Open Authorization (OAuth) 2.0 provider.

```mermaid
flowchart TD
    A["Must the<br/>agent know<br/>the user?"] --> B["No: none,<br/>if policy<br/>allows"]
    A --> C["Yes: Entra<br/>ID sign-in?"]
    C --> D["Yes: sign<br/>in with<br/>Microsoft"]
    C --> E["No: manual,<br/>standard<br/>harness"]
```

So the design question for internal or external audiences is mostly this. Employees with Entra ID accounts in Teams or Microsoft 365 Copilot get **Authenticate with Microsoft**. A public agent that shares only public information can use **No authentication**. Users from another identity provider rule out the Microsoft Copilot harness, because neither of its options supports another provider.

Authentication also decides which channels stay open. On the standard harness, the Teams + Microsoft 365 channel supports only **Authenticate with Microsoft**. On the Microsoft Copilot harness, a channel your setting doesn't support can't be selected when you publish.

Admins can narrow your options. A data policy that blocks the connector called *Chat without Microsoft Entra ID authentication in Copilot Studio* restricts unauthenticated agents. On the standard harness, the environment-level *Authentication for agents* setting can require Microsoft authentication outright.

<details>
<summary><b>Depth — the agent's own identity</b></summary>

On the standard harness, Copilot Studio automatically creates a Microsoft Entra Agent ID for each new agent. Admins manage these identities in the Microsoft Entra admin center, review sign-in logs, and see the connector permissions attached at publish. Those permissions cover supported first-party and certified Power Platform connectors, not custom connectors, MCP servers or Representational State Transfer (REST) API tools. Conditional Access on the agent identity is enforced only in Microsoft Teams, the only channel that authenticates end to end with the agent identity token.
</details>

<details>
<summary><b>Self-check — Authentication</b></summary>

1. Partners sign in with their own company's OAuth 2.0 provider. Can a Microsoft Copilot harness agent serve them?
2. An internal agent returns each employee's leave balance in Teams. Which option?
3. Admins put Conditional Access on an agent identity. In which channel is it enforced?

Answers: (1) no, neither of its options supports another identity provider; (2) Authenticate with Microsoft; (3) Microsoft Teams only.
</details>

---

## Channels and deployment readiness

**Plan channels and deployment as a governance decision.** A channel puts the agent in front of a specific audience. It fits when its users match the audience, it supports your authentication option, it shows answers only to people allowed to see the data, and policy allows it.

Three things decide which channels you can pick when you publish: the harness, the authentication setting and your organisation's policies.

| Channel | Standard harness | Microsoft Copilot harness |
|---|---|---|
| Microsoft 365 Copilot and Teams | Available | Available |
| Demo website | Available | Available |
| Your own site | Custom website | Web app embedded through an iframe |
| SharePoint, mobile apps through Direct Line, messaging platforms | Available | Not available |

If a plan depends on SharePoint or a mobile app, the harness becomes part of the readiness decision.

On the Microsoft Copilot harness, web channel security gives you two secrets, **Secret 1** and **Secret 2**, that authenticate requests from your site. You can copy each one or regenerate it on its own. Channel security limits who can connect, but it doesn't replace user authentication when an agent handles personal data. The **Demo website** is for testing and demonstrations, so keep it out of production.

Admins restrict channels through data policies and through *Agent access channels* for an environment or environment group. When a policy blocks publishing, you have two routes. Change the agent: remove the blocked connector or source, switch channel or change authentication. Or contact the admin with the business need. Never move the agent to a less restricted environment to get round a block, because that takes it out of its zone's approval path.

Before release, check zone and environment, authentication, channels, web channel security, connectors and knowledge, sharing and policy signals. A green readiness signal doesn't grant approval; those remain your team's decisions.

<details>
<summary><b>Self-check — Channels</b></summary>

1. A deployment plan needs the agent on a SharePoint site. Which harness question does that raise?
2. A public website channel is protected with Secret 1. Is it now safe to show each user's benefits without sign-in?
3. Publishing is blocked by a data policy. Name the two acceptable routes.

Answers: (1) the Microsoft Copilot harness doesn't offer SharePoint, so the harness is part of readiness; (2) no, channel security doesn't replace user authentication; (3) change the agent, or bring the business need to the admin who owns the policy.
</details>

---

## Security and governance

**Evaluate security and governance considerations by knowing who owns each control.** Tenant admins decide what any agent in the organisation can do. Environment admins decide who works in an environment and what agents there can reach. Makers set agent-level controls within those limits.

Every agent lives in one Power Platform environment. The environment sets where the agent's data lives, who can build or edit it, which connectors it can use, and how development, test and production stay apart. Tenant admins enforce data policies that allow or block unauthenticated use, channels, knowledge sources and connectors. Environment admins can block the public data source such as Bing, set network isolation, limit access to security groups and assign security roles.

If a data policy blocks a connector, an agent using it can't be published. Changing the agent's settings doesn't unblock it; you take the business reason to the admin who owns the policy. Users with the System Administrator role can read and update every agent and its transcripts.

### Governance zones

| Zone | Who builds | Who uses it | Controls |
|---|---|---|---|
| Zone 1, citizen development | Anyone, from content they can already access | The maker; private and read-only | Personal developer environments, sharing off |
| Zone 2, partnered development | IT-approved makers with a coach | Other teams and departments | Admin-approved environments, IT review, IT approval to publish |
| Zone 3, professional development | Professional developers and IT | The whole organisation; mission-critical | Standard application lifecycle management (ALM), strongest controls, possible service-level agreement (SLA) |

Classify by builder, audience, data and permissions, and criticality. The zone follows purpose and risk, so two agents on the same human resources (HR) topic can sit in different zones. Plan review and sign-off before every production release of a Zone 2 or Zone 3 agent, including later updates.

Environment groups carry zone policy at scale. Each environment belongs to only one group; groups can't overlap or nest. When a tenant admin publishes a group rule, every environment inherits it and the setting becomes read-only. Environment admins can't override it locally.

### Oversight after release

Agent inventory in the Power Platform admin center lists every Copilot Studio and Agent Builder agent across all environments, drafts included. It reflects the published version, so a maker's saved changes appear only after the next publish. Admins can block an agent from inventory; blocking is reversible, and makers can still open and test the agent.

Microsoft Agent 365 works across platforms. Copilot Studio agents join its registry automatically when they're created, with no setup from the maker. Its telemetry reaches the Microsoft 365 admin center for activity, Microsoft Defender for security alerts and Microsoft Purview for compliance audit logs. Telemetry needs a qualifying Agent 365 licence, an authenticated session and an agent that isn't multitenant, so **No authentication** sessions produce none.

<details>
<summary><b>Self-check — Governance</b></summary>

1. An IT-approved maker builds an HR benefits agent used across departments, with no SLA. Which zone?
2. An environment admin wants to change a sharing setting locked by a group rule. Who can change it?
3. A maker saved a new channel but hasn't published. Will inventory show it?

Answers: (1) Zone 2; (2) a tenant admin, at the group level; (3) no, inventory reflects the published version.
</details>

---

## Responsible AI strategy

**Plan a responsible AI strategy by separating what the platform does from what you own.** Microsoft's six principles are fairness, reliability and safety, privacy and security, inclusiveness, transparency, and accountability. Each becomes a design decision. Accountability means naming who monitors the agent, reviews it and owns fixes. Transparency means planning how the agent tells users it is AI and what it can't do.

The platform provides content safety filters, grounding in data users may access, and other safeguards. Your share includes a focused purpose, approval steps for high-impact actions, automation limited to reversible tasks, least-privilege access, and testing before deployment. Grounding works only from the sources you connect, so choosing them is your decision. Start each tool at least privilege, and check the API permissions of any external integration. In sensitive domains such as healthcare, employment and finance, keep human oversight in place.

Microsoft's lifecycle model has four functions. **Govern** sets policies, roles and accountability. **Map** identifies and prioritizes risks. **Measure** evaluates risks and performance, for example with test sets. **Manage** applies and maintains the mitigations.

### Content moderation

Moderation checks the user's input and the agent's response. If either check finds harmful content, the user sees a filtered message with the `ContentFiltered` code. To diagnose it, read the transcript to find the triggering message. If that message was harmful, the filter worked. If it was legitimate, adjust the moderation level for the scope that needs it.

| Harness | Where you set it | Scope |
|---|---|---|
| Microsoft Copilot harness | **Moderation level** on the **AI & behavior** tab: Minimum to Maximum | The whole agent |
| Standard harness | Agent, generative answers node, or prompt tool | Each scope separately |

Lower levels return more answers, which might include harmful content. Higher levels lower that risk and may return fewer answers. On the Microsoft Copilot harness, lowering the level for one task lowers it for the whole agent.

Moderation screens harm. It doesn't check whether a request fits your policy, and it doesn't check accuracy. A polite request for a coworker's leave balance passes moderation. Instructions that decline it, knowledge limited to approved sources, and tools granted only the access they need stop it. An answer from an outdated document also passes, because nothing in it is harmful.

### Guardrails and transparency

Guardrails start from a focused scope in the instructions. Then limit knowledge to approved sources, give each tool least-privilege access, and add approval steps for high-impact actions such as HR changes. On the Microsoft Copilot harness, the **Greeting message** is the first thing users see. Use it to say the agent uses AI, what it helps with, that it can be wrong, and where a person decides. A disclosure informs users, but it doesn't replace an approval step. Turning on **User feedback** on the **Safety & access** tab adds thumbs up and down to each response.

<details>
<summary><b>Self-check — Responsible AI</b></summary>

1. An employee politely asks the HR agent for a colleague's leave balance. Which controls stop it?
2. One prompt in a Microsoft Copilot harness agent needs a lower moderation level. What happens if you lower it?
3. The greeting discloses that a person approves leave requests. Can you drop the approval step?

Answers: (1) instructions, knowledge scope and tool permissions, not moderation; (2) the whole agent's level drops; (3) no, a disclosure doesn't replace approval.
</details>

---

## Workflows: create, call and monitor

**Create a workflow for any action that must run the same way every time.** A workflow runs fixed steps in order and gives the same output for the same inputs. The agent decides when to call it; it doesn't vary the steps.

| | Agent reasoning | Workflow |
|---|---|---|
| Output | Varies with context | Same steps, same structure |
| Input | Handles vague or partial input | Needs defined inputs |
| Audit | Conversation history | Step-level activity with timestamps |
| Best for | Reasoning, summarising, choosing | Sending, creating, updating |

Use a workflow when an action needs exact fields or order, sends or changes records through a connector, applies fixed rules, needs confirmation, or must leave a consistent audit record.

### Input and output parameters

An agent-callable workflow has two fixed steps. **When an agent calls the flow** defines the inputs. **Respond to the agent** defines the outputs. Actions, such as connector actions, sit between them and use the inputs as dynamic content.

Give each input a name and a plain description; the agent uses the description to find the value or ask for it. Input types are Text, Number, Boolean, Date and time, and File. Each output has a name and a static value or dynamic content. Keep the contract minimal: if an email format never changes, put the template in the action, not in an input.

### Publish and connect, then configure actions and connectors

Workflow actions come in five kinds: AI capabilities, human in the loop, built-in tools (looping, branching, data operations and child workflows), Code (preview) and connectors. A standalone workflow exists outside any single agent. A draft isn't available to agents. Publishing moves it to **Ready**, or **Error** if it fails. An agent-callable workflow must respond in real time, within the 100-second action limit, with **Asynchronous response** set to Off. If it doesn't appear when you add a tool, check those steps, that setting and its Ready status.

Each connection reference runs with an **End user account** or a **Shared account**. Choose end user when each user's own permissions must apply. Choose shared for a resource users can't access themselves. A creator connection sends email from the creator's mailbox.

When you add the workflow as a tool, write a verb-phrase name and a description that says when to use it. For each input, **Dynamically fill with AI** takes the value from the conversation and asks if it's missing. **Custom value** fixes it. Set **Permissions** to **Ask for approval** for actions that message people, change a system of record or are hard to undo. **Always allow** skips the confirmation.

### Monitor workflow runs and error handling

Errors show in red, and the health center banner lists them all. You can't publish until every one is fixed. A node test runs one action and doesn't publish. A whole-workflow test runs everything with live connectors, so it can send real email, and it can save and publish first.

The **Activity** panel is the run history, with statuses Running, Waiting, Succeeded, Failed and Canceled. Filter by Failed, open the run, and read the failing step's inputs and the connector's error. To reproduce a production issue, load that run's values into the failing node's test.

<details>
<summary><b>Depth — common faults and where to look</b></summary>

| Symptom | Likely cause |
|---|---|
| Agent never picks the workflow | Vague or overlapping tool description |
| Missing or wrong input | Input description doesn't help the agent find the value |
| No confirmation prompt | Permissions set to Always allow |
| Status shows Error | Publishing or connector authentication problem |

When the environment has no Copilot Credits, new runs, including test runs, are blocked; runs already going complete. A disabled workflow keeps its definition and history, but its trigger starts no new runs.
</details>

<details>
<summary><b>Self-check — Workflows</b></summary>

1. A notification must always use the same format and fields. Agent reasoning or a workflow?
2. You saved a workflow but can't find it when adding a tool. Name three things to check.
3. The agent sent an email without asking the user first. Which setting?
4. Which test can send a real email and publish your draft?

Answers: (1) a workflow; (2) agent trigger and response steps, Asynchronous response Off, published with Ready status; (3) Permissions set to Always allow instead of Ask for approval; (4) the whole-workflow test.
</details>

---

## Human-in-the-loop workflows

**Create a human-in-the-loop workflow when a step needs an answer from someone who owns it.** Typical signals are a policy sign-off, ambiguous data, a required second check, or an action that is costly to reverse.

Two kinds of "approval" answer different questions. End-user confirmation asks the person chatting whether the agent should call the tool. In-workflow review asks a designated person whether the workflow may proceed, or for a value it needs. An employee's confirmation never replaces a manager's decision.

The native **Request for information** action supplies the pause. It needs a **Title**, a **Message** and **Assigned to**. Requests go through Outlook to people in your tenant, so it can't reach an external person. With several assignees, the first response wins and later ones are ignored. The message only explains the request; a defined input returns the value later steps use.

Its five input types are Text, Yes/No, Email, Number and Date. A Text input can offer single- or multi-select choices. A project code stays Text even if it has digits, because it identifies something rather than measuring it. Use input names without spaces.

```mermaid
flowchart TD
    A["Threshold check"] --> B["Yes/No request<br/>to the approver"]
    B --> C["If/Else on<br/>the answer"]
    B -.->|"No reply"| F["Run waits"]
    C -->|"Yes"| D["Post the<br/>payment"]
    C -->|"No"| E["Record the<br/>decline"]
```

Place the decision before the gated action, and put that action only on the Yes branch. No is an explicit answer, not an error. No answer at all is a wait, not a No: the run reaches neither branch, and the branch alone creates no deadline or escalation.

Timing is the usual trap. An agent-callable workflow must reach **Respond to the agent** within 100 seconds. A review that can take hours can't sit before that step.

Don't add review everywhere, either. A low-risk action with complete inputs doesn't need one. If the employee should supply a value, make it a workflow input. Use **Request human assistance when unsure** on an agent node only when it's acceptable for the agent to decide; it emails the connection owner, not a person you choose.

<details>
<summary><b>Self-check — Human in the loop</b></summary>

1. Policy says one named manager approves claims above a threshold. Where does the decision go?
2. You assign a request to three managers. How many answers does the workflow use?
3. A manager hasn't replied. What does the workflow do, and what must it not assume?
4. Why can't an agent report a manager's decision that takes a day?

Answers: (1) a Yes/No Request for information to that manager, before the posting step; (2) the first; (3) it waits on neither branch and mustn't treat silence as No; (4) the workflow must answer the agent within 100 seconds.
</details>

---

## Skills: create, upload and reuse

**Plan reusable agent components by matching the behaviour to the component.** A skill is a portable module: a name, a description and Markdown instructions the orchestrator activates when a request matches the description. It can bundle scripts, templates or reference files. Skills give you reuse across agents, modularity inside one agent, and a file you can carry to any agent.

| Behaviour | Component |
|---|---|
| Repeatable task guidance reused across agents | Skill |
| One-off behaviour for a single agent | Agent instructions |
| A single external action | Tool |
| Fixed steps with defined inputs and outputs | Workflow |
| A separately owned capability with its own lifecycle | Connected agent |

A good skill candidate is guidance you keep writing into several agents' instructions, or a pattern that should apply only to a subset of requests.

### Create a new skill or upload a skill

To create a new skill, go to **Build** and then **Skills**, and fill in three fields: name, description and instructions. Names use lowercase letters, numbers and hyphens, with no leading or trailing hyphen, and must be unique in the agent. The description is model-facing: it is what the orchestrator matches, so write it for routing.

To upload a skill, use a Markdown file with YAML front matter holding name and description, or a zip package with `SKILL.md` at its root plus supporting files. YAML is the plain-text format of that front matter. The only required fields are name and description. Uploads fail most often on invalid YAML or a missing name or description. Choose a single file for pure-instruction skills and a zip package only when the skill ships supporting files.

When a skill misbehaves, the symptom tells you what to edit. Wrong activation means fix the description. Right activation with a wrong response means fix the instructions. To refine an uploaded skill, edit the source and use **Replace**.

### Reference tools and connected agents from within skill instructions

Skill instructions can name the tool to use while the skill is active, such as "Use the **Ticket lookup** tool". That keeps behaviour consistent. Without the reference, the orchestrator picks a tool from the request and descriptions. The cost is coupling: in an agent without that tool, the step fails or falls back. So reference tools by role where you can, and state dependencies at the top. Each tool a skill calls is an extra operation, so reference only what the task needs.

Reuse works by download and upload. Each agent keeps its own copy, so updates spread by replacing the file. The same file uploads to any Microsoft Copilot harness agent that accepts skills, in any environment. Promote a skill to a shared library only when several agents need it, its dependencies travel, and someone owns its updates.

<details>
<summary><b>Self-check — Skills</b></summary>

1. A skill fires on requests it shouldn't handle. What do you edit first?
2. A skill needs a report template. Single file or zip package?
3. You update a skill in one agent. Do other agents get the change?
4. A behaviour is one external API call. Skill or tool?

Answers: (1) the description; (2) a zip package with `SKILL.md` at its root; (3) no, each agent keeps its own copy until you replace it; (4) a tool.
</details>

---

## Instructions, settings, memory and models

**Instructions are the main control on a Microsoft Copilot harness agent, but they aren't enforcement.** They guide behaviour; security controls, permissions and processes still apply. Write observable rules, such as "ask one clarifying question when the program isn't named", rather than "be helpful". A boundary says what the agent must not do and what to do instead.

### Reference skills, tools and connected agents from within agent instructions

Descriptions do most of the routing. Use the agent instructions when descriptions alone don't say which tool to use, what inputs to give or what to check first. Type a tool's exact name, for example "use the **Send task notification email** tool". When a skill overlaps what the agent could do anyway, name the skill and say when to hand off. The skill's description stays the primary signal; the instruction resolves ambiguity.

### Safety and access, and the other settings

Open settings from the **...** menu in the agent designer, then **Settings**. Changes take effect after you save and publish.

- **Agent details**: schema name, solution and primary language. You set these before the first save; afterwards they're read-only.
- **AI & behavior**: **Allow other agents to connect**, so other agents can invoke this one as a tool, and **Moderation level**.
- **Safety & access**: authentication, web channel security and user feedback.
- **Greeting & prompts**: the greeting and suggested prompts. Clearing the greeting restores the default; you can't turn it off. Don't suggest prompts that imply things the agent can't do, such as booking when it only answers questions.

### Memory for user-specific context

| Source | What it provides |
|---|---|
| Memory | Details from earlier conversations: role, preferences, ongoing work |
| Conversation history | What was said earlier in this conversation |
| Knowledge | Policies and documents |
| Tools | Current data and actions |

You turn memory on or off with the **Memory** toggle on the **Build** tab. Turning it off stops saving and using memories but doesn't delete them straight away. Memories are kept per user account, and each person sees only their own in the memory portal; makers can't see users' memories. Agents with their own account use shared memory instead.

Memory isn't authority. It can't grant permissions or bypass approvals, and the agent treats memories as background, not instructions. It's isolated per agent and can't be exported or moved. It carries across supported channels for the same agent and user. Memories are deleted after 28 days without use by the agent. Viewing them in the memory portal doesn't reset that period, and it can't be extended.

To shape it, add memory guidance to the instructions under one heading: what to remember, when to confirm, when to update. That guidance isn't a privacy control, and instructions can't change memory settings.

### Select and configure AI models

You change the model from the **Model** list on the **Build** tab, then save. Use tags describe the fit:

| Tag | Fits | Latency and cost |
|---|---|---|
| Deep | Multistep reasoning and long-document synthesis | Highest |
| Auto | Mixed workloads, routed per query | Variable |
| General | Everyday chat, frequently asked questions (FAQ) grounded answers | Lowest |

Release tags decide production readiness. Experimental and preview models aren't for production. A model without a release tag is generally available. The Default model is used as a fallback only when a selected model is turned off or unavailable. A Cross-geo tag means data might be processed outside your geography.

Admins gate model availability. Preview and experimental models need the environment's **Preview and experimental AI models** setting; experimental models also need **Move data across regions**. External models need an admin to turn them on in the Power Platform admin center and to allow each provider in the Microsoft 365 admin center. The two sets are separate: allowing one doesn't allow the other. Treat every model change as a design change and rerun your evaluations against a baseline.

<details>
<summary><b>Self-check — Agent configuration</b></summary>

1. You need to rename an agent's schema name after the first save. Can you?
2. A user tells the agent they're a manager. Can that memory authorise an approval?
3. A preview model scored best in testing. Do you launch on it?
4. Admins allowed preview models. Can makers now pick an external model?

Answers: (1) no, it became read-only at the first save; (2) no, memory can't grant permissions; (3) no, launch on a generally available model; (4) not unless external models are turned on separately.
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

- **A system's name doesn't pick the integration.** Its articles are knowledge; its record changes are a tool.
- **Foundry IQ is the exception.** A tuned knowledge base another team maintains is added as a tool.
- **A description isn't a permission.** It steers selection; permissions and approvals enforce.
- **Development isn't production.** Check policies where the agent will actually run.
- **Microsoft Copilot harness agents can't use another OAuth 2.0 provider.** Manual authentication is standard harness only.
- **Channel secrets aren't user sign-in.** User-specific data still needs authentication.
- **Never move environments to dodge a policy block.** Change the agent or ask the admin.
- **Moderation isn't policy or accuracy.** Polite, harmless requests and outdated answers pass it.
- **One moderation level per Microsoft Copilot harness agent.** Lowering it for a task lowers it everywhere.
- **A requester's confirmation isn't a manager's approval.** The decision belongs inside the workflow.
- **100 seconds.** An agent can't wait inside a tool call for a slow human review.
- **First response wins**, and no answer is not a No.
- **Wrong activation is a description problem**; wrong behaviour is an instructions problem.
- **Memory is per user, per agent and never authority.** Turning it off doesn't delete it.
- **Preview models stay out of production**, and allowing preview models doesn't allow external ones.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 AB-620 Practice Tests on Udemy](https://www.udemy.com/course/dcl-ab-620-microsoft-ai-agent-builder-associate-practice-tests/?referralCode=334986322F5128A48C93) · [← AB-620 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
