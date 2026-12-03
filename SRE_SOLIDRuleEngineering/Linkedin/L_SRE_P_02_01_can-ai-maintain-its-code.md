AI can read the repository, modify existing logic, run tests, and continue making corrections until all tests pass.

Does this mean that AI can already maintain code on its own?

"Modifying code" may simply be:

```text
New Requirement → Generate Diff → Test Passed
```

"Maintaining Software" also requires understanding existing requirements, identifying Change Drivers, preserving contracts, and knowing why a particular design boundary exists.

If these reasons are not preserved, AI can only infer the semantics from the current code. The inference of the previous Agent may become a fact accepted by the next Agent.

In this article, I discuss AI-maintained code, how reasoning biases gradually become entrenched, and why passing tests can still be accompanied by semantic drift.

Article: [Link to be added after publication]

In your opinion, what additional information, beyond code and tests, does AI need to access over the long term to truly maintain software?
