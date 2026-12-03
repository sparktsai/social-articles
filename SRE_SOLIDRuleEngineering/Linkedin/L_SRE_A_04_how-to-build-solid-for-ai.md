# SOLID for AI Is More Than Putting Five Principles in a Prompt

If AI-generated code still needs to adhere to SOLID, the most straightforward approach seems to be adding the five principles to the prompt:

> Follow SRP, OCP, LSP, ISP, and DIP to produce code that is easy to maintain.

AI can usually understand this request and generate Class, Interface, and Dependency Structure that appear reasonable.

But this isn't SOLID for AI yet.

This is because the key concepts of SOLID – Responsibility, Reason to Change, Extension, Substitution, Client, and Policy – all require requirement semantics for their determination.

## Implicit Assumptions of SOLID for Humans

Traditional SOLID implicitly assumes that its user is a human developer.

Humans can:

- Discuss requirements with stakeholders;
- Understand the business context;
- Be aware of past design decisions;
- Identify potential Change Drivers;
- Ask questions about unclear information;
- Remember the trade-offs accepted by the team;
- Make situational judgments when principles conflict.

Therefore, the statement "A class should have only one reason to change" can remain highly concise.

Where does reason come from? It is assumed to be understood by humans.

```text
SOLID for Human
= Design Principles
+ Human Semantic Judgment
```

## AI lacks the same semantic sources

AI can only use what's available during the current execution:

- Prompt;
- Code;
- Test;
- Issue;
- File;
- Current Diff;
- Searchable information within the repository.

If the Design Rationale contains human memories, past meetings, chats, or documents that have not been loaded, they effectively do not exist for that particular AI session.

Therefore, the model can only infer Responsibility and Change Driver from Code Shape.

This is the core difference that SOLID for AI must address.

## The First Shift: From Code-First to Requirement-First

A typical AI SOLID Review may involve:

```text
Read Code
→ Identify Branches, Dependencies, and Large Methods
→ Infer Responsibility and Variation
→ Suggest splitting or abstracting
```

SOLID for AI should be changed to:

```text
Obtain Requirements, Actors, Policies, and Constraints
→ Identify Change Drivers
→ Map to program unit
→ Check Responsibility and Variation Boundary
→ Assess the impact of the change
```

Code is still necessary evidence, but it cannot be the sole source of requirement semantics.

## The Second Shift: Distinguishing Programmatic Reasoning from Requirement-Based Semantic Reasoning

What AI can see from the code:

- Branch;
- Dependency;
- Call Graph;
- Duplicate Code;
- Method size;
- Interface and Inheritance.

These are structural signals.

The semantic requirements need to be answered:

- Who will request the change?
- Why change?
- Which policy will change?
- Which behaviors must change together?
- Which behaviors should be independent of each other?
- Which contracts must be maintained?

Therefore, AI's design judgments must at least distinguish between:

### Code Fact

Facts that can be directly confirmed by the Repository, such as a Method calling three Dependencies.

### Requirement Fact

Facts supported by Requirements, Acceptance Criteria, or confirmed decisions.

### Semantic Inference

Semantics inferred from Code, Test, and Caller, such as a Branch that may represent different Policies.

### Missing Context

Information that might change the conclusion but is currently unavailable.

AI cannot directly write "there is a Branch" as "there is an independent Strategy."

## The Third Transformation: Every Change Must Have a Foundation

Each Responsibility, Variation Point, Extension Point, and Abstraction should be able to answer:

> Which Actor, Requirement, Policy, Constraint, or Change Scenario does it come from?

```text
Requirement Source
→ Change Driver
→ Design Boundary
→ Code Structure
```

If no Requirement Source can be found, this variability may simply be imagined from the Code Shape.

```text
Branch / Similar Code / Large Method
→ Speculate on possible future changes
→ Create Abstraction
→ Requirement Source not found
```

This is unfounded volatility.

It causes the system to pay for today's complexity for a future with no evidence.

## The Fourth Shift: Allowing for Uncertainty

AI is often expected to provide complete answers.

However, design analyses often lack:

- External Caller;
- Business Policy;
- Ownership;
- Change History;
- Transaction Constraint;
- Complete Requirement.

In these circumstances, a reasonable conclusion may be:

> Currently, structural signals can be confirmed, but they are not sufficient to prove the existence of an independent axis of variation.

SOLID for AI must allow for the Unknown and the Uncertain, rather than automatically converting a lack of Context into a Pass or Fail.

## The Fifth Shift: Preserving the Design Rationale

AI maintenance requires more than just the latest code.

It also requires:

- Requirement Context；
- Architecture Decision；
- Change Driver；
- Boundary Rationale；
- Accepted Trade-off；
- Known Uncertainty。

Otherwise, the next agent will still only be able to infer the requirements from the code.

AI can regenerate code, but it cannot regenerate Design Rationale that has never been saved.

## The Sixth Transformation: Simultaneously Supporting Human and Agent Legibility

The main concerns of traditional maintainability are:

> Can the next Human Developer understand and modify the system?

The AI era will also bring:

> Will the next AI Agent be able to acquire sufficient semantics to understand why boundaries exist?

Therefore, maintainability includes:

1. **Human Legibility**: Humans can understand the Code, Design, and Change Impact.
2. **Agent Legibility**: AI can obtain Requirements, Constraints, and Boundary Rationales.

Having a fixed program structure alone does not equate to Agent Legibility. What truly matters is whether the relationship between the structure and the requirements is accessible.

## The Components of SOLID for AI

The differences between the two can be summarized as follows:

```text
SOLID for Human
= Design Principles
+ Human Semantic Judgment
```

```text
SOLID for AI
= Design Principles
+ Accessible Requirement Context
+ Bounded Inference
+ Traceable Evidence
+ Explicit Uncertainty
+ Persistent Design Rationale
```

### Accessible Requirement Context

Enable AI to access Actors, Use Cases, Policies, Constraints, Acceptance Criteria, and Change Scenarios.

### Bounded Inference

Constraint models cannot directly treat structural signals as demand facts.

### Traceable Evidence

Enable Responsibility and Abstraction to be traced back to the requirements or the identified sources of changes.

### Explicit Uncertainty

When context is lacking, leave it as unknown instead of creating a definitive answer.

### Persistent Design Rationale

This way, the next agent won't have to guess why a certain boundary exists.

## SOLID's new status

SOLID was primarily a set of Human Design Principles in the past:

```text
Human Understanding Needs
→ Designed by Human
→ SOLID helps organize code
```

In the AI era, SOLID needs to further evolve into the Requirement–Design Alignment Principle:

```text
Requirement Semantics
→ Change Driver
→ Responsibility / Variation Boundary
→ Program Structure
→ Continuously verify whether the two correspond to each other
```

This isn't about adding more rules or asking AI to generate more classes and interfaces.

It requires us to transform the semantics that have existed in human minds, meetings, and team experiences into an engineering context that is accessible to both humans and AI.

## Final question

The key point of SOLID for AI is not to make AI more like a developer who is familiar with Design Patterns.

Instead, it should be able to answer the following questions before making design decisions:

- What is the source of the requirement for this Responsibility?
- What is the Change Driver for this Variation Point?
- What kind of known change does this Abstraction isolate?
- What content is merely speculation?
- What information is still missing at the moment?

SOLID has previously assisted Human in managing program modifications resulting from changing requirements.

SOLID for AI must also control how the model infers changes and preserve the relationship between Requirements and Design.

Related Repository: [NextEvoEco/solid-rule-engineering](https://github.com/NextEvoEco/solid-rule-engineering.git)
