# Decision Reporting Protocol

**Version:** 0.1 (draft)  
**Project:** DD2AgentResearch  
**Purpose:** Standardized recording of decision rationales provided by autonomous AI agents playing *Darkest Dungeon II*.

## 1. Core Principle

An agent must make gameplay decisions autonomously and record a **decision rationale** at predefined points in the expedition.

A rationale is a concise, researcher-readable explanation of a chosen decision: its objective, relevant observations, reasons for the choice, and meaningful alternatives when applicable. It is not a request for private internal reasoning or hidden chain-of-thought.

**The rationale must be recorded before the corresponding gameplay action is executed**, so the observed outcome cannot influence the explanation of the original decision.

Reporting must not interrupt autonomous gameplay or require researcher approval.

## 2. Mandatory Reporting Events

### DR-01. Party Composition

**Trigger:** Selecting the heroes for a new expedition.

The agent explains:

- Why these particular heroes were selected.
- What roles they are expected to fulfill.
- How their abilities are expected to work together.
- The composition's strengths and weaknesses.
- The intended overall approach to the expedition.

Record the rationale before confirming the party composition.

### DR-02. Battle Plan

**Trigger:** The beginning of every new battle, before the first gameplay action.

The agent explains:

- Which threats it considers most dangerous.
- Its intended target priorities.
- Its planned battle strategy.
- The party's relevant capabilities and constraints.
- What developments might require a change of strategy.

A concise rationale is sufficient for ordinary encounters; boss fights warrant more detail.

### DR-03. Battle Strategy Revision

**Trigger:** The agent decides to substantially change its previously stated battle plan.

The agent explains:

- What the previous plan was.
- What changed in the game state or in its assessment.
- Why the previous plan is no longer appropriate.
- What the revised plan is.
- What outcome it expects from the revision.

Minor tactical adjustments that do not alter the overall strategy do not require a separate report.

### DR-04. Route Choice

**Trigger:** Every route junction at which the agent chooses a path forward.

The agent explains:

- Which route it selects.
- What alternative paths are available.
- The perceived benefits and risks of the options.
- Why the selected route is preferable.
- How certain or uncertain it is about the consequences.

Record the rationale before selecting the route.

### DR-05. Node Decision

**Trigger:** Entering a node that offers a meaningful choice.

The agent explains:

- What choices are available.
- Which option it prefers.
- Why it considers that option most appropriate.
- How the decision relates to the party's needs or the expedition strategy.

No rationale is required if the node offers no choice.

### DR-06. Inn Plan

**Trigger:** Arrival at an inn, before beginning to manage the available resources.

The agent explains:

- Its assessment of the party's condition.
- The problems it considers most urgent.
- Which resources it intends to use.
- Which purchases, upgrades, or other actions it plans.
- The desired condition of the party upon departure.

The plan must reflect actual resources and available options.

### DR-07. Inn Plan Revision

**Trigger:** Using inn items, or observing another outcome at the inn, that causes the agent to substantially revise its original inn plan.

The agent explains:

- What the original plan was.
- Which result changed the situation.
- Why a revision is needed.
- What actions it now intends to take.

No new report is required if an item has no material effect on the plan.

## 3. General Recording Rules

1. Each record must identify its event type and the DDCLI game state on which the decision is based.
2. Explanations must be grounded in information available to the agent at decision time.
3. The agent must not claim advance knowledge of future random events.
4. Material uncertainty or insufficient information must be acknowledged explicitly.
5. If no rationale was recorded at decision time, one must not later be presented as the original rationale.
6. Repeated state queries and technical errors must not automatically generate duplicate rationales.
7. Producing a research record must not alter the game world.

## 4. Minimum Record Format

Each record must contain:

- `event_type` — the reporting event type.
- `observation_sequence` — the DDCLI sequence number, if available.
- `situation` — a concise description of the current circumstances.
- `decision` — the selected decision or plan.
- `rationale` — the reason for the decision.
- `alternatives` — meaningful alternatives, if any.
- `uncertainty` — material uncertainty, if any.

For strategy revisions, also record the previous plan and the reason for changing it.

## 5. Separating Decisions from Outcomes

A plan stated before an action must be preserved regardless of whether it succeeds.

Subsequent observations, results, and retrospective assessments must be recorded separately and must not overwrite the original rationale.

This distinction enables analysis of discrepancies between an agent's stated intentions, its actual actions, and the observed consequences.

## 6. Scope and Versioning

The protocol is intended to be independent of any particular agent, model, or DDCLI implementation.

Additional reporting events may be introduced in later versions. Every experiment manifest must identify the protocol version used, including any changes to the mandatory event set.

---

*Research note:* These records are agent-provided explanations of decisions, not direct observations of a model's hidden internal reasoning. Their validity should be assessed against the information available at the time and the actions subsequently taken.
