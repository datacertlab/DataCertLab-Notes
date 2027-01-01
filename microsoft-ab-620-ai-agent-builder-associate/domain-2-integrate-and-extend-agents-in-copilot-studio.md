# Domain 2 — Integrate and extend agents in Copilot Studio

This domain is 20–25 percent of the exam. It covers how you give an agent tools and enterprise data: connectors, Model Context Protocol (MCP) servers, workflows, Copilot connectors, Foundry IQ and Fabric IQ. It then covers how you split work across agents and connect an existing Copilot Studio agent.

Most questions describe what the agent must reach or do, then ask which component, setting or fix fits. The sections follow the guide's order.

---

## What this domain actually asks

**Wording guides the choice; it never grants access.** Names, descriptions and instructions help the orchestrator choose among tools the agent already has. They can't add a tool, create a connection or stop a user from reading data. The connection's account and permissions do that.

**Ask who maintains the content.** If you choose and update the content yourself, it's a knowledge source. If another team already maintains it in Microsoft Foundry, Microsoft Fabric or Microsoft 365, reuse it through a Microsoft IQ capability.

**Start with one agent.** Add a connected agent only when you can name a structural boundary, such as a part another team owns.

---

## Lookup, action or knowledge

Start from what the request needs. A **lookup** reads specific, current data and leaves the system unchanged. An **action** changes something, such as creating a record or sending a notification. The request's wording is a good first cue:

- A request about one user's own item, or a value that changes during the day, leans toward a lookup.
- A request to submit, create, update or send leans toward an action.
- An answer that is the same for every user and lives in documents leans toward knowledge.

When a request needs live data about the person asking, a tool is often a better fit than knowledge. The same is true when the request asks the agent to act.

An action has side effects that a lookup doesn't. An item the agent creates stays after the conversation ends. Plan who may trigger the action, and use test data while you build.

| Tool type | Fits | Example |
|---|---|---|
| Connector | A well-known service whose prebuilt connector has the read or write action you need | Get items to look up a request; Create item to submit one |
| MCP server | A custom or internal service, database or API exposed through the MCP standard | An internal asset service behind an existing server |
| Workflow | A multi-step, deterministic process built in the flow designer | An approval before the item is created |

```mermaid
flowchart TD
    A["Same answer<br/>for everyone,<br/>in documents?"] --> B["Yes:<br/>knowledge"]
    A --> C["No: one step<br/>or a fixed<br/>sequence?"]
    C --> D["Sequence:<br/>workflow"]
    C --> E["One step:<br/>connector or<br/>MCP server"]
```

When more than one tool type reaches the system, choose the smallest component that meets the requirement. If submitting a request only means creating a list item, a connector action fits. If policy requires an approval before the item exists, that is a fixed sequence, so a workflow fits.

The orchestrator evaluates each message and picks a tool from the conversation and each tool's name and description. You don't write triggers or topics for each tool call. Names, descriptions and instructions only guide that choice. If a connector isn't added, no wording makes its actions available.

<details>
<summary><b>Self-check — Tool choice</b></summary>

1. "Where's my laptop request?" Lookup, action or knowledge?
2. Submitting a request only creates one list item. Workflow or connector action?
3. Can an instruction let the agent use a connector that isn't added?

Answers: (1) a lookup; (2) the connector action, the smallest component; (3) no.
</details>

---

## Configure connectors as tools

**Keep the action and the connection apart.** A connector's action defines what the tool does, such as Get item or Create item. The connection is the authenticated link the tool uses to reach the service. A missing or expired connection stops every action that depends on it.

You add an existing tool from the **Tools** button on the **Build** tab. The **Add a tool** dialog filters by **Featured**, **Model Context Protocol (MCP)**, **Connectors** and **Workflows**. Before you select **Add**, compare the actions the tool lists with what the requirement needs.

A tool that a governance policy blocks appears disabled. Hover over its cross icon to see the restriction. You can't change the policy from the agent, so contact your administrator. A blocked tool can't be used even by an agent, and publishing or running an agent that uses it can fail.

After you add a tool, sign in if it needs credentials and select which of the connector's actions to make available. Then check that its description matches what it does. Make available only the actions the job needs, because an action you leave out is one the agent can't call. If the request number is the SharePoint item identifier (ID), **Get item** retrieves it. If the number lives in another column, **Get items** needs a filter.

| Tool details panel | What you do there |
|---|---|
| Details | Edit the name and description; update expired credentials |
| Inputs | Set the values passed on each call; add or remove a connector's actions |
| Outputs | See what the tool returns |

In **Inputs**, sort each value. Some stay the same on every call, such as the site and the list. Others come from the request, such as an item ID, a filter or the details of a new request.

The connection's account decides what the tool can read or change. Confirm whose connection runs each action, and test as an intended user. An instruction to ask for a request number doesn't stop someone reading another person's item. When a tool signs in with each user's own account, users set up their connection the first time the agent needs it.

For a connection error, check that the credentials are current and the service is available. Removing a tool deletes only its link to the agent; the connector, MCP server or API configuration stays.

<details>
<summary><b>Depth — files and the Featured tab</b></summary>

Files a tool produces are capped at 10 MB each; a larger file isn't returned to the user. When you type a search term in **Add a tool**, the **Featured** tab becomes an **All** tab across every tool type.
</details>

<details>
<summary><b>Self-check — Connectors as tools</b></summary>

1. A tool's actions fail with an authentication error after months of working. Where do you fix it?
2. The SharePoint site and list never change between calls. How do you treat those inputs?
3. Where do you remove an action the agent shouldn't call?

Answers: (1) update the credentials in the Details panel; (2) as fixed values, not values from the request; (3) the Inputs panel.
</details>

---

## Descriptions, instructions and the activity trace

A connector's default name and description say what it does in any agent. Rewrite them for its job in your agent. A description that guides selection says:

- when to use the tool;
- what input it needs;
- what it returns;
- what it doesn't do.

When one connector tool has several actions, say when each applies. Before you save, check the description against the **Outputs** panel so it promises only what the tool returns.

Vague descriptions can stop the orchestrator choosing a tool. Overlapping ones leave it no way to tell two tools apart, so scope each to the records it handles. A tool can overlap with knowledge too. Scope a status lookup to one person's request, by number, so policy questions stay with knowledge. Each extra action is another operation the description has to cover, so remove actions the agent doesn't need.

Instructions control behaviour around tools, such as confirming details before creating an item. A confirmation that comes from instructions must be seen in **Preview** before you rely on it. It also grants no permission to read someone else's item. If a tool isn't added or its connection fails, no wording change fixes it.

When you edit during a **Preview** conversation, the turn in progress uses the old configuration and the next turn picks up the change. Select **New chat** only if a change doesn't apply after a couple of turns.

Before testing, plan positive requests that should call the tool and negative ones that shouldn't. Note the expected tool, inputs and result for each. The activity trace appears in the maker view, the default while **End user preview** is off. A **Ran action** card shows the connector, the filled inputs and the duration. A plausible answer isn't evidence that a lookup ran. For a negative request, no tool node should appear, and a policy question should show a **Knowledge** node. For a submit request, **Create item** should run only after the user confirms.

| Layer | Evidence | Fix in |
|---|---|---|
| Routing | No tool node, or the wrong tool | Name, description, instructions, or add the tool |
| Inputs | Right tool, wrong or missing inputs | The **Inputs** panel and the "what it needs" part of the description |
| Results | Right tool and inputs, wrong output | Parameters, selected actions, the data |
| Connection | An error node | Credentials, service availability, your administrator |

Check the layers in that order: if the tool never runs, there are no inputs to inspect. Don't keep a test case that creates items for repeated evaluation runs, unless it runs on test data and you account for what each run creates.

<details>
<summary><b>Self-check — Descriptions and testing</b></summary>

1. A status question gets a believable answer. How do you know the lookup ran?
2. The trace shows the right tool with an empty request number. Which layer?
3. You edit a description mid-conversation. Must you start a new chat?

Answers: (1) the activity trace shows the tool node and its inputs; (2) inputs; (3) no, the next turn picks it up.
</details>

---

## Configure MCP servers as tools

An MCP server supplies tools through a standard protocol. When you add one, **every tool the server exposes becomes available** to the agent, and one server can supply many tools.

An MCP server fits when the agent needs a custom service, database or internal API that no prebuilt connector covers. The server must already exist, or your organisation must be able to create one. Today the agent can take two kinds of custom tool: MCP tools from an existing server, and workflows from the flow designer.

| Part | Who controls it |
|---|---|
| Each tool's name and description | The server's owner |
| The server's name and description | You |
| Each tool's on/off toggle | You |
| Agent instructions | You |

If a tool's description is unclear, ask the server's owner to improve it before you rely on the tool in production. Your server name and description should describe the requests its tools handle.

To add a server missing from the MCP tab, select **Add** next to the search bar, then **Model Context Protocol (MCP)**. Enter the **Name**, a one- or two-sentence **Description**, the **Server URL** (the server's Hypertext Transfer Protocol Secure (HTTPS) address), and the **Authentication** the server needs, such as an API key or a client ID and secret. Get the URL, method and credentials from the server's owner. When you select **Add**, Copilot Studio negotiates the protocol handshake and lists the tools. Review them, then **Save**.

Turn on only the tools the job needs. Fewer tools leave the orchestrator fewer to choose from, and a tool turned off can't be called. If two tools overlap and the agent needs one, turn off the other.

Keep the number of servers small. Concurrent MCP servers in a conversation are capped. If more servers than the cap are attached and the agent uses them all in one turn, the extras are skipped for that turn, even with their tools on. Each server also counts against the agent's total number of tools.

When the server's URL, authentication or tools change, **edit the server entry**. Editing refreshes the connection and re-reads the tool list, so review the toggles afterwards. To stop some tools but keep the server, turn them off. Removing the server ends the link to every tool but doesn't delete the server.

<details>
<summary><b>Depth — MCP symptoms and fixes</b></summary>

- **No call to a tool that's needed:** first check it was available (turned on, and not crowded out by extra servers). If it was, the orchestrator didn't pick it, so refine the server name, description or instructions.
- **A call to a different tool:** turn one off if they overlap and you need one; otherwise refine the instructions or ask the owner to clarify the descriptions.
- **Authentication failure:** update the credentials. If they expired, select the server under **Tools**. If the owner changed the method, edit the server entry.
- **Timeout:** check the server is available, with its owner.
- **No tools after Add:** confirm Copilot Studio can reach the URL and the credentials are current.
</details>

<details>
<summary><b>Self-check — MCP servers</b></summary>

1. A server exposes twelve tools; the agent needs two. What do you do?
2. The owner added a tool to the server. How does the agent see it?
3. A tool description on the server is vague. Who fixes it?

Answers: (1) turn off the other ten; (2) edit the server entry to refresh the tool list, then set its toggle; (3) the server's owner.
</details>

---

## Connect to Copilot connectors

A Copilot connector brings data from another service into Microsoft 365, and you add it to the agent as **knowledge**, not as a tool.

| Copilot connector type | How it works |
|---|---|
| Synced | Indexes the content into Microsoft Graph; an admin usually sets it up in the Microsoft 365 admin center |
| Federated | Fetches data in real time instead of indexing it |

The agent's Copilot connector knowledge uses data indexed for Microsoft 365 Copilot, so confirm with your admin which type a connector is. Setup happens outside the agent. A connector-based suggestion appears in **Add knowledge** only when the connector is installed and consented to. The dialog also varies by environment and licensing, so confirm a source type appears where you build.

If a connector you expect is missing, ask your admin. Don't substitute a tool or **Custom Connector** unless you confirm it provides the same content.

You add one from the **Knowledge** button on the **Build** tab, by searching or from the **Advanced** tab. **Azure DevOps Work Items**, for work items, bugs and backlog content, sits there. Treat a suggested source as a candidate until you've checked its content. Then name and describe it by what it holds and which questions it answers. The runtime uses that description to choose sources, and a description like "Azure DevOps data" names only the system. Removing the source doesn't delete the original content.

<details>
<summary><b>Self-check — Copilot connectors</b></summary>

1. Is a Copilot connector added from **Tools** or **Knowledge**?
2. Which type fetches data in real time?
3. The connector you need isn't listed. Do you add **Custom Connector** instead?

Answers: (1) Knowledge; (2) federated; (3) not unless you confirm it provides the same content; ask your admin.
</details>

---

## Foundry IQ, Fabric IQ and Work IQ

Microsoft IQ gives an agent context that already exists outside Copilot Studio. Each capability is standalone and can be combined, and each is added as a tool from the **Tools** section of the **Build** tab.

| Capability | Gives the agent | Maintained by | You need |
|---|---|---|---|
| Foundry IQ | Curated knowledge, such as policies, from a knowledge base with its own retrieval and relevance settings | The knowledge base owner, in Microsoft Foundry | Access to the knowledge base, granted in Foundry |
| Fabric IQ (preview) | Business data grounded in a semantic model's measures, hierarchies and dimensions | The team that owns the Fabric workspace and semantic model | Access to the workspace and model |
| Work IQ (preview) | Microsoft 365 work context from files, email, meetings and chats | Admins, in the Microsoft 365 admin center | A tenant enabled for Work IQ and a connection you sign in to |

**Knowledge source or IQ capability comes down to who shapes retrieval.** With a knowledge source, you pick the content in Copilot Studio. With an IQ capability, you reuse a setup another team maintains. A few product sheets you write yourself belong in a knowledge source, because no other team maintains them. When you connect Foundry IQ or Fabric IQ, only the knowledge bases or Fabric items you can access appear, so confirm access first.

**Foundry IQ.** An agent can have only **one** Foundry IQ connection. Every authentication type needs the Foundry IQ Search Service endpoint. A service principal also takes the tenant ID, client ID and client secret. **Microsoft Entra ID Integrated** takes only the endpoint. API key and Client Certificate Auth are the other two types. You select **Foundry IQ**, **Create new connection**, then choose a knowledge base and **Add to agent**. Give the tool a detailed description, including a sentence that separates it from the agent's other tools.

In the trace, a Foundry IQ question shows the retrieval step and the items returned. With no Foundry IQ step, check three things: the knowledge base is selected, the question is in its scope, and the description says when to use it. If retrieval runs but returns the wrong items, the knowledge base needs tuning. That happens in Microsoft Foundry with its owner, not in Copilot Studio.

**Fabric IQ.** Because the agent uses the semantic model, you don't rebuild the metrics in Copilot Studio. You select **Fabric IQ**, **Add**, follow any sign-in prompts, then review the name and description. Fabric IQ and a policy tool overlap most easily. "Discounts" can mean what policy allows or what sellers actually gave. Give both descriptions a sentence about what they don't handle.

**Work IQ.** Work IQ is added as one MCP tool covering Microsoft 365, not one tool per service. Before you add it:

- A Global Administrator completes a one-time tenant setup.
- The tenant needs a usage-based billing plan with an Azure subscription and resource group.
- Admins create a separate spending policy for Work IQ.

Work IQ is **read-only** until an administrator turns on write operations, so plan requests such as sending email only after that. The catalog's **Mail**, **Calendar** and **Teams** tools aren't Work IQ. They belong to a legacy experience with different billing, so select **Work IQ (Preview)**. Because Work IQ connects as an MCP server, it counts toward the tool total and the server cap.

<details>
<summary><b>Depth — removing and testing IQ tools</b></summary>

Removing a Foundry IQ or Fabric IQ connection changes nothing in Foundry or Fabric. Each Preview message might consume Copilot Credits, and the Preview chat shows a running estimate for the session. If the agent doesn't call Work IQ, check it's among the tools, then refine the instructions; test with a request that only reads context.
</details>

<details>
<summary><b>Self-check — Microsoft IQ</b></summary>

1. A second team offers a second Foundry knowledge base. Can you add another Foundry IQ connection?
2. Foundry IQ returns the wrong policy passages. Where is that fixed?
3. Sellers want the agent to send follow-up email through Work IQ. What must happen first?
4. "How did each region do against target?" Which capability?

Answers: (1) no, one per agent; (2) in Microsoft Foundry, with the knowledge base owner; (3) an administrator turns on write operations; (4) Fabric IQ.
</details>

---

## Configure workflows as tools

A workflow you create from **Add a tool** > **Add** > **Workflow** needs a **When an agent calls the flow** node and a **Respond to the agent** node. Save and publish it before the agent can use it. It then appears on the **Workflows** page and becomes available to other agents too.

Configure it like any tool:

- Give it a verb-phrase name that states what it does, not its internal name.
- Make each input description specific; "Email address" should say a complete work or school address is required, then republish.
- Review the outputs, and tell the agent in its instructions to relay the result.

With **Ask for approval**, have the agent summarise the details before it asks. If the user cancels, the workflow doesn't run. If the agent doesn't call the workflow, check the trace, then refine the tool name, description or instructions. You remove a workflow tool, or turn it off for a while, the same way as any other tool. When a connector action runs on each user's connection and that user hasn't connected, the agent asks them to connect their account.

<details>
<summary><b>Self-check — Workflows as tools</b></summary>

1. Which two nodes make a workflow callable by an agent?
2. You built a workflow from Agent1's Build tab. Can Agent2 use it?

Answers: (1) When an agent calls the flow and Respond to the agent; (2) yes, once published it's available to other agents.
</details>

---

## Design multi-agent solutions

In a multi-agent design, a **primary agent** is the single front door. It delegates parts of the work to agents that each have their own instructions, knowledge and tools.

**Start with one agent.** One agent means one set of instructions, one agent to test and one to publish and govern. When behaviour falls short, try the smallest change first. If requests reach the wrong capability, make descriptions and instructions more distinct. If the agent needs a new capability, add it as a tool or knowledge source. To keep a capability inside the agent, use instructions, a skill or a tool; lightweight child agents are the standard harness's way.

Three signals justify a separate agent, and one alone can be enough:

- **Team ownership:** different teams own and update parts independently.
- **Distinct domains:** each part needs its own instructions, knowledge and tools.
- **Reuse:** more than one primary agent needs the capability.

```mermaid
flowchart TD
    A["Behaviour<br/>falls short"] --> B["Smallest fix:<br/>descriptions,<br/>tool, knowledge"]
    B --> C["Still a<br/>boundary?"]
    C --> D["Yes: connected<br/>agent"]
    C --> E["No: keep<br/>one agent"]
```

Each delegation adds an orchestration hop that can increase latency. Each added agent also adds testing, management and governance. A clear boundary can justify that; without one, keep one agent. Connected agents also give their owners independent publishing on their own channels and their own settings, such as a different model.

| Pattern | Fits | Avoid when |
|---|---|---|
| Orchestrator and sub-agent | Open-ended work with no predetermined path; modularity, independent ownership or reuse | A consistent success rate is required, steps are well defined, or the work is time-sensitive |
| Workflow-oriented | A predefined sequence: strict ordering, business rules such as an approval chain, auditability | The work needs iteration or dynamic routing |

The choice depends on how much of the path you know before runtime. Workflow-oriented examples include multistage approvals, evidence collection, incident triage and data-centric extract, transform and load (ETL) work. A serial chain suits quality gates at each step; a concurrent one suits quorum or voting decisions. Model each step with explicit guards, and build approval gates into the sequence.

<details>
<summary><b>Depth — limits that shape a design</b></summary>

- **One level only:** a connected agent can't invoke another connected agent.
- **The task is rewritten:** the orchestrating model writes the task description and can rephrase the request, so don't depend on the original prompt arriving word for word.
- **Payload limit:** handoffs have a messaging limit, so return compact structured data when possible and create files in the primary agent.
- **Long responses:** avoid orchestrator and sub-agent when a component agent needs long response windows or large payloads.
</details>

<details>
<summary><b>Self-check — Multi-agent design</b></summary>

1. Requests sometimes reach the wrong capability inside one agent. Split it?
2. Billing, support and accounts are owned by three teams whose changes collide. What justifies splitting?
3. A four-stage approval where each stage is an agent. Which pattern?

Answers: (1) not first; make descriptions and instructions more distinct; (2) team ownership; (3) workflow-oriented.
</details>

---

## Integrate an existing Copilot Studio agent

Before you can connect an agent, it must meet all of these:

- It is in the **same environment** as the primary agent.
- It runs on the **same harness**, the Microsoft Copilot harness.
- It is **published** with **Allow other agents to connect** turned on.
- It is **owned by you or shared with you**.

Its owner turns on **Allow other agents to connect** on the **AI & behavior** tab of its settings. The change takes effect after save and publish. If a different maker will connect, the owner publishes to **Teams + Microsoft 365**, because sharing needs that channel. Sharing also needs **Authenticate with Microsoft**, per-user licenses for the people shared with, and the Microsoft 365 Copilot option turned on. People it's shared with can view and test it but can't edit it. After each later change, the owner publishes again, and the new version replaces the old. Connections tied to the owner's own identity can work for them and fail for others. Use a service principal, environment-level connections or user authentication instead.

To add it, select **Connected agents** on the **Build** tab, pick the agent, describe when to use it, and select **Connect**. The orchestrator delegates on three inputs: the connected agent's name and description, the user's message and context, and the primary agent's instructions. You control the name, the description and your instructions. A good routing description names one domain and the requests it handles, in users' words, distinct from the other connected agents. Remove any primary instruction that competes with the domain, such as answering every benefits question itself. On delegation, the primary agent sends the relevant history and message. The connected agent runs its own orchestration and returns a response for the primary agent to present.

Test both sides of each connection, plus at least one message near a domain boundary. After each edit to the **Name** or **Description**, rerun the tests. Removing a connected agent ends the delegation only; it doesn't delete the agent.

| Symptom | Check |
|---|---|
| The primary agent answers the request itself | Clearer connected-agent description; competing primary instructions |
| The wrong connected agent answers | Overlap between connected agents' descriptions |
| General requests are delegated | Narrow the connected agent's description |
| You can't connect the agent | Harness, environment, connect setting, published after the change, shared with you |

**Sharing and data.** Sharing the primary agent lets it invoke its connected agents for those users, so you don't share each connected agent separately. Permission to invoke isn't permission to the data its tools use. That stays with the connected agent's connections and their identities. Configure its tools with **User authentication** to limit data to the caller. With **Agent author authentication**, a tool can return data through the primary agent that the user can't see. Leaving the connected agent unshared doesn't prevent that. Test as an intended end user, with permitted and restricted data. Connected-agent conversations can take longer, so keep delegated work simple when speed matters.

**From automation.** To call the agent from automation, add an agent node to a Copilot Studio workflow. The Copilot Studio connector in Power Automate cloud flows doesn't support it. The workflow waits for the agent, and its response becomes dynamic content for later steps.

- **An existing agent** reuses a published agent.
- **New agent for this workflow** is inline and can't be reused elsewhere. Agent node evaluations and **Request human assistance when unsure** are available there; use the latter for high-stakes decisions.

Write the **Message** as a complete task, with dynamic content and the response you want back. Test the node on its own from its **Test** tab, with inputs entered manually or taken from a previous workflow run.

<details>
<summary><b>Self-check — Existing agents</b></summary>

1. A colleague's agent is published and shared with you but lives in another environment. Can you connect it?
2. You turned on Allow other agents to connect and saved. Why can't you connect yet?
3. Users of the primary agent see payroll data they can't open themselves. What do you change?
4. Two workflows need the same agent. Inline or existing?

Answers: (1) no, it must be in the same environment; (2) it must be published after the change; (3) set the connected agent's tools to User authentication; (4) an existing, published agent.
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

- **Wording isn't access.** Descriptions and instructions guide the choice; the connection and its permissions decide what's reachable.
- **Smallest component first.** A connector action beats a workflow when one step does the job.
- **A plausible answer isn't proof.** The activity trace shows which tool ran.
- **Every MCP tool arrives switched on.** Turn off what the job doesn't need, and keep servers few.
- **The server's owner writes its tool descriptions.** You write the server's.
- **Copilot connectors are knowledge.** Setup happens outside the agent.
- **One Foundry IQ connection per agent**, tuned in Foundry, not Copilot Studio.
- **Work IQ is read-only** until an admin turns on writes, and Mail or Calendar tools aren't Work IQ.
- **Start with one agent.** Split for team ownership, distinct domains or reuse.
- **One level of delegation.** A connected agent can't call another.
- **Same environment, published, allowed to connect, shared with you.**
- **Unshared isn't restricted.** User authentication on the connected agent's tools limits its data.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 AB-620 Practice Tests on Udemy](https://www.udemy.com/course/dcl-ab-620-microsoft-ai-agent-builder-associate-practice-tests/?referralCode=334986322F5128A48C93) · [← AB-620 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
