# [SOLID] Abstraction Without a Source of Demand: How AI Can Lead to Both Over-Engineering and God Classes

Over-engineering and the God Class seem to be opposite problems.

One breaks down simple requirements into a large number of Interfaces, Factories, Strategies, and Services; the other stuffs all the functionalities into a single Class.

However, both may have the same root cause:

> The design starts only from the current Code Shape, without going back to the Requirement and Change Driver.

In the absence of requirement semantics, we may either separate actions that don't need to be separated or group together policies that should be changed independently.

## Every change should have a source

The following expressions are often used in design discussions:

- This may change in the future;
- This should be extensible;
- The implementation needs to be replaced here;
- Changes should be isolated here;
- An interface is needed here.

Whenever these statements come up, you can ask:

> Which Requirement, Actor, Policy, Constraint, or known Change Scenario is this change from?

### Rooted volatility

```text
Requirement / Actor / Policy / Change Scenario
    ↓
Change Driver
    ↓
Responsibility or Variation Boundary
    ↓
Class / Interface / Method / Dependency Design
```

For example, payment providers do change due to market conditions, client contracts, and regulations, and different providers have their own independent release schedules. At this point, there is a clear basis for establishing a stable payment contract and an Adapter Boundary.

### Unfounded volatility

```text
Branch / Dependency / Similar Code / Large Method
    ↓
Speculate that the future may change
    ↓
Create an Abstraction or Split
    ↓
Requirement Source not found
```

If the only reason is "there may be a second implementation in the future," the system is paying for today's complexity for an unsubstantiated future.

This is groundless volatility.

## False Split: Breaking up cohesive behaviors

When AI is asked to "improve SOLID," it might see:

- The method is very long;
- Many dependencies;
- There are conditional branches;
- There is duplicate code;
- Direct use of Concrete Class.

Then generate:

- Interface;
- Factory;
- Strategy;
- Repository;
- Coordinator;
- Event;
- Multi-layer Service.

These structures are not inherently flawed. The question is whether they correspond to real changes.

Suppose a payment completion process must validate the status, record the payment, update the order, and create an event within the same transaction. Breaking down each step into independently replaceable services can lead to:

- Transaction boundaries become unclear;
- The call sequence is distributed across multiple layers;
- Error and compensation processes become complex;
- The originally complete Business Invariant is fragmented by the technical interface.

This is a False Split: It can be separated structurally, but its meaning should not be changed independently.

## The Real Cost of Over-Engineering

Over-engineering isn't just about having more files.

It will cause:

- More concepts that need to be named and understood;
- More indirect calls and tracking costs;
- Business processes are hidden by patterns;
- Modifying simple behaviors also requires traversing multiple layers;
- Testing relies heavily on mocks and setups;
- When predictions are incorrect, abstractions are harder to modify than the original code.

Abstraction doesn't come for free. It incorporates a certain assumption of change into the architecture.

If we assume there is no evidence of demand, Architecture is merely preserving speculation.

## False Cohesion: Treating Coincidental Coexistence as Shared Responsibility

Another approach is to choose the shortest modification path each time a requirement is added.

```text
New requests are coming in.
→ Find the closest Function currently available
→ Add Branch, Dependency, or Side Effect
→ Test Passed
→ Continue adding the next request to the same place
```

Long-term potential formation:

- God Function;
- God Class;
- Methods that switch between multiple business purposes based on the Mode Flag;
- Processes for Policy, Persistence, Formatting, and Notification are handled simultaneously;
- The requirements of different Actors are concentrated in the modification of the same module.

The problem is not just that the process is long, but that different Change Drivers are accumulated within the same boundary.

If we only look at the current code, these actions might be mistakenly considered the same responsibility because they are "already written together":

> They belong to the same responsibility because they are in the same Class; they are in the same Class because we think they belong to the same responsibility.

This is a closed loop.

## Similar code can lead to both errors at the same time.

Suppose two Functions currently use the same formula.

AI may extract common implementations, leading to False Cohesion: two actions driven by different policies are tied together.

However, AI can also encapsulate similar steps within a complete process into separate layers of abstraction, leading to a False Split.

Therefore, "whether it is a duplicate" cannot directly determine "whether it is shared." Comparison is required:

- Purpose;
- Input and output;
- Error semantics;
- Side Effect;
- Ownership;
- Change Driver.

Only when the semantics are consistent with the source of change does the shared abstraction have a stable foundation.

## The size of a function does not determine the number of responsibilities

When dealing with large methods, the problem with errors is:

> How many rows must be exceeded before splitting is required?

The correct question is:

> Do these operations collectively achieve an indivisible Use Case Result, or do they implement policies driven by different requirements separately?

When dealing with several small classes, the problem with errors is:

> Does a smaller class better align with SRP?

The correct question is:

> Does each boundary correspond to a genuine and relatively independent cause of variation, or is it simply a matter of breaking down the same cohesive behavior?

## Why does AI oscillate between two extremes?

AI's behavior is highly influenced by task descriptions:

- "Improving the architecture" may trigger more patterns and abstractions;
- "Adding features" may involve choosing the smallest Diff;
- "Remove Duplication" may merge different Policies;
- "Don't over-design" may retain large modules that have multiple Change Drivers mixed together;
- "Keep Functions Short" may split up Transactions or Invariants.

These instructions only describe the expected Code Shape and do not provide a basis for determining requirements.

What AI needs to know is not which direction to move in, but rather:

- Which requirements together constitute the same objective?
- Which reasons for change are independent of each other?
- Which consistency requirements prohibit splitting?
- Which known variants are sufficient to support abstraction?
- What aspects are still uncertain at this time?

## Good design is neither more nor less abstract

Requirement-first does not advocate for splitting functions across the board, nor does it defend large functions.

It seeks to avoid two mistakes:

1. Separating behaviors that should change together and maintain consistency together.
2. Treating behaviors that are currently grouped together but are actually driven by different needs as the same responsibility.

So, the core question of design is not:

> How many classes and interfaces should we create?

Instead:

> Does each boundary have a real source of demand? Does each axis of change have a root?

The next article will delve into the most significant turning point in the entire series: Traditional SOLID principles assume human understanding of requirements. But when users become AI, does this implicit premise still hold true?

Related Repository: [NextEvoEco/solid-rule-engineering](https://github.com/NextEvoEco/solid-rule-engineering.git)

#SOLID #Abstraction #SoftwareArchitecture #AICoding #OverEngineering
