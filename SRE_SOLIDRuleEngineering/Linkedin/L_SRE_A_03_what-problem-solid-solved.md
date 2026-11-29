# SOLID Was Never About Making Classes Smaller

When it comes to SOLID, we usually memorize the five principles first and then examine Class, Interface, Inheritance, and Dependency.

It's easy to make SOLID look like a set of programming structure guidelines:

- Functions shouldn't be too long;
- Don't make the class too large;
- Use Interfaces more often;
- Avoid Concrete Dependency;
- Use Strategy when you see branches.

But before the five letters, SOLID aims to solve another problem:

> Why does a piece of software that was originally easy to modify become rigid, fragile, and difficult to maintain after continuous additions of requirements?

## Software issues start with changes

Completing a feature for the first time is usually not the most difficult part.

The real difficulty arises when:

- New requirements must be incorporated into existing processes;
- The original rules need to be modified;
- External services or data formats are updated;
- New customers require different variants;
- Updates to regulatory, safety, and reliability requirements;
- The team needs to understand a design that was developed several years ago.

Whether a piece of software is easy to maintain depends not only on whether it works today, but also on what will happen when it changes tomorrow.

## Software Rot

In "Design Principles and Design Patterns," Robert C. Martin describes the gradual deterioration of design from Software Rot.

Some of the typical symptoms are:

### Rigidity

Changing one requirement necessitates changes to numerous other parts.

### Fragility

Modifying one location but causing other seemingly unrelated features to malfunction.

### Immobility

Components are entangled with a lot of other content, making them difficult to separate or reuse.

### Viscosity

It's easier to make quick changes that compromise the design than to maintain the correct boundaries.

These are not issues of code style, but rather issues of change cost and change risk.

Reference: [Robert C. Martin, Design Principles and Design Patterns](https://objectmentor.com/resources/articles/Principles_and_Patterns.pdf)

## OO provides boundaries, but does not guarantee their accuracy.

Object-oriented programming organizes systems using Object, Responsibility, Encapsulation, Abstraction, and Polymorphism.

Encapsulation allows internal decisions to be changed without forcing all clients to be modified together; Polymorphism allows different implementations to be substituted under a common contract; Responsibility determines which object should know or do what.

But OO only provides a design language.

It can still form:

- A class that mixes multiple policies;
- Subtype that violates the Caller's expectations;
- Binding the interface of an unrelated client;
- Business Policy controlled by the Framework or Database.

The purpose of SOLID is not to require more Objects, but to help us determine whether these boundaries can withstand change.

## RUP reminds us that requirements, architecture, and iterations cannot be separated.

The Rational Unified Process and SOLID are not the same methodology, nor is SOLID derived from RUP.

However, several characteristics of RUP provide important context:

- Use-case driven；
- Architecture-centric；
- Iterative and incremental；
- Risk-driven。

Use Cases connect Actor Goals with system behavior; Architecture supports critical requirements and risks; Iteration acknowledges that understanding of requirements will continue to evolve.

It reminds us that the structure of a program cannot be understood in isolation from the source of its requirements.

When determining whether a method has multiple responsibilities, we shouldn't just count the number of operations it performs. We need to know which Use Case it supports, which operations collectively maintain the same outcome, and which Policies are driven by different requirements.

## The five principles are actually answering the same question.

SOLID can be put back into a common problem understanding:

> How can we prevent changes from spreading unnecessarily when requirements change?

### SRP: What factors could lead to changes in this module?

SRP does not require a class to perform only one technical action, but rather that changes in different Actors, Policies, or Requirements should not force modifications to the same module.

### OCP: Which known changes should not continue to disrupt the stable core?

Rather than predicting all futures, OCP establishes appropriate boundaries for axes of change that have been proven to recur.

### LSP: Does the replacement maintain the original contract?

If the subtype changes the preconditions, results, side effects, or erroneous behavior, the caller must be aware of the specific implementation, and the abstraction loses its meaning.

### ISP: Which clients' needs shouldn't be bundled together?

The interface should be shaped by the capabilities required by the client, rather than concentrating everything the provider can do into a single contract.

### DIP: Which stabilization policies should not be governed by volatile details?

When the database, framework, vendor API, or transmission technology changes, the core Business Policy should not be forced to be rewritten along with it.

## The origin of SOLID is Change Management

From this perspective, maintainability is not just about making the code easy to read.

It also includes:

- Be able to identify where changes should be made;
- Can understand the business rationale for the modification;
- Can limit the scope of impact;
- Can retain existing contracts;
- Can determine which behaviors should be changed together;
- Can determine which requirements should not be linked to each other.

Therefore, function length, class size, and the number of dependencies can only serve as indicators.

They cannot determine on their own whether a design complies with SOLID.

## The Change Driver is the source of responsibility

If you don't know why the system will change, you can't reliably judge which design is easier to maintain.

The Change Driver may come from:

- Actor or Stakeholder;
- Business Policy;
- Regulatory Constraint;
- External Systems;
- Failure and Compensation Rule;
- Performance, Security, or Reliability Requirement;
- Ownership and Release Cadence.

The reasonable direction is:

```text
Requirement Source
→ Change Driver
→ Responsibility / Variation Boundary
→ Code Structure
```

Instead of:

```text
Code Structure
→ Guess the Change Driver
→ Using conjectures to prove the need for refactoring
```

## Back to AI-Generated Code

AI is familiar with the five principles and can also quickly generate interfaces, strategies, factories, and layered architectures.

But if it doesn't know the real Change Driver, are these structures controlling changes in requirements, or are they merely imitating the appearance of SOLID?

Therefore, it is very important to understand the origins of SOLID.

If SOLID is just a set of rules for classes and interfaces, AI can easily implement it.

If the essence of SOLID is to control Requirement Change, AI must first obtain the source of the change before it can produce a reasonable design.

This also raises a final question: What exactly needs to change if we want to establish SOLID for AI?
