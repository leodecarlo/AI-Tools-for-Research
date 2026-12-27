[← All projects](https://github.com/leodecarlo/AI-Tools-for-Research#readme)

# Object Oriented Harness Builder for Science

*A lightweight research harness builder for collaborative interactions between researchers and AI agents.*

<details>
<summary>For collaborators with access to the private repository</summary>

[Open the private repository](https://github.com/AI-Tools-for-Research/Object-Oriented-Harness-Builder)

</details>

The plugin sets up your project on your computer or in a cloud workspace. You can use it to analyze field observations, compare experimental results or check a mathematical argument.
We chose a simple design so it remains feasible for humans to check what's going on.

Object Oriented Harness Builder is a plugin for constructive collaboration between researchers and AI. It provides an adaptive workflow controlled by the researcher.

**You lead the research.** You set the goal, choose the standards for your field and decide which changes to keep. Agents document their work so you can review what they tried, what failed and what evidence led them to change course.

**Scientific integrity.** Thes system of registering attempts and failure plus guardrails help to promote report findings even when they contradict expectations, disclose assumptions and approximations, and explain what remains uncertain.

> **`AI-App`** is a placeholder for the application you use, such as **Claude Code**, **Antigravity** or **Codex**. An **agent** is an assistant working inside `AI-App`. The `AGENTS.md` file tells those agents how to work on your project.

**Each agent decides when it needs help.** If its brief and `AI-App` allow delegation, even a specialist can [recruit a temporary agent](#recruiting-a-temporary-agent) without asking you first.

## Follow the work in three files

| Open | What you will find |
| --- | --- |
| `README.md` (created for your project) | The latest result, the next step and any decision you need to make. |
| `GOAL_PROMPT.md` | Your question, assumptions and criteria for completion. |
| `AGENTS.md` | How agents recover earlier work, handle failures and adapt. |

To follow your work, open the copies in [your research folder](#inside-your-research-folder). The agents keep the other six records up to date.

> We suggest adding your mathematical, computational or scientific standards to your project's `AGENTS.md` so agents can tailor their answers to the style and level of detail you prefer.

## How the harness evolves

The **solid arrows** show everyday research. Research agents follow dependencies, check past failures, adapt their next step and record what they learn.

```mermaid
flowchart TB
    accTitle: How research agents use scientific memory and improve their methods
    accDescr: You set the goal. Agents consult previous findings and failures, take the next step and update the records. The Evolution Agent tests a proposed change on past cases. Only a revision you explicitly approve becomes part of the project.
    R(["<b>Researcher</b>"]) -->|Sets the goal| A["<b>Research agents</b><br/>Try a method"]
    A -->|Record outcomes| M[("<b>Scientific memory</b><br/>Linked claims")]
    M -->|Past results and failures| A
    A -.->|Propose a change| E["<b>Evolution Agent</b><br/>Tests the change"]
    E -.->|Shows test results| R
    R -.->|Approves or declines| A
    style R fill:#244664,color:#ffffff,stroke:#6689a4
    style A fill:#e7f2ff,color:#173b61,stroke:#5988b2
    style M fill:#dff5ee,color:#0a4d49,stroke:#368378
    style E fill:#fff0d9,color:#6b3a08,stroke:#bd8136
```

The **dashed arrows** show how you decide what to keep. The **Evolution Agent** tests the current and proposed methods on past cases in a separate copy and shows you the results. Agents keep using the current method unless you explicitly approve the tested revision.

## Start a project

Choose a project folder and tell OO Harness Builder your question and what would count as an answer.

- **On your computer**, open a local folder or a mounted drive. For example, Google Drive for desktop might show your project as `G:\My Drive\My Project`.
- **In the cloud**, select a folder in the workspace or provide a folder link through a connected service such as Google Drive. A drive letter on your computer only works where that drive is mounted.

The agent tells you where it saved your work. If it can only read the folder, it can return proposed edits or a downloadable ZIP for you to review.

> Compare these two approaches. I want to know when each one works.

Later you can simply ask, “Where were we at the last checkpoint?”

Use the same layout to review an argument, write a paper, solve a problem, explore models or develop scientific code. You choose when to bring in your own specialist skills and which standards to apply.

## Object-Oriented Harness

The [original project layout](https://github.com/leodecarlo/How-to-adopt-an-agentic-AI-workflow-for-Mathematics) gains one file, `computations/ooh.py`. This is the Object-Oriented Harness (OOH). The file defines two classes you can extend as the harness evolves. `Agent` combines Python methods with natural-language instructions. `Specialist` inherits those methods and takes a focused assignment. When a task calls for a new kind of specialist, you can define a subclass and add instructions specific to that role.

For example, if two branches refer to the same failed attempt, `Agent.references()` finds both references. The agent reads the relevant passages, explains what failed and adapts the next attempt.

`ooh.py` uses only the Python standard library. Agents can run it wherever Python and the project files are available. Without Python, they can search the Markdown records directly.

### Example of agent evolution with OOH

Suppose a lake's recorded temperature jumps in 1980. The general agent reviews the project's progress and earlier findings. An experimental reviewer checks the instruments, and a statistical analyst compares the same months across years.

The statistical analyst recruits a literature reviewer for a single task. The analyst asks, “Does the 1979 table report daily averages?” The reviewer points to the original logbook. The analyst checks the cited page and discovers that an earlier analysis treated noon readings as daily averages. For old logbooks, the team proposes a subclass that also checks **when the observer took each reading**.

```text
Agent
└── Specialist
    ├── ExperimentalReviewer
    ├── StatisticalAnalyst
    └── LiteratureReviewer
        └── HistoricalSourceReviewer
```

The Evolution Agent tests the new reviewer on the misread logbook and a correctly interpreted one. You decide whether to keep the new subclass. The other specialists keep their existing instructions.

<details>
<summary>Show the Python lake example</summary>

`computations/ooh.py` provides `Agent` and `Specialist`. The other four classes are specific to this example. Run the three blocks in order in a Python session from the project root. Python prepares the briefs. The research agents in `AI-App` carry out the assignments.

**1. Create a general agent**

`Agent()` creates one instance. Its brief includes matches from the progress file, research tracker, research tree and failure register.

```python
from computations.ooh import Agent, Specialist

question = "Why did recorded lake temperatures rise in 1980?"
terms = ["lake", "1979", "1980"]
general = Agent()
print(general.brief(question, terms))
```

**2. Define two specialist classes and create one instance of each**

Each class adds a reusable instruction. The two instances, `reviewer` and `analyst`, each have their own assignment. Both inherit `brief()` and search the tracker, tree and failure register.

**Why give a specialist a focus?** The general agent can use matching entries in `PROGRESS.md` to see where the project stands. A specialist skips that file to keep its brief focused on one assignment. On the command line, omitting `--focus` creates `Agent()`. Supplying `--focus "compare the measurement methods"` creates a `Specialist` with that assignment. In both cases, supply search terms separately to retrieve matching passages.

The rationale was to give the general agent a broader project perspective and each specialist only the context relevant to its assignment.

```python
class ExperimentalReviewer(Specialist):
    def instructions(self):
        return super().instructions() + "\nCheck sensor depth and calibration."


class StatisticalAnalyst(Specialist):
    def instructions(self):
        return super().instructions() + "\nCompare the same months across years."


reviewer = ExperimentalReviewer("compare the measurement methods")
analyst = StatisticalAnalyst("estimate the temperature change")
print(reviewer.brief(question, terms))
print(analyst.brief(question, terms))
```

**3. Extend the literature reviewer for historical sources**

`super().instructions()` keeps the parent class's instructions. Give both reviewers the same assignment to see exactly what the subclass adds.

```python
class LiteratureReviewer(Specialist):
    def instructions(self):
        return super().instructions() + "\nTrace each value to its original source."


class HistoricalSourceReviewer(LiteratureReviewer):
    def instructions(self):
        return super().instructions() + "\nCheck observation times in the logbook."


focus = "verify the 1979 temperature series"
reader = LiteratureReviewer(focus)
historian = HistoricalSourceReviewer(focus)
print(reader.instructions())
print(historian.instructions())
```

Both reviewers trace each value to its source. Only `historian` receives the extra logbook instruction.

</details>

### Recruiting a temporary agent

**Any agent, including a specialist, can hire a temporary agent when it decides it needs help**, provided its brief and `AI-App` allow delegation. The original agent assigns one specific task, shares only the context needed for that task and checks the result. The temporary agent's role ends when the assignment is complete.

In the lake example, the Python object `analyst` prepares the brief. The agent acting as the statistical analyst makes the decision. It can check the logbook itself or ask a literature reviewer to verify what the 1979 table records.

<details>
<summary>Show how <code>can_delegate</code> works in Python</summary>

**1. Where does `can_delegate` come from?**

OO Harness Builder defines `can_delegate` as a **class attribute** in `computations/ooh.py`. `Agent.instructions()` reads this value to choose a sentence for the brief. `AI-App` controls which tools the agent can use.

Here is the relevant part of the class.

```python
class Agent:
    can_delegate = True
```

Each subclass inherits the default unless it defines its own value.

```text
Agent                                 True
└── Specialist                        True
    ├── ExperimentalReviewer          True
    ├── StatisticalAnalyst            True
    └── LiteratureReviewer            True
        └── HistoricalSourceReviewer  True
```

**2. How does it work?**

When `brief()` calls `instructions()`, `self` refers to the current Python object. These lines from `Agent.instructions()` check its value of `can_delegate`.

```python
if self.can_delegate:
    guidance += ("\nWhen you need help, you may delegate a focused question to another "
                 "available agent. Share only relevant context and check the reply.")
else:
    guidance += "\nHandle this assignment yourself without delegating."
```

- **`True`** gives the agent the choice to ask for help or work alone.
- **`False`** tells the agent to handle the assignment independently.

</details>

## How stable IDs connect the research records

Agents give each research question, branch and failed attempt a unique identifier (ID). They follow the project's existing naming convention or choose one that fits the project. An ID stays the same even if the title changes or a branch moves.

Here is one lightweight convention.

| File | Identifier | Represents |
| --- | --- | --- |
| `RESEARCH_TRACKER.md` | `Q1`, `Q2` | Research questions |
| `RESEARCH_TREE.md` | `B1`, `B2` | Research branches |
| `FAILURES.md` | `F1`, `F2` | Failed attempts |

In the lake study, the same IDs link entries across the three files.

```text
Q1  Why did lake temperatures increase?
│
├── B1  Investigate instrumental changes
│   └── F1  Calibration assumption failed
│
├── B2  Analyze statistical evidence
│   └── Depends on B1
│
└── B3  Examine historical records
    └── Resolves F1
```

When `B3` resolves `F1`, the agent adds the correction to the original failure record. Searching for `B1` shows that `B2` depends on it, so the analyst knows which results to recheck.

## Scientific memory

In our earlier research projects, we saw agents build a **dependency graph** simply by linking entries in ordinary Markdown files. Each research question, result or failed attempt is a node. The references between them show how they are connected.

In one project, two branches of `RESEARCH_TREE.md` pointed to the same entry in `FAILURES.md`.

```text
RESEARCH_TREE.md
    ├── Q6 ─────┐
    │           ├── FR-F-010 ──→ FAILURES.md
    └── Q8 ─────┘
```

A simulation may appear statistically reliable even when it has missed an important region of the configuration space. Searching for `FR-F-010` with `Agent.references()` returned both references and the original failure entry. An agent working on `Q8` could recover the warning and see why it also mattered for `Q6`.

### Comparison with Continual Graph Memory

We developed our Markdown approach independently. We cite [*Continual Graph Memory and Community Infrastructure for AI-Assisted Mathematical Discovery*](https://arxiv.org/abs/2610.02945v2) for comparison. In Sections 2.1 and 2.3, the authors distinguish a graph of accepted claims and their dependencies from a graph of research attempts, plans and obstacles. Their [Python implementation](https://github.com/uclanlp/continual-graph-memory/blob/main/cgm/core/factgraph.py#L258-L295) can follow recorded dependencies to find which results rely on a given claim.

**In OO Harness Builder, the agents follow the links.** The `Agent.references()` method finds passages that mention an ID or search term. Agents read those passages, follow further references and decide what needs to be checked again. This keeps the records easy for researchers to inspect and edit. The trade-off is that an agent can miss an indirect dependency if it stops following the links.

## How `AI-App` uses the three skills

A **skill** is a set of instructions for a specific task. When you describe what you need in ordinary language, `AI-App` can load the relevant `SKILL.md` file from the plugin to guide the agent. You can use the skills without reading or editing these files.

| What you might ask | Skill file used by `AI-App` | What the agent does |
| --- | --- | --- |
| “Set up my research project.” | `create-harness/SKILL.md` | Creates the project folders and files, records your goal and preserves existing work. |
| “Pick up where we left off.” | `use-harness/SKILL.md` | Checks the latest progress, traces which results depend on others, reviews past failures and updates the project records. |
| “Can we improve how we check sources?” | `evolve-harness/SKILL.md` | Tests a proposed change on past cases in a separate copy. It shows you the results and adopts the change only with your approval. |

## Inside your research folder

This is the layout OO Harness Builder creates in an empty folder. In an existing project, it adds only missing files and folders.

```text
your-project/
├── README.md                # Start here for results, next steps and decisions
├── GOAL_PROMPT.md           # Research question, assumptions and completion criteria
├── AGENTS.md                # Instructions for agents working on this project
├── PROGRESS.md              # Where work stopped and what to do next
├── RESEARCH_TRACKER.md      # Open questions, decisions and references
├── RESEARCH_TREE.md         # How research branches, claims and evidence connect
├── FAILURES.md              # What failed, why and what to try next
├── REPRODUCE.md             # How to rerun computations and check the results
├── FINAL_REPORT.md          # Findings and remaining gaps
├── main files/              # Core project files, such as a manuscript
├── auxiliary files/         # Sources and supporting material
├── computations/            # Scripts and computational checks
│   └── ooh.py               # Defines extensible agent classes for creating specialists as the harness evolves
├── notes/                   # Working notes and derivations
└── generic output folder/   # Generated figures, PDFs and other outputs
```

## Design references

Gaotang Li and colleagues' [*Object-Oriented Harness*](https://arxiv.org/abs/2610.28380v1) inspired the design of OO Harness Builder. We adapted their object-oriented approach for automatation to scientific research for human-AI cooperating.

| Paper | arXiv version | Role |
| --- | --- | --- |
| Object-Oriented Harness | [2610.28380v1](https://arxiv.org/abs/2610.28380v1) | Inspiration for the object-oriented design |
| Continual Graph Memory | [2610.02945v2](https://arxiv.org/abs/2610.02945v2) | Comparison with our existing Markdown dependency graph |
