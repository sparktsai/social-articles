# If We Want to Evaluate neeFactory for Serverless, What Should the AI Skill Do?

![Architecture trade-off and resource efficiency assessment illustration](L_SLS_A_05_skill-for-serverless-efficiency.png)

“Which is more resource-efficient: using Serverless or not using Serverless?”

This sounds like a request for an architecture recommendation, but it actually contains several different questions:

- How does the system work today?
- How will its workload change?
- Which components are suitable for on-demand execution?
- Can the differences in resources, cost, latency, and operations be verified?

I would therefore design this as a read-only **Architecture Resource Efficiency Assessment Skill**, not as a prompt that simply says, “Recommend Serverless.”

## The Skill's analysis flow

```text
System Discovery
        ↓
Workload Characterization
        ↓
Current Baseline Model
        ↓
Serverless / Hybrid Alternative Model
        ↓
Scenario Simulation
        ↓
Benchmark and Validation
        ↓
Resource Efficiency Report
```

The first step is not counting functions. It is collecting evidence: SRS, SDS, source code, deployment configuration, database schema, runtime logs, resource metrics, task volume, and business forecasts.

The second step is to separate the unfamiliar system into different workloads rather than applying one architecture label to the entire product.

As a hypothetical neeFactory case, document generation might be intermittent; a workflow might involve long-running state; quality checks might be triggered by a task; reports might run daily or weekly; LLM calls might be affected by network waits and external costs; and a local model might require a resident GPU. These components should not be hidden behind one answer about whether Serverless is “suitable.”

Only then should the Skill create comparison models:

```text
Fixed VM / Container configuration
vs.
On-demand Function / Managed Service
vs.
Hybrid architecture with a persistent core
```

The models should include request volume, execution time, memory, concurrency, cold starts, database, network, LLM, storage, and observability costs.

Without runtime metrics, AI can produce conditional estimates or scenario simulations, but it must not present them as actual savings.

For example, a task that runs 100 times per day for 60 seconds with 2 GB of memory may have a very different **allocation time** from a fixed instance that holds 2 GB all day. That is only an illustration of resource allocation. It is not the same as actual memory consumption or the final bill. Initialization, databases, network traffic, retries, concurrency, and external AI costs can all change the result.

## What should the Skill produce?

It should not output only a single score. It should preserve:

- the analysis scope and evidence sources;
- component and workload classification;
- the current baseline and alternative models;
- the assumptions and uncertainties behind each model;
- comparisons of resources, cost, performance, reliability, and operations;
- which conclusions are static inferences;
- which conclusions are supported by benchmarks;
- the reasons for adoption, rejection, or staged experimentation.

Most importantly, the Skill must be able to say:

> There is not enough evidence to determine this yet.

For an unfamiliar system, that is not a failure. It is more valuable than pretending to be precise.

The Skill's responsibility is to create reviewable comparison evidence. It is not to make an irreversible deployment decision, and it should not split every service into functions simply because Serverless looks modern.

A mature result might be: document processing runs on demand, the workflow retains durable state, the core API remains containerized, the database keeps its current model, and benchmark data determines the next step.

That answer does not simply say “use Serverless,” but it is closer to a real engineering decision.

#Serverless #AIEngineering #SoftwareArchitecture #ArchitectureDecision #neeFactory
