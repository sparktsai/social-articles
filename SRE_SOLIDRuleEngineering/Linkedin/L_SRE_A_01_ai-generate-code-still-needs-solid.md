# With AI code generation being so easy, do we still need SOLID?

AI Coding Agents can already build project skeletons, generate complete features, add tests, and even rewrite poorly designed modules in just a few minutes.

If the code is broken, you can ask AI to fix it; if the architecture is not ideal, you can also ask AI to refactor it; if you are not satisfied with the entire implementation, you can even regenerate it.

In this case, do we still need SOLID?

This question seems reasonable, but it treats "generating code" and "maintaining software" as the same thing.

## Code becoming cheaper doesn't mean Change Risk becomes cheaper

AI has indeed reduced the cost of code production.

Features that used to take days to complete can now be generated in a matter of hours. Refactoring, which was previously avoided due to the high implementation costs, can now quickly yield candidate solutions.

However, the cost of software modification is not limited to typing and generating code.

Every time the requirements change, the team still has to answer:

- Which existing behaviors cannot be changed?
- Which data must remain consistent?
- Which external contracts cannot be broken?
- Which modules will be affected?
- Which tests represent the real requirements?
- What risks are acceptable?
- Who can confirm that the modified results still align with the business objectives?

AI can quickly rewrite code, but it cannot answer these questions solely through rewriting.

```text
Decrease in Code Generation Cost
≠
Requirement Change and Verification Cost are eliminated
```

## SOLID was not originally concerned with typing costs

SOLID is often simplified into five rules of program structure:

- Classes should not be too large;
- Functions should not be too long;
- Use Interfaces more often;
- Avoid Concrete Dependency;
- Use Design Patterns to isolate changes.

However, what SOLID is truly concerned with is whether the impact of modifications will spread unnecessarily when requirements change.

For example:

- If a new payment method is added, is it necessary to modify the stable order process?
- Will a change in email format affect payment transactions?
- Will changing the database force the Business Policy to be rewritten as well?
- Does the new Subtype break the contract that the original Caller relied on?
- Are the requirements of different Clients tied to the same large Interface?

These problems won't go away just because AI can generate code quickly.

## AI may even exacerbate modification issues

AI can make each local modification very inexpensive.

This may also make it easier for the team to accept:

- Adding another branch;
- Adding another dependency;
- Adding another Mode Flag;
- Creating another layer of abstraction;
- Creating a few more Adapters;
- Duplicate another set of similar processes.

Each modification can pass the Test and may seem reasonable at the time.

However, as the number of modifications increases, the real question becomes: Are these modifications still occurring within the correct boundaries of the requirements?

If the answer is unclear, AI is simply accumulating design debt at a faster rate.

## Regeneration does not equate to reinterpretation

Some might argue that since AI can regenerate code, the maintainability of the architecture no longer matters.

However, the following inputs are still required for regeneration:

- Complete Requirement;
- Business Rule;
- Acceptance Criteria;
- Data Constraint;
- Integration Contract;
- Security and Reliability Requirements;
- Trade-offs accepted in the past.

If this content is incomplete, regenerating it will only result in another implementation based on incomplete Context.

AI can regenerate code, but it cannot regenerate business knowledge that has never been stored.

## Passing the test doesn't necessarily mean it's easy to maintain.

Tests can demonstrate that certain inputs still yield the expected results, but they may not necessarily answer the following questions:

- Why should the two Functions be separated?
- Why do certain steps have to be in the same Transaction?
- Which Stakeholder owns a particular Policy?
- Why was a common Abstraction deliberately not created in the first place?
- When the next requirement changes, which parts should be modified together?

A system can pass all Tests while becoming increasingly difficult to modify.

SOLID addresses precisely this type of design issue that does not immediately manifest as a failure but will increase the cost of future changes.

## In the AI era, the rationale behind SOLID is changing

In the past, we often said that SOLID was intended to make it easier for the next human developer to understand and modify the program.

This reason still holds, but it is no longer complete.

Today, the next maintainer could be another AI Agent. It needs to know:

- Why does this boundary exist?
- What changes does this interface isolate?
- Which similar codes actually represent different policies?
- Which operations must maintain consistency together?
- Which designs are merely temporary compromises?

Therefore, the value of SOLID is no longer just about making the code look clear, but also about ensuring that modifications still occur along the correct boundaries of requirements and responsibilities.

## We still need SOLID, but we can't just look at the appearance.

The most dangerous practice in the AI era is to require models to "adhere to SOLID" and then judge the results based on the number of classes, the length of functions, and the number of interfaces.

This may result in an architecture that looks good but has no basis in actual requirements.

What really needs to be retained is the problem behind SOLID:

> When requirements change, how can we keep modifications within a range that is understandable, verifiable, and controllable?

AI makes Code Generation easier, but it doesn't make Requirement Change, Impact Analysis, and Design Judgment easier.

So, the answer is not to abandon SOLID, but to reconfirm SOLID's position:

```text
It's not about limiting how much code AI generates.
Instead, it limits how changes in requirements propagate to the code.
```

The next question is: If AI can generate programs, can it also maintain them on its own?
