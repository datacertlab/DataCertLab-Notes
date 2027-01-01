# Exam overview: Microsoft Certified: Power Platform Fundamentals (PL-900)

Read this page before you start studying, and again the week before your exam. It covers what the
exam is, how it is scored, what the questions look like, and what changed in the December 2026
outline, which is the one this course teaches.

Two kinds of thing are on this page, and they are kept apart. **Facts about the exam** come from
Microsoft's published material: the study guide, the certification page, the exam scoring and exam
duration pages, and Microsoft's own practice assessment. **Advice about preparing** (what to study
first, how to spend the clock) is ours, and is labelled where it appears.

PL-900 tracks the outline titled **Skills measured as of December 18, 2026**. The English exam
switches to it on that date. Microsoft says other languages follow about eight weeks later, so if
you sit the exam in another language before then, check the study guide for the outline your
language still uses.

---

## What the exam is

PL-900 is Microsoft's entry-level certification for Microsoft Power Platform. It tests whether you
can describe what each part of the platform is for and choose the right one for a business need:
Power Apps for apps, Power Automate for flows, Dataverse for business data, connectors for
integration, Power Pages for websites, and Copilot Studio for agents. It also tests how you use
Copilot and other AI features to build with them.

Microsoft describes the candidate as someone starting to build solutions with Power Platform. You
are not expected to be a developer. The exam asks you to recognise the right tool and describe how
it works, not to write formulas or code.

| | |
|---|---|
| Duration | **45** minutes of exam time, 65 minutes of seat time |
| Questions | Not published for PL-900. Microsoft says most of its exams have between 40 and 60 |
| Passing score | **700** on a scale of 1 to 1,000 |
| Delivery | Proctored, through Pearson VUE, or through Certiport if you are a student or educator |
| Prerequisites | None. PL-900 is not a prerequisite for any other certification |
| Microsoft Learn during the exam | Not available on Fundamentals exams |
| Price | Set by the country or region where you sit it |

<!-- dcl:links:details — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

> 🎯 **Ready to test yourself?** The **[DataCertLab PL-900 Practice Tests on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-practice-tests-k/?referralCode=476A9DB9D3ADC55CD558)** are built from the same exam blueprint as these notes, with a full explanation for every question.
>
> 🎬 **Prefer to watch?** The **[DataCertLab PL-900 video course on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-exam-prep/?referralCode=460CC1C3F4D64A45DBC9)** teaches the same exam in short lectures, with quizzes and 2 practice tests.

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
- **Multi-part questions earn a point per part.** On most questions with several parts, such as a
  grid of Yes/No statements, each correct part earns one point. A question with a single answer
  gives no partial credit.

---

## What is on it

Five content domains. Microsoft publishes each weight as a range; the middle column shows the share
each one gets once the ranges are scaled to add up to the whole exam.

| # | Domain | Published weight | Share of the exam | DataCertLab mock allocation (50 questions) |
|---|---|---|---|---|
| 1 | Describe the business value of Microsoft Power Platform | 5–10% | 7.7% | 4 |
| 2 | Manage the Microsoft Power Platform environment | 20–25% | 23.1% | 12 |
| 3 | Demonstrate the capabilities of Power Apps | 20–25% | 23.1% | 12 |
| 4 | Demonstrate the capabilities of Power Automate | 20–25% | 23.1% | 11 |
| 5 | Describe features and capabilities of agents in Microsoft Copilot Studio | 20–25% | 23.1% | 11 |

The last column is how this course splits each 50-question practice test. It is our choice,
rounded from the weights, not a distribution Microsoft prescribes. Microsoft's own 50-question
practice assessment splits almost the same way.

Domain 1 is small, but every other domain relies on it: it is where you learn what each product is
for. Domains 2 to 5 carry about the same weight each, so none of them can be skipped.

### 1. Describe the business value of Microsoft Power Platform

What each product is for and why a business would use it: Power Apps to build applications, Power
Automate to automate processes, Dataverse to organise business data, connectors to integrate
services and data, Power Pages to build websites, Copilot and generative AI features across the
platform, and Copilot Studio to create agents. Questions here describe a business need and ask
which product meets it.

### 2. Manage the Microsoft Power Platform environment

Two halves. **Dataverse:** how it differs from a traditional database; tables, columns and
relationships; forms and views; the options for business logic, including Power Fx; and using AI to
create and edit tables, columns and relationships. **Administration and governance:** environments,
the security model, data privacy and accessibility, monitoring and analytics, and application
lifecycle management (ALM) with pipelines.

### 3. Demonstrate the capabilities of Power Apps

Use cases and capabilities of canvas apps, model-driven apps, plan agents and code apps, and how to
use AI to create a canvas app, a model-driven app, and AI-powered apps through the new vibe
experience. The questions ask which kind of app fits a need, and what the AI building experiences
create, ask and wait for you to approve.

### 4. Demonstrate the capabilities of Power Automate

Use cases for cloud flows and desktop flows, and for approvals, Microsoft Teams, Outlook,
SharePoint, Forms and document automation. Connector triggers and actions for cloud flows, and
using AI to create and modify cloud flows and desktop flows.

### 5. Describe features and capabilities of agents in Microsoft Copilot Studio

Building agents: use cases, knowledge sources, tools (including MCP servers), and publishing to
channels. Managing agents: monitoring usage and adoption, and agent evaluation.

---

## What changed in the December 2026 outline

PL-900 has had three outlines in eighteen months. The study guide's change log covers only the
latest revision and marks its rows as minor, so the differences below come from comparing the
outlines bullet by bullet.

**July 2026 rewrote the exam.** The Power Pages domain went, and a domain on agents in Copilot
Studio replaced it. Weights moved to the five you see above. Hands-on build steps (adding controls
and containers, sharing apps, editing forms, creating flows step by step) were replaced by use
cases and AI-assisted creation. Monitoring and analytics, ALM with pipelines, code apps and the
vibe experience arrived.

**December 18, 2026 trimmed it.** These left the outline:

| Removed | What it means for you |
|---|---|
| Building agent conversation paths by using topics | Topics are no longer a skill to study. Expect them only as a wrong option |
| Use cases and capabilities for Microsoft Agent 365 | Agent 365 is no longer on the exam |
| Agent flows, named as a kind of tool | The tools bullet now names MCP servers only |

And these changed wording: *Plan designer* became **plan agents**, *the vibe experience* became
**the new vibe experience**, *generative AI features* became **Copilot and generative AI
features**, and *agent evaluations* became **agent evaluation**.

**Removed topics can still appear as wrong options.** A question about a Copilot Studio agent may
offer a topic, an agent flow or Agent 365 as a choice. Recognise them, and know they are not what
the outline now asks you to describe.

**One name to recognise.** Microsoft renamed Azure Active Directory (Azure AD) to **Microsoft Entra
ID**. Questions use the new name.

---

## What the questions look like

Microsoft does not publish which formats PL-900 uses. Its exam sandbox defines all of them, and the
table below gives each one in plain words.

| Format | What you do | Expected on PL-900? |
|---|---|---|
| `multiple-choice` | Pick **1** correct answer, usually from 4 options. No partial credit | Yes, the most common |
| `multiple-response` | Pick the number of answers the question states, usually 2 or 3 from 4 or 5 options | Yes |
| `active-screen-dropdown` | Complete a sentence by choosing from a dropdown | Yes |
| `yes-no-statement-grid` | Mark each of several statements Yes or No; each one scores separately | Yes |
| `drag-and-drop` | Match items from a list to labelled targets; there can be more items than targets | Yes |
| `hot-area` | Select the stated number of areas on a screenshot | Possible |
| `active-screen` | Set dropdowns, option buttons or similar controls on a screenshot of the interface | Possible |
| `build-list` | Move the stated number of actions into the answer area and put them in order; there can be more actions than slots | Possible |
| `problem-solution-set` | Several questions share one problem; for each proposed solution answer Yes or No from **2** choices. **1** answer each, no partial credit, and you cannot go back | Possible |
| `interlinear-dropdown` | Fill blanks in a sentence from dropdowns. Microsoft marks it experimental and says experimental types do not appear on the exam | No |
| `case-study` | A long scenario shared by a set of questions | Not expected on a Fundamentals exam |
| `lab` | Tasks in a live environment | Not expected on a Fundamentals exam |

"Expected" in the last column is our reading of Microsoft's practice assessment, not a Microsoft
statement.

**What the official practice assessment shows.** The rest of this section describes Microsoft's
50-question practice assessment for PL-900. It describes that set only, and it is a useful signal,
not a guarantee about your exam.

- **Most questions are short scenarios.** One or two sentences say what you have ("You have a
  Copilot Studio agent", "A company uses Dataverse"), then "You need to …", then a short question
  on its own line, such as *What should you configure?* or *Which type of flow should you create?*
  A typical question is about 40 words.
- **The question asks for a decision.** You choose a product, a flow type, a column type, an
  environment type, a role or an agent component. Very few questions ask for a bare definition.
- **Some questions add a constraint line.** *The solution must minimize development effort* or
  *must follow the principle of least privilege*. When two options both work, that line decides.
- **Options are short and alike.** Usually four products, four flow types or four agent parts,
  each a few words long. The correct answer is rarely the longest option, so length tells you
  nothing.
- **Multiple-response questions state the count** ("Which two …", "What are three …") and add one
  of two lines. *Each correct answer presents part of the solution* means your choices work
  together. *Each correct answer presents a complete solution* means each choice works on its own.
- **Yes/No grids have three statements.** In the practice assessment, every grid had a mix of true
  and false statements, so do not expect all three to be the same.
- **No formulas or code on screen.** Power Fx is named in the outline, but no question asked you to
  read or write it.
- **The newest questions test what AI does on its own.** What Copilot or an app-building
  experience creates for you, what it asks you, and what it waits for you to approve. Learn these
  boundaries, not only the headline feature.

**A few practice-assessment questions cover topics that have left the outline**, such as sharing
an app, restoring an earlier app version, cloud flow templates and topics. If you take the
assessment, don't spend study time on those questions. This course teaches the December 18, 2026
outline only.

**How our practice tests present these formats.** Our practice tests run on a platform that offers
single-answer and multiple-answer questions only. Sentence completions keep Microsoft's
instruction line and become single-answer questions. Yes/No grids become *Which two statements
about … are true?* Matching becomes the single decision it tests. The knowledge tested is the same.

---

## Time strategy

You have 45 minutes of exam time. Five of those minutes are Microsoft's built-in allowance for a
break, and the clock keeps running while you are on one. If your exam has 50 questions, that is
just under a minute each, which is enough when you read with a purpose.

*DataCertLab preparation guidance.*

- **Read the question line first,** then the scenario. Knowing you are choosing a flow type tells
  you which detail to look for.
- **Find the one detail that decides it.** A button means one kind of flow, a schedule another,
  an application without an API a third. Most questions turn on one phrase.
- **Answer everything on the first pass,** even when unsure, and mark it for review. A blank scores
  the same as a wrong answer.
- **On multiple-response questions, count your selections** against the number asked for.
- **Avoid breaks if you can.** After a break you cannot return to questions you saw before it, even
  ones you marked for review.
- **On the second pass,** change an answer only when you can name the requirement your first
  choice misses.

---

## Study strategy

*DataCertLab preparation guidance. Microsoft publishes the study guide, learning paths and the
practice assessment, but does not set a study order. The sequence below is ours.*

1. **Start with Domain 1, Describe the business value of Microsoft Power Platform.** It is small,
   and it is the vocabulary every other domain assumes: what each product is for.
2. **Then Domain 2, Manage the Microsoft Power Platform environment.** Dataverse comes first
   because apps, flows and agents all store data in it. Then environments, security roles and
   data policies, which the later domains assume.
3. **Then Domain 3, Demonstrate the capabilities of Power Apps,** as choices: which kind of app
   fits which need, and what each AI building experience creates.
4. **Then Domain 4, Demonstrate the capabilities of Power Automate.** Learn the flow types by the
   trigger that picks each one, then connector triggers and actions.
5. **Then Domain 5, Describe features and capabilities of agents in Microsoft Copilot Studio.**
   Learn each agent component by its one job: knowledge answers, a tool acts, a channel is where
   users reach the agent.
6. **Take Microsoft's practice assessment.** The certification page links the new version on AI
   Skills Navigator (sign-in required) and recommends it over the older one on Microsoft Learn,
   which Microsoft no longer updates.

For every pair of things that do neighbouring jobs, learn the one detail that separates them:

| Neighbours | The usual separating question |
|---|---|
| Canvas app and model-driven app | Do you start from the layout and many data sources, or from Dataverse data and its forms? |
| Instant, automated and scheduled cloud flows | What starts it: a person, an event, or the clock? |
| Cloud flow and desktop flow | Does the system have a connector or API, or only a screen to click through? |
| Choice and Choices columns | Can a row hold one value, or several? |
| Security role and data loss prevention policy | Are you controlling who sees data, or which connectors can be used together? |
| Knowledge source and tool | Does the agent need to answer from information, or to act in another system? |
| Agent evaluation and test chat | Do you need a repeatable test across versions, or to try a conversation by hand? |

### Hands-on practice

The exam asks you to describe, not build, but seeing each product once makes the scenarios
familiar. The Power Apps Developer Plan gives you a free development environment for Power Apps,
Power Automate and Dataverse. Microsoft is deprecating unmanaged developer environments, so read
the plan's page for the current terms before you sign up.

- Create a Dataverse table with a Choice column and a Choices column, and look at its main form and
  a view.
- Describe an app in plain language to the AI app-building experience and see what it proposes
  before it builds anything.
- Build a cloud flow with an automated trigger, and one with a manual trigger, and compare them.
- Create a Copilot Studio agent, add a knowledge source and a tool, and test it in the test chat.

---

## How this course maps to the exam

Each domain has one set of notes, named after the domain. The practice tests
draw questions from every domain in the proportions shown in the table above, and every question's
explanation names the outline objective it tests and links the Microsoft Learn page behind the
answer.

---

## The last 24 hours

- Re-read the separating questions in the study strategy table.
- Skim the trap callouts in each domain's notes. Don't start anything new.
- Check your exam appointment, your ID, and, for an online exam, your room and system.
- Remember that you will not have Microsoft Learn during the exam.

---

## Official sources

- [Study guide for Exam PL-900](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900): skills measured as of December 18, 2026
- [Microsoft Certified: Power Platform Fundamentals](https://learn.microsoft.com/en-us/credentials/certifications/power-platform-fundamentals/): certification page and practice assessment
- [Exam scoring and score reports](https://learn.microsoft.com/en-us/credentials/support/exam-scoring-reports)
- [Exam duration and exam experience](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience)
- [Exam sandbox](https://aka.ms/examdemo): try the exam interface and question formats
- [Power Apps Developer Plan](https://learn.microsoft.com/en-us/power-platform/developer/plan)

<!-- dcl:links:end — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

## 🎯 Practice for the PL-900 exam

The **DataCertLab PL-900 Practice Tests** are built from the same blueprint as these notes, and every question comes with a full explanation. Read a domain, test yourself on it, then go back to whatever your wrong answers point at.

👉 [Take the practice tests on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-practice-tests-k/?referralCode=476A9DB9D3ADC55CD558)

🎬 [Watch the video course on Udemy](https://www.udemy.com/course/dcl-pl-900-microsoft-power-platform-fundamentals-exam-prep/?referralCode=460CC1C3F4D64A45DBC9)

> 💡 **Tip:** Open the link in a new tab to keep these notes open for reference.

Learn → Practice → Review → Improve

[All certifications](../README.md)

<!-- /dcl:links:end -->
