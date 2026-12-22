# [SOLID] AI Sees the Branch, but Not Necessarily the Reason for Change

Suppose AI sees two branches in a method:

```text
if customer is enterprise
    apply enterprise pricing
else
    apply standard pricing
```

It may make the following judgments:

1. The system has two pricing strategies.
2. More customer types may be added in the future.
3. This method violates the OCP.
4. A `PricingStrategy` interface should be created.

This is a reasonable design direction, but it is not a necessary conclusion from the Code.

A branch is a fact; "an independent axis of change that will continue to expand" is an inference.

This difference is the most easily overlooked aspect when AI uses SOLID.

## Two different inferences

When AI analyzes software, there are at least two reasoning pathways:

1. Program reasoning;
2. Requirement semantic reasoning.

Both may use code, but they answer different questions.

## Program Inference: How is the system currently implemented?

Key observations from program inference:

- Class, Method, and Function;
- Branch and control flow;
- Dependency and Call Graph;
- Parameters, Return Values, and Exceptions;
- Interface, Inheritance, and Implementation Relationships;
- Duplicate Code;
- Test and Caller.

It is suitable for answering structured questions that can be localized:

- Which callers use this method?
- Which classes implement this interface?
- Which branch called the external service?
- Which locations will be directly affected by modifying the signature?
- Which code snippets are syntactically similar?
- Which tests cover the current behavior?

These are important engineering facts.

However, they still cannot answer the following questions on their own:

- Are the two branches driven by different business policies?
- Will two similar programs change due to the same requirement?
- Does a particular Concrete Dependency really need to be replaced?
- Must a set of operations be in the same transaction?
- Which Actor would request this behavior change?
- Is a future variant worth creating an Extension Point for now?

Code represents the outcome of a design and doesn't necessarily preserve all the reasons that led to the design.

## Requirement Semantic Inference: Why did the system change?

Requirement semantic inference starts from another set of evidence:

- Actor and Stakeholder Goal;
- Use Case;
- Acceptance Criteria;
- Business Rule and Policy;
- Quality Attribute;
- Regulatory Constraint;
- Failure, Compensation, and Consistency Requirements;
- Ownership and Release Cadence;
- Change Scenario and Requirement History.

It should answer:

- Who will request the change?
- Why change?
- Which policy will change?
- Which behaviors must change together?
- Which behaviors should be independent of each other?
- Which contracts must be maintained when changes are made?
- Which changes are supported by evidence, and which are merely speculative?

Returning to the pricing case, if Enterprise Pricing is driven by separate contracts, different ownership structures, and varying release cycles, there may be compelling reasons to establish independent strategies.

However, if two Branches are merely two conditional clauses within the same regulatory formula and must be changed together, splitting them into independently replaceable Strategies may actually obscure the true consistency.

The same Code Shape can correspond to different semantic requirements.

## Why does AI tend to overgeneralize?

One of the capabilities of LLMs is to infer missing content from visible patterns.

This is very useful for code generation. The model can still generate reasonable answers even when the requirements do not explicitly specify the data structure, error handling, or test cases.

However, in design judgments, the same capability can also push structural signals too far:

```text
Branch exists
→ Multiple variants exist
→ More variants will be added in the future.
→ A strategy should be established
```

```text
Multiple Dependencies Exist
→ There are multiple responsibilities
→ Should be split into multiple services
```

```text
Similar code exists.
→ Represents the same concept
→ A common Abstraction should be established
```

The first line might be a Code Fact, but the subsequent lines have become Semantic Inference.

The real problem is not that AI uses inference, but that inference is often presented as a definitive conclusion.

## Similar syntax does not equate to identical semantics.

Suppose `calculateCancellationFee` and `calculateReturnFee` currently use the same percentage formula.

From a code perspective, they are duplicate code.

However, cancellation fees may be determined by the booking policy, while return fees are determined by the product category, logistics costs, and consumer regulations. Just because the formulas are the same today doesn't mean they have the same Change Driver.

If it is abstracted into a common `calculateFee`, the shared abstraction may need to include a flag, a type check, or an exception parameter if one of the policies changes in the future.

What initially seemed like an effort to eliminate duplication ultimately resulted in the coupling of two separate policies.

## Having a lot of tasks doesn't necessarily mean having a lot of responsibilities.

Assuming `completePayment` is executed:

1. Verify payment status;
2. Record the payment;
3. Update the order;
4. Create a transaction event;
5. Submit the transaction.

It has multiple operations and dependencies, but all steps may collectively maintain an indivisible payment outcome.

Splitting simply because there are a large number of operations can potentially disrupt Transactions and Invariants.

Conversely, a Method consisting of only a few lines may also implement two Policies owned by different Actors based on the Mode Flag.

The size of the program can only indicate where it is worth checking, not determine the amount of liability.

## Semantic decomposition and program decomposition are not one-to-one

The semantics of requirements can be broken down into:

- Business Capability；
- Use Case；
- Observable Outcome；
- Policy；
- Invariant；
- Change Driver。

Programs can be broken down into:

- Package；
- Module；
- Class；
- Interface；
- Method；
- Function。

A Use Case may require the collaboration of multiple Objects, and a Class may also be involved in several Use Cases.

The two don't have to be one-to-one, but they must be able to explain how they correspond to each other:

```text
Requirement Semantic Unit
    ↕ traceability
Implementation Unit
```

If there is only semantic parsing and no program location, implementation and verification cannot be carried out.

If there is only program decomposition and no source of requirements, it cannot be proven that a boundary represents a real responsibility or axis of change.

## Four types of information need to be distinguished

When AI performs design analysis, it should at least distinguish between:

### Code Fact

It can be directly located by the Repository, for example, a Method calls three Dependencies.

### Requirement Fact

Supported by formal requirements, Acceptance Criteria, Issues, or confirmed decisions, e.g., no Rollback Payment for email failures.

### Semantic Inference

Based on inferences from Code, Caller, and Test, for example, a certain Branch may represent different Business Policies.

### Missing Context

Missing information could change the conclusion, such as an external caller not being visible, or not being able to confirm whether two policies are owned by different teams.

These four cannot be mixed together.

## Programmatic reasoning is not wrong, but it is not sufficient to determine the design on its own.

Without program inference, we cannot know the actual dependencies, callers, and scope of modifications.

Without semantic inference of needs, we cannot know whether these structures reflect the true sources of change.

The logical approach is not to replace Code with Requirements, but to establish a two-way relationship:

```text
Requirement / Policy / Change Driver
    ↕
Package / Class / Interface / Method
```

The most important question has therefore also changed:

> It's not "How might this code change?" but rather "Which requirement justifies designing this change?"

The next article will discuss how rootless variability arises when design cannot identify the source of this need, and why it can lead to both over-design and feature bloat.

Related Repository: [NextEvoEco/solid-rule-engineering](https://github.com/NextEvoEco/solid-rule-engineering.git)

#SOLID #RequirementsEngineering #AICoding #SoftwareArchitecture #ChangeManagement
