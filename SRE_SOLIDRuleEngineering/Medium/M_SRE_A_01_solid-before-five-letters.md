# [SOLID] SOLID Is Not Five Coding Rules: From OO and RUP to Maintainability

When it comes to SOLID, we usually start with five letters: SRP, OCP, LSP, ISP, and DIP.

Next, five definitions are listed, along with examples of Class, Interface, Inheritance, and Dependency Injection.

This teaching method is easy to remember, but it can easily lead to misunderstandings about the purpose of SOLID. Developers may start counting how many methods a class has, how many lines a function has, how many dependencies there are, or checking whether each concrete class is preceded by an interface.

Ultimately, SOLID is reduced from a set of design principles for managing software change to the superficial appearance of code structure.

To understand SOLID, we shouldn't first ask what each of the five letters stands for, but rather:

> Why does a piece of software that was originally easy to modify become rigid, fragile, and difficult to understand as more and more requirements are added?

## The problem started with a software change

Software doesn't stop changing after the first delivery.

New features are added to products, regulations change, external services are upgraded, data formats are adjusted, performance requirements are raised, error handling policies change, and even team ownership is redistributed.

The real challenge usually isn't implementing a feature for the first time, but rather when, after the tenth revision, the team can still answer:

- Where should it be modified?
- Why should this part be revised?
- What other parts might be affected?
- Which existing contracts cannot be changed?
- How can we ensure that the modifications do not compromise other requirements?

In his 2000 paper "Design Principles and Design Patterns," Robert C. Martin discussed Software Rot. The Rigidity, Fragility, Immobility, and Viscosity he describes are not about whether the code is aesthetically pleasing, but rather the phenomenon of software gradually losing its maintainability during modifications.

- **Rigidity**: Modifying one requirement forces many other parts to change as well.
- **Fragility**: When one part is modified, problems arise in other seemingly unrelated areas.
- **Immobility**: Components contain too many dependencies, making them difficult to separate or reuse.
- **Viscosity**: An incorrect but quick way to make changes is easier than maintaining the design.

The background of SOLID is not "how to make a class look more professional," but "how to prevent software from deteriorating as requirements change."

Reference: [Robert C. Martin, Design Principles and Design Patterns](https://objectmentor.com/resources/articles/Principles_and_Patterns.pdf)

## OO provides language for setting boundaries

Object-oriented programming is not just about putting functions into classes, nor is it just about using inheritance.

One of the key values of OO is that it allows us to organize behaviors and states using Objects, Responsibilities, Collaborations, and Interfaces.

### Encapsulation

Encapsulation is not just about setting the Field to `private`. More importantly, an object conceals its internal decision-making and collaborates with other objects solely through stable contracts.

When internal data representations or algorithms change, the modifications do not have to be propagated to all users.

### Abstraction

Abstraction allows the Client to rely on the capabilities it truly needs without having to know every implementation detail.

However, more abstraction is not necessarily better. Abstraction only has engineering value when a semantic element needs to be stably relied upon by multiple users or when there is a source of variability that is worth isolating.

### Polymorphism

Polymorphism allows different implementations to maintain a common contract. When new variants emerge, the core process may not need to repeatedly incorporate conditional checks.

However, this is predicated on the assumption that these implementations genuinely adhere to the same contract, rather than merely possessing similar method signatures.

OO provides a way to establish boundaries, but it does not guarantee that the boundaries are necessarily correct.

A class may still contain several policies driven by different requirements; an interface may still force the client to depend on methods it doesn't need; and a subtype may still violate the caller's expectations.

This is precisely why design principles exist.

## RUP connects requirements, architecture, and iterations

The Rational Unified Process (RUP) and SOLID are not concepts of the same level, nor is SOLID derived from RUP.

However, RUP provides an important context for understanding software changes:

- Use-case driven；
- Architecture-centric；
- Iterative and incremental；
- Risk-driven。

Use Cases connect the Actor's goals with the system's observable behavior. Architecture supports critical Use Cases, quality requirements, and key risks. Iteration acknowledges that requirements and design are not completed in one go but are gradually clarified through implementation and verification.

IBM's description of RUP indicates that Use Cases are not only used to gather requirements but are also continuously referenced during analysis, testing, iterative planning, and maintenance.

References: [IBM, RUP, and Requirements Management](https://public.dhe.ibm.com/software/rational/web/whitepapers/2003/rupcmm.pdf), [RUP Best Practices](https://public.dhe.ibm.com/software/rational/web/whitepapers/2003/rup_bestpractices.pdf)

This serves as an important reminder:

> The structure of a program cannot be understood separately from the source of its requirements.

When determining whether a method has a single responsibility, we cannot simply look at how many steps it performs. We need to know which Use Case it supports, what results it achieves, which operations must maintain consistency together, and which policies are driven by different requirements.

## How SOLID responds to changing requirements

The five principles can be applied to the same problem understanding:

> When requirements change, can the system be modified at a reasonable cost without allowing the impact to spread unnecessarily?

### SRP: Separate different reasons for change

SRP doesn't require a class to perform only one technical action. Rather, it means that changes to different Actors, Policies, or Requirements shouldn't force modifications to the same design unit.

### OCP: Isolate known axes of variation

Instead of requiring all programs to pre-build Extension Points, OCP allows for the addition of variants without continuously disrupting the stable core when a certain change has been proven to occur repeatedly.

### LSP: Replacement must not violate the requirements contract

If the Subtype changes the preconditions, results, side effects, or erroneous behavior, the caller must be aware of the specific implementation. Superficial abstraction does not truly isolate changes.

### ISP: The needs of different clients should not be lumped together.

The interface should be shaped by the capabilities that users need, rather than consolidating everything the provider can do into one large contract.

### DIP: Stable policies should not be governed by volatile details

When databases, frameworks, vendor APIs, or transmission technologies change, the core Business Policy should not be forced to be rewritten accordingly.

However, this does not mean that every Concrete Class must have an Interface in front of it. Dependency inversion must correspond to real policies, substitutions, or isolation requirements.

## Maintainability is not about how the code looks

The maintainability that SOLID strives for includes at least:

- Be able to identify where changes should be made;
- Can understand the business rationale for the modification;
- Can limit the scope of the impact of the modification;
- Can retain existing contracts;
- Be able to independently test the affected parts;
- Can determine which behaviors should be changed together;
- Can determine which requirements should not be intertwined.

Therefore, a large method does not necessarily violate the SRP, and a small class does not necessarily comply with the SRP.

The real question is:

> When requirements change, which program modules will be modified and for what reasons?

## Reinterpreting SOLID in light of changing requirements

If you don't know why the system will change, you can't reliably judge which design is easier to maintain.

Change Drivers may come from different Actors, Business Policies, regulations, external systems, failure semantics, quality requirements, Ownership, or Release Cadence.

Therefore, the logical direction of reasoning should be:

```text
Requirement Source
    ↓
Change Driver
    ↓
Responsibility / Variation Boundary
    ↓
Package / Class / Interface / Method
```

SOLID doesn't start scoring from the last layer of the program structure, but instead helps us check whether the program boundaries reasonably reflect changes in requirements.

This is also why SOLID needs to be re-examined following the emergence of AI-generated code.

AI can quickly generate a structure that appears to comply with the five principles. But if it doesn't know the real Change Driver, are these Interfaces, Strategies, and Services actually isolating changes in requirements, or are they just mimicking the appearance of SOLID?

The next article will discuss whether SOLID principles still matter when both the speed at which code is produced and the producers of the code change.

Related Repository: [NextEvoEco/solid-rule-engineering](https://github.com/NextEvoEco/solid-rule-engineering.git)

#SOLID #ObjectOrientedDesign #SoftwareArchitecture #SoftwareEngineering #Maintainability
