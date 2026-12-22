# Using a Skill to Evaluate Whether neeFactory Should Use Serverless

![Evidence-driven Serverless architecture evaluation workflow](X_SLS_P_01_04_skill-for-serverless-efficiency.png)

“Should this system use Serverless?” is not a yes-or-no question that an AI should answer from a keyword.

It needs an evaluation workflow:

```text
System Discovery
        ↓
Workload Characterization
        ↓
Current Baseline
        ↓
Serverless / Hybrid Alternative
        ↓
Scenario Simulation
        ↓
Benchmark
        ↓
Evidence-based Report
```

The Skill should inspect evidence such as:

- source code and deployment configuration
- data flows and service dependencies
- runtime logs and resource metrics
- traffic patterns, latency, failures, and cost

For a system such as neeFactory, the comparison might include:

```text
Fixed VM / Container
vs.
On-demand Function / Managed Service
vs.
Hybrid Architecture
```

Without runtime evidence, AI can provide a conditional estimate, not a definitive conclusion. The best answer may be a hybrid: keep stable, resource-intensive workloads on containers while moving bursty, event-driven, or low-utilization components to managed services.

The important question is not “Can AI say Serverless?”

It is “Can the Skill produce a fair comparison with traceable evidence?”
