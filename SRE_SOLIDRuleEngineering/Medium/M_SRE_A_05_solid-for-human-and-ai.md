# [SOLID] The Key Difference Between SOLID for Humans and SOLID for AI Is Not Who Writes the Code

The five principles of traditional SOLID do not include a complete set of analysis procedures.

"A class should have only one reason to change" does not specify where to look for that reason. "Depend on abstractions" does not list what evidence is sufficient to establish an abstraction.

This is not a flaw in the principle.

This is because SOLID was originally designed with the assumption that users are humans who understand the requirements, participate in discussions, and are responsible for the design.

When users become AI, what truly changes is not who writes the code, but that the underlying assumption is no longer reliable.

## Implicit Assumptions of SOLID for Humans

Traditional SOLID assumes that human developers can:

- Discuss requirements with stakeholders;
- Understand the business context;
- Understand the history of design decisions;
- Identify which policies may change;
- Ask questions about unclear information;
- Remember the trade-offs accepted by the team;
- Make situational judgments when principles conflict;
- Take responsibility for flawed designs.

Therefore, a highly concise principle may suffice:

> A class should have only one reason to change.

Where does "reason" come from? By default, it is understood by humans through needs, experiences, and organizational engagement.

SOLID for Human can be represented as:

```text
Design Principles
+ Human Semantic Judgment
```

## AI can only use available context

AI can usually only use what is accessible during the current execution:

- Prompt;
- Code;
- Test;
- Issue;
- File;
- Current Diff;
- Searchable information within the repository.

If the design rationale exists in:

- Human memory;
- Past meetings;
- Slack or instant messaging;
- Unrecorded architectural decisions;
- Experience of developers who have left the company;
- Requirements documents that have not been loaded into Context;

For the AI at that time, this information did not actually exist.

When the model sees "one reason to change," it may only be able to infer the Reason from Class, Branch, Dependency, Caller, and Test.

## Differences between SOLID for Humans and SOLID for AI

- **Source of Meaning**
  - **SOLID for Humans:** Human understanding of needs and business context.
  - **SOLID for AI:** Limited by the context available at the time.

- **Change Driver**
  - **SOLID for Humans:** Can be identified through communication, experience, and organizational knowledge.
  - **SOLID for AI:** Must be provided; otherwise, it can only be labeled as an inference.

- **Purpose of the Principles**
  - **SOLID for Humans:** To guide human design decisions.
  - **SOLID for AI:** To simultaneously constrain the model's reasoning and generative behavior.

- **Dealing with ambiguity**
  - **SOLID for Humans:** Can ask, discuss, and take responsibility for judgments.
  - **SOLID for AI:** Tends to fill in missing semantics on its own.

- **Design Memory**
  - **SOLID for Humans:** Long-term memory exists in individuals and teams.
  - **SOLID for AI:** Not necessarily retained across sessions or agents.

- **Common Biases**
  - **SOLID for Humans:** Influenced by experience, time, and personal preferences.
  - **SOLID for AI:** Prone to overgeneralization based on common patterns.

- **Maintenance Target**
  - **SOLID for Humans:** Primarily serves the next human.
  - **SOLID for AI:** Simultaneously serves both the human and the next AI.

- **Core Deliverable**
  - **SOLID for Humans:** Maintainable Code Structure.
  - **SOLID for AI:** Code Structure plus Accessible Semantic Context.

This is not to say that humans necessarily understand needs, while AI is definitely incapable of understanding them.

Humans also forget reasons, misuse patterns, over-design, or focus solely on code. AI can also make good judgments after obtaining sufficient Context, Decision Records, and Evidence.

The real difference is:

> Humans can acquire a vast amount of undocumented semantics through organizational engagement, experience, and continuous communication. In contrast, AI's judgment is more directly constrained by the context accessible at any given time.

## Humans make judgments after understanding, while AI can easily infer requirements from code.

The ideal human process is:

```text
Understanding Needs
→ Identify the reasons for the change
→ Establish boundaries of responsibility and dependency
→ Evaluate designs using SOLID
→ Generate program structure
```

SOLID comes after understanding the requirements.

The typical real-world process for AI is:

```text
Read existing code
→ Identify the structure Pattern
→ Estimated liabilities and changes
→ Apply SOLID
→ Split or create an abstraction
```

SOLID is applied before the requirements are semantically confirmed.

This easily creates a closed loop:

```text
Current program structure
→ Implied volatility
→ Use inferred volatility
Demonstrate that the current structure needs to be changed
```

## AI Maintain Code accumulates inference bias

When the code is generated for the first time, the requirement prompt may still be in the Context.

Several months later, when another agent takes over maintenance, they usually only have access to the current code, partial tests, new requirements, and some documentation.

It works backward from the design outcome to infer the design rationale:

```text
Original Requirements and Design Rationale
    ↓
Current program structure
    ↓
AI infers semantics from code
    ↓
AI re-splits, merges, or abstracts based on inferences
```

A single deviation may serve as the basis for the next maintenance:

```text
Lack of original meaning
→ Agent A infers responsibility based on the Code
→ Results in inappropriate splitting or merging
→ Agent B considers the new structure to be the intended design.
→ Create more Dependencies, Tests, and Abstractions
→ Gradual solidification of bias
```

Each individual modification may be justified, but the overall design gradually diverges from the original requirements.

## Passing the test does not mean that the semantics have been preserved.

Test can demonstrate that the selected inputs still produce the selected results, but they are not necessarily recorded:

- Why the two functions must be separated;
- Why certain steps must be in the same Transaction;
- Which stakeholder owns a particular policy;
- Why a shared abstraction was deliberately not created in the first place;
- Which future changes should not affect the stable core.

Therefore, when all Tests pass, AI can violate the Responsibility Boundary, Substitution Contract, or Dependency Policy.

The function doesn't fail immediately, but the next time the requirements change, it will be more extensive, more difficult, and more dangerous.

This is the degradation of maintainability.

## Semantic drift

When the Requirement and Design Rationale are not stored together with the Code, the subsequent AI can only re-interpret the system from the latest structure.

Each reinterpretation may:

- A portion of the original Constraint is missing;
- Treating Inference as Fact;
- Treating accidental structures as design rationale;
- Mistaking local tidiness for overall correctness;
- Considering passing a test as evidence that the semantics remain consistent.

The program continues to operate, but the boundaries of the business are gradually disappearing. This can be called "semantic erosion."

The risks of AI Maintain Code are not limited to the generation of bugs but also include the gradual drift between requirements and code.

## The maintainability object has changed

### SOLID for Human

The main issues are:

> Will the next human developer be able to understand, modify, and test this program?

### SOLID for AI

Additional items needed:

> Can the next AI Agent acquire sufficient semantics to understand why a certain boundary exists?

Therefore, maintainability in the AI era encompasses two forms of legibility:

1. **Human Legibility**: Humans can understand the code and design.
2. **Agent Legibility**: AI can obtain Requirements, Constraints, and Boundary Rationales.

Code alone is readable but insufficient for AI to maintain correctly.

## SOLID's New Role in the AI Era

SOLID won't become obsolete just because AI can write code.

But its status needs to change.

### Past: Human Coding Guideline

```text
Human Understanding Needs
→ Designed by Human
→ SOLID helps organize code
```

### Now: AI Generation Constraint

```text
Requirement Description
→ AI Inference Design
→ SOLID limits the resulting program structure
```

### The Future: Requirement–Design Alignment Principle

```text
Requirement Semantics
→ Change Driver
→ Responsibility / Variation Boundary
→ Program Structure
→ Continuously verify whether the two correspond
```

SOLID should not only check Classes and Interfaces at the end of the Code Review, but should also be applied between Requirements, Design, Generation, and Maintenance.

## What needs to be added to SOLID for AI?

The difference between the two can be expressed as:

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
```

### Accessible Requirement Context

AI must be able to access Actors, Use Cases, Policies, Constraints, Acceptance Criteria, and Change Scenarios.

### Bounded Inference

The model needs to distinguish between Code Facts, Requirement Facts, and Semantic Inference. Possibilities cannot be directly treated as facts.

### Traceable Evidence

Responsibility, Variation Point, and Abstraction should be traceable to requirements or identified sources of change.

### Explicit Uncertainty

When Context is lacking, the correct result may be "Unable to confirm at this time" rather than forcing a complete design conclusion.

## From writing good code to preserving the rationale behind the design

AI can regenerate a large amount of code.

However, if the Design Rationale is missing, the newly generated code can only make educated guesses about the requirements.

Therefore, the scarcer asset in the future may not be code, but rather:

- Requirement Context；
- Architecture Decision；
- Change Driver；
- Boundary Rationale；
- Accepted Trade-off。

## The Final Transformation

SOLID for Human assumes that humans first understand the requirements and then use the principles to design the program.

SOLID for AI makes it easy to read the program first and then infer requirements and changes from the structure.

Therefore, in the AI era, SOLID cannot merely ask whether a program has a certain structure. It must also continuously verify:

- Does the Responsibility have a Requirement Source?
- Does the Variation Point have a real Change Driver?
- Whether Abstraction isolates known variations;
- Whether the program boundaries still align with the semantics of the requirements;
- Whether uncertainty is retained in the absence of Context.

In the past, SOLID was mainly used to protect code and prevent it from getting out of control due to changing requirements.

SOLID for AI must also protect the semantics of requirements to prevent them from being reinterpreted by the model during program generation and iterative maintenance.

Related Repository: [NextEvoEco/solid-rule-engineering](https://github.com/NextEvoEco/solid-rule-engineering.git)

#SOLID #AICoding #SoftwareEngineering #RequirementsEngineering #Maintainability
