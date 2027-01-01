# Exam overview: Microsoft Certified: AI Agent Builder Associate (AB-620)

Read this page before you start studying, and again the week before your exam. It covers what the
exam is, how it is scored, what the questions look like, and what changed in the December 2026
outline, which is the one this course teaches.

Two kinds of thing are on this page, and they are kept apart. **Facts about the exam** come from
Microsoft's published material: the study guide, the certification page, the exam scoring and exam
duration pages, and Microsoft's own practice assessment. **Advice about preparing** (what to study
first, how to spend the clock) is ours, and is labelled where it appears.

AB-620 tracks the outline titled **Skills measured as of December 18, 2026**. The English exam
switches to it on that date. Microsoft says other languages follow about eight weeks later, so if
you sit the exam in another language before then, check the study guide for the outline your
language still uses.

---

## What the exam is

The exam is titled *Designing and Building Integrated AI Solutions in Copilot Studio*. Passing it
earns you Microsoft Certified: AI Agent Builder Associate. It tests whether you can plan, build,
extend, test and ship custom agents in Microsoft Copilot Studio for enterprise use.

Microsoft describes the candidate as a professional developer or advanced builder: an IT
application developer, a consultant or a partner building AI solutions for customers. It expects
you to know Power Fx, Microsoft Dataverse, Power Platform environments, Microsoft 365 Copilot,
Microsoft Foundry and adaptive cards. It also expects working knowledge of generative AI ideas such
as orchestration, retrieval-augmented generation (RAG) and the Model Context Protocol (MCP), plus
experience with REST APIs. This is not a beginner's exam: it assumes you have already configured an
agent with knowledge, instructions and tools.

| | |
|---|---|
| Duration | **120** minutes of exam time, 140 minutes of seat time |
| Questions | Not published for AB-620. Microsoft says most of its exams have between 40 and 60 |
| Passing score | **700** on a scale of 1 to 1,000 |
| Delivery | Proctored, through Pearson VUE |
| Prerequisites | None |
| Microsoft Learn during the exam | Available, with the exam clock running |
| Retakes | The first retake is allowed 24 hours after a failed attempt |
| Renewal | The certification expires annually; renewal is a free online assessment on Microsoft Learn |
| Price | Set by the country or region where you sit it |

<!-- dcl:links:details — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

> 🎯 **Ready to test yourself?** The **[DataCertLab AB-620 Practice Tests on Udemy](https://www.udemy.com/course/dcl-ab-620-microsoft-ai-agent-builder-associate-practice-tests/?referralCode=334986322F5128A48C93)** are built from the same exam blueprint as these notes, with a full explanation for every question.

<!-- /dcl:links:details -->

---

## How it is scored

Your result is a **scaled** score from 1 to 1,000, and **700** passes. A scaled score is not a
percentage of questions answered. Microsoft says 700 may not equal seventy per cent of the points,
because the pass mark also reflects how difficult the questions are. Microsoft publishes no
conversion from correct answers to the scaled score.

Scoring is **compensatory**: there is one pass mark for the whole exam and no minimum per domain.
Your score report shows a bar for each skill area, and Microsoft says those bars cannot be added up
to work out your result.

Three rules change how you answer:

- **There is no penalty for guessing.** A wrong answer earns nothing and loses nothing, so never
  leave a question blank.
- **Some questions are unscored,** and you cannot tell which. Treat every question as one that
  counts.
- **Multi-part questions earn a point per part.** On a question with two dropdowns, two drag
  targets or several Yes/No statements, each correct part earns one point. A question with a single
  answer gives no partial credit.

---

## What is on it

Three content domains. Microsoft publishes each weight as a range; the third column shows the share
each one gets once the ranges are scaled to add up to the whole exam.

| Domain | Published weight | Share of the exam | Our mock allocation (50 questions) |
|---|---|---|---|
| 1. Plan and configure agent solutions | 50–55% | 51.2% | 26 |
| 2. Integrate and extend agents in Copilot Studio | 20–25% | 22% | 11 |
| 3. Test and manage agents | 25–30% | 26.8% | 13 |

The last column is how this course splits each 50-question practice test. It is our choice,
rounded from the weights, not a distribution Microsoft prescribes. Microsoft's own 50-question
practice assessment splits almost the same way.

Domain 1 is half the exam. If you are short of time, it is where the marks are.

### 1. Plan and configure agent solutions

Four objectives. **Plan an agent solution:** integration with enterprise systems, identity,
channels and deployment, responsible AI, security and governance, reusable components, and agents
for internal or external audiences. **Create and configure workflows:** building workflows,
including human-in-the-loop ones, configuring actions and connectors, input and output parameters,
error handling, and monitoring workflow runs. **Create and manage skills:** creating and uploading
a skill, and referencing tools and connected agents from a skill's instructions. **Configure agent
identity, instructions, and behavior:** referencing skills, tools and connected agents from the
agent's instructions, safety and access settings, memory for user-specific context, and choosing
and configuring AI models.

### 2. Integrate and extend agents in Copilot Studio

Two objectives. **Extend agents by using tools and enterprise data:** Copilot connectors, MCP
servers, connectors and workflows as tools, Foundry IQ and Fabric IQ. **Configure multi-agent
collaboration in Copilot Studio:** designing multi-agent solutions and integrating an existing
Copilot Studio agent.

### 3. Test and manage agents

Two objectives. **Evaluate agent performance:** creating a test set, choosing an evaluation
method, reviewing test results and evaluating AI model candidates. **Implement application
lifecycle management (ALM) for agents in Copilot Studio:** solutions, adding existing agents to a
solution, environment variables, and Pipelines in Microsoft Power Platform.

---

## What changed in the December 2026 outline

AB-620 had one outline from its launch until December 2026. The December 18 outline rewrites it.
The study guide no longer shows the earlier outline, so the differences below come from comparing
the two bullet by bullet. Of the earlier outline's 44 bullets, 28 were removed or reworded.

**The weights moved.** Planning and configuring rose from 30–35% to 50–55%. Integrating and
extending fell from 40–45% to 20–25%. Testing and managing rose from 20–25% to 25–30%.

**Three objectives left, two arrived:**

| Removed | Added |
|---|---|
| Configure topics: agent flows in topics, response formatting, custom prompts, generative answers nodes, adaptive cards, variables and HTTP requests | Create and manage skills |
| Connect to enterprise knowledge sources, including Azure AI Search | Configure agent identity, instructions, and behavior: memory, safety and access settings, model choice |
| Integrate agents with Azure: Azure AI Search with Foundry, the Foundry model catalog, Application Insights | |

**Agent flows became workflows.** Every bullet of the old *Create and monitor agent flows*
objective now says *workflow*, and *Monitor agent flows* became *Monitor workflow runs*. The skills
map one for one.

**Tools were rewritten.** Computer use, adding a tool from an existing custom connector, and REST
APIs left the tools objective. MCP servers, connectors and workflows as tools, Copilot connectors,
Foundry IQ and Fabric IQ came in. Multi-agent work lost Foundry agents, Fabric data agents and the
Agent2Agent (A2A) protocol, and kept designing multi-agent solutions and connecting an existing
Copilot Studio agent.

**Smaller changes.** Evaluation gained *Evaluate AI model candidates for an agent*, and
*Microsoft Power Platform Pipelines* became *Pipelines in Microsoft Power Platform*.

**The audience profile did not change.** The study guide marks it as changed, but its text still
names topics, computer use and the A2A protocol. Read the outline, not the audience profile, to
decide what to study.

**Removed topics can still appear as wrong options.** A question may offer a topic, a generative
answers node or Azure AI Search as a choice. Recognise them, and know they are not what the outline
now asks you to build.

**Names to recognise.** The study guide says the exam is moving to the **Microsoft Copilot
harness**, formerly the GitHub Copilot harness, and that older Learn content is aligned to the
Standard harness. Azure AI Foundry is now **Microsoft Foundry**. This course uses the current names.

**Preview features can appear.** The study guide says most questions cover generally available
features, but a commonly used preview feature may be tested. Skills and memory are new to the
outline, so expect their documentation to keep changing after December 18. When the documentation
and the outline differ, answer with the capability the outline names.

---

## What the questions look like

Microsoft does not publish which formats AB-620 uses. Its exam sandbox defines all of them, and the
table below gives each one in plain words.

| Format | What you do | Expected on AB-620? |
|---|---|---|
| `multiple-choice` | Pick **1** correct answer, usually from 4 options. No partial credit | Yes, the most common |
| `multiple-response` | Pick the number of answers the question states, usually 2 from 5 options | Yes |
| `active-screen-dropdown` | Choose a value in each of two or more dropdowns to complete a configuration | Yes, common |
| `drag-and-drop` | Match items from a list to labelled targets; an item may be used once, more than once or not at all | Yes, common |
| `build-list` | Move the stated number of steps into the answer area and put them in order; there can be more steps than slots | Yes |
| `yes-no-statement-grid` | Mark each of several statements Yes or No; each one scores separately | Yes |
| `hot-area` | Select the stated number of areas on a screenshot | Possible |
| `active-screen` | Set dropdowns, option buttons or similar controls on a screenshot of the interface | Possible |
| `problem-solution-set` | Several questions share one problem; for each proposed solution answer Yes or No from **2** choices. **1** answer each, no partial credit, and you cannot go back | Possible |
| `case-study` | A long scenario, shown beside a set of questions, that you navigate by section | Possible |
| `lab` | Tasks in a live environment, at the end of the exam | Possible |
| `interlinear-dropdown` | Fill blanks in a sentence from dropdowns. Microsoft marks it experimental and says experimental types do not appear on the exam | No |

"Expected" in the last column is our reading of Microsoft's practice assessment, not a Microsoft
statement. Labs stay possible because 120 minutes is the duration Microsoft gives to exams that may
contain labs. Microsoft does not list which exams have them, and the exam's opening pages tell you
on the day.

**What the official practice assessment shows.** The rest of this section describes Microsoft's
50-question practice assessment for AB-620. It describes that set only, and it is a useful signal,
not a guarantee about your exam.

- **Every question is a scenario.** Each one opens with what you have ("You have a Microsoft
  Copilot Studio agent that uses generative orchestration"), often says what you plan to do, then
  states the need. A typical question runs to about 70 words, so read steadily.
- **Requirements come as bullets.** About two questions in five list two or three requirements
  after *that meets the following requirements*. One bullet states the outcome; another, such as
  *minimize ongoing maintenance* or *available only to that topic*, rules out the options that
  also work.
- **The question asks for a decision.** *What should you do?*, *What should you recommend?*,
  *Which configuration should you use?* or *How should you configure the approval?* No question
  asks for a bare definition.
- **Dropdowns and drag-and-drop are common.** About two questions in five are two-part
  configurations: pick a value for each of two settings, or drag the right item to each of two
  targets. The two settings usually interact, so decide them together.
- **Options are full actions, not single words.** *Add the flow to the topic by selecting Add a
  tool.* Several questions vary two settings across four options, so check both halves. The correct
  answer is often the shortest option, so length tells you nothing.
- **Some code is on screen.** A few questions show a YAML OpenAPI definition, a JSON excerpt of a
  workflow definition, or a query, and ask what happens or what to set. You read it; you never
  write it.
- **Multiple-response questions state the count** ("Which two …") and add *Each correct answer
  presents part of the solution*, meaning your choices work together.

**The practice assessment still follows the earlier outline.** Its questions are labelled with the
earlier objectives, and nearly a third of them test topics, generative answers nodes, Azure AI
Search or Application Insights, which the December 18 outline removed. It has no questions on
skills, memory, model choice, Foundry IQ or Fabric IQ. Use it to get used to the format, not to
decide what to study.

**How our practice tests present these formats.** Our practice tests run on a platform that offers
single-answer and multiple-answer questions only. A two-part dropdown or drag-and-drop becomes one
single-answer question whose options pair a value for each setting, a form Microsoft also uses.
Ordering questions offer complete sequences to choose from. Yes/No grids become *Which two
statements about … are true?* The knowledge tested is the same.

---

## Time strategy

You have 120 minutes of exam time. Five of those minutes are Microsoft's built-in allowance for a
break, and the clock keeps running while you are on one. If your exam has 50 questions, that is
about two and a quarter minutes each, which suits questions this long.

*DataCertLab preparation guidance.*

- **Read the question line first,** then the scenario. Knowing you are choosing an authentication
  setting tells you which sentence to look for.
- **Underline the limiting requirement.** Most questions offer two options that both work; the
  bullet about maintenance, scope or administration effort picks one.
- **Use Microsoft Learn sparingly.** It is open during the exam, but the clock runs while you
  search. Save it for a question you have flagged, after your first pass.
- **Answer everything on the first pass,** even when unsure, and mark it for review. A blank scores
  the same as a wrong answer.
- **On two-part questions, answer both parts.** Each part scores on its own.
- **Avoid breaks if you can.** After a break you cannot return to questions you saw before it, even
  ones you marked for review.

---

## Study strategy

*DataCertLab preparation guidance. Microsoft publishes the study guide, the AB-620T00 course and
the practice assessment, but does not set a study order. The sequence below is ours.*

1. **Start with Domain 1, Plan and configure agent solutions.** It is half the exam, and its
   planning decisions (identity, channels, governance) come back as constraints in the other two
   domains. Learn workflows next, then skills, then the agent's instructions, safety settings,
   memory and model choice.
2. **Then Domain 2, Integrate and extend agents in Copilot Studio.** Learn each way to extend an
   agent by what it is for: a connector or MCP server acts, a Copilot connector or an IQ source
   grounds answers, a connected agent takes over a whole job.
3. **Then Domain 3, Test and manage agents.** Learn which evaluation method checks what, how to
   read a test run, and how solutions, environment variables and pipelines move an agent between
   environments.
4. **Take Microsoft's practice assessment** for the format, knowing it still reflects the earlier
   outline.

For every pair of things that do neighbouring jobs, learn the one detail that separates them:

| Neighbours | The usual separating question |
|---|---|
| Prebuilt connector and custom connector | Does a prebuilt connector already have the action you need? |
| Knowledge and tool | Does the agent need to answer from information, or to act in another system? |
| Agent instructions and a fixed step | Must it happen every time at one point, or may the orchestrator decide? |
| User authentication and maker credentials | Must the call respect each user's own permissions? |
| Two evaluation methods | Are you checking meaning, exact words, required terms, or tool use? |
| Environment variable and hard-coded value | Must the value differ between development, test and production? |

### Hands-on practice

This exam rewards having built things. In an environment where you can build in Copilot Studio,
work through these once:

- Create an agent, write instructions that reference a tool, and test it.
- Build a workflow with an approval step and an error-handling branch, then add it to the agent as
  a tool.
- Add an MCP server and a connector as tools, and compare what each exposes.
- Create a skill and reference it from the agent's instructions.
- Connect a second Copilot Studio agent and give it a clear description.
- Create a test set, run it with two evaluation methods, and read the results.
- Put the agent in a solution with an environment variable, and deploy it with a pipeline.

---

## How this course maps to the exam

Each domain has one set of notes, named after the domain. The practice tests draw questions from
every domain in the proportions shown in the table above, and every question's explanation names
the outline objective it tests and links the Microsoft Learn page behind the answer.

---

## The last 24 hours

- Re-read the separating questions in the study strategy table.
- Skim the trap callouts in each domain's notes. Don't start anything new.
- Check your exam appointment, your ID, and, for an online exam, your room and system.
- Remember that Microsoft Learn is open during the exam but costs you clock time.

---

## Official sources

- [Study guide for Exam AB-620](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-620): skills measured as of December 18, 2026
- [Microsoft Certified: AI Agent Builder Associate](https://learn.microsoft.com/en-us/credentials/certifications/ai-agent-builder-associate/): certification page
- [Exam scoring and score reports](https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports)
- [Exam duration and exam experience](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience)
- [Practice assessment on AI Skills Navigator](http://aka.ms/AB620-PA): sign-in required
- [Exam sandbox](https://aka.ms/examdemo): try the exam interface and question formats

<!-- dcl:links:end — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

## 🎯 Practice for the AB-620 exam

The **DataCertLab AB-620 Practice Tests** are built from the same blueprint as these notes, and every question comes with a full explanation. Read a domain, test yourself on it, then go back to whatever your wrong answers point at.

👉 [Take the practice tests on Udemy](https://www.udemy.com/course/dcl-ab-620-microsoft-ai-agent-builder-associate-practice-tests/?referralCode=334986322F5128A48C93)

> 💡 **Tip:** Open the link in a new tab to keep these notes open for reference.

Learn → Practice → Review → Improve

[All certifications](../README.md)

<!-- /dcl:links:end -->
