# AI Can Generate Code, but Can It Really Maintain It on Its Own?

An AI Coding Agent does more than generate new code.

It can also read the repository, find related files, modify existing logic, run tests, and continue making corrections based on failed results.

On the surface, AI already has the ability to maintain code.

However, "modifying the Code" and "maintaining the Software" are not the same thing.

## The process for modifying the code is clear.

A typical AI editing task might be:

```text
Get a new request
→ Search for related code
→ Generate Diff
→ Run Test
→ Correct Failure
Complete task
```

This process can effectively accomplish bug fixes, feature additions, and partial refactoring.

However, software maintenance requires another set of skills:

```text
Understanding existing needs
→ Understand the rationale behind the design
→ Identify new Change Drivers
→ Assess the impact of the change
→ Retain existing contracts
→ Modify Implementation
→ Verification requirements still apply
```

The difference between the two processes lies not in whether AI can write correct syntax, but in whether it knows what cannot be modified and why.

## AI maintenance usually works backward from the outcome to the cause.

When developing a system for the first time, the team may simultaneously have:

- Original Requirement;
- Use Case and Acceptance Criteria;
- Architecture Decision;
- Alternative solutions that were evaluated but rejected;
- Transaction and Reliability Constraint;
- Change Drivers of different Stakeholders.

A few months later, the AI Agent responsible for maintenance can usually only see:

- Existing Code;
- Current Diff;
- Partial Test;
- New requirement prompt;
- Partial files.

At this point, AI is not deriving the design from the complete requirements but rather inferring the possible semantic requirements from the current design.

```text
Original Requirements and Design Rationale
    ↓
Current program structure
    ↓
AI infers semantics from code
    ↓
AI-driven design modifications based on predictions
```

If the design rationale is not retained, AI can only use Code Shape as alternative evidence.

## What can code tell AI?

AI can confirm from the code:

- Which functions call each other;
- Which classes implement the interface;
- Which branches perform different operations;
- Which tests cover the current behavior;
- Which Callers will be affected by modifying the Signature;
- Which code snippets look similar.

However, code doesn't necessarily tell AI:

- Why two similar functions must be separated;
- Why a certain operation must be outside the Transaction;
- Which Actor has a certain Policy;
- Why a common interface was not created;
- Which errors can be ignored and which errors must be rolled back;
- Which future requirements should not affect the current core.

The program preserves the implementation results but does not necessarily preserve the complete design rationale.

## The inference of the previous agent becomes a fact for the next agent.

The biggest risk of AI self-maintenance isn't necessarily that a single modification will immediately introduce a bug.

The longer-term problem is that one incorrect inference will change the Repository, and the new structure will become the basis for the next inference.

```text
Lack of original meaning
→ Agent A infers responsibility from the code
→ Perform an improper split or merge
→ New tests and dependencies are built on the new structure
→ Agent B considers it an existing design intent
→ Gradual solidification of bias
```

For example, Agent A discovered that two functions use similar formulas, so they extracted the common implementation.

However, the two Functions actually represent the cancellation policy and the return policy, respectively, and will be maintained by different regulations and teams in the future.

When Agent B sees that both use the same Helper, it has even more reason to believe that they belong to the same concept. When one of the policies changes, it adds a flag to the common function.

The next amendment added another exception.

Ultimately, this results in a large unit that appears to be highly shared on the surface but actually combines different Change Drivers.

## The opposite can also happen.

AI may also split a transaction that needs to be completed jointly into multiple services.

After the next Agent sees several Services, it creates Interfaces and Factories for them. The Agent after that creates a Coordinator, Events, and compensation processes for cross-Service consistency.

What was originally a simple and cohesive action gradually turned into an incomprehensibly over-engineered process.

Each modification seems reasonable in isolation, but the overall design continues to deviate from the original requirements.

## Why isn't passing the test enough?

Tests can verify selected inputs and outputs, and they can also protect critical behaviors.

However, Test does not necessarily record:

- Why is Responsibility separated?
- Why boundaries exist;
- Ownership of the Policy;
- Which designs are deliberately avoided;
- Which modification directions will increase future Change Costs.

Therefore, AI can violate the Responsibility Boundary, Substitution Contract, or Dependency Policy while passing all tests.

The system is still functioning, but the next time a requirement change occurs, it will be more extensive, more difficult, and more risky.

## Semantic drift

When the Requirement and Design Rationale are not retained, subsequent AI can only continuously re-interpret the design from the latest Code.

Each reinterpretation may:

- Losing part of the original Constraint;
- Treating Inference as Fact;
- Treating accidental structures as design rationale;
- Treating local tidiness as overall correctness;
- Treating a passed test as an indication that the semantics remain consistent.

The program may continue to operate, but the correspondence between requirements and code gradually disappears.

This can be called "semantic erosion."

## AI needs more than just additional code context to maintain itself.

Having AI read more files is indeed helpful, but the entire repository still primarily presents "how to implement it now."

AI also needs to obtain:

- Requirement Context；
- Business Policy；
- Architecture Decision；
- Change Driver；
- Boundary Rationale；
- Accepted Trade-off；
- Known Uncertainty。

Only when this information can be obtained during the next execution can AI distinguish between:

- Is the existing structure intentionally designed or a historical coincidence?
- Should similar code be shared or must it be separated?
- Is a large process a God Function or a complete Consistency Boundary?
- Should new requirements be abstracted, or do they only need to be partially implemented?

## AI can perform maintenance, but its maintenance capabilities stem from the available semantics.

Whether AI can maintain programs on its own depends not only on Model Capability.

It also depends on whether the Repository and Engineering Workflow contain sufficient requirements and design information.

```text
AI Maintenance
≠
Iterate until the test passes
```

A more complete definition should be:

```text
AI Maintenance
= Understanding new changes in demand
+ Retain existing contracts
+ Control the impact of changes
+ Maintain alignment between requirements and design
```

To understand why this is relevant to SOLID, we need to go back to the problem that SOLID was originally intended to solve.
