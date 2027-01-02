# What Is Serverless? A Concept and Architecture Primer

*A practical introduction to Serverless, its main architectural building blocks, and the responsibility boundary it changes.*

![Serverless on-demand execution compared with fixed capacity](M_SLS_A_01_serverless-for-the-ai-era.png)

*Illustration created for this series. It contrasts continuously reserved capacity with execution resources allocated around demand.*

> Serverless is a cloud architecture and operating model in which the platform manages more of the execution environment while the application expresses behavior, events, data, and service boundaries.

The name creates the wrong first question.

When someone hears “Serverless,” they often ask: if there is no server, where does the program run?

The answer is that the servers are still there. Every application still needs compute, memory, networking, storage, and a runtime. What changes is the boundary of responsibility between the application team and the platform.

That boundary is the useful definition of Serverless.

## The hidden problem is continuous ownership

A traditional server-based application usually begins with a capacity decision. The team reserves machines, configures a runtime, deploys the application, and keeps enough capacity available for expected demand.

This model is reasonable when the workload is stable or when the team needs direct control. But it creates a structural coupling:

```text
The application must exist
        ↓
The underlying capacity remains available
```

If demand is low, some of that capacity may be idle. If demand suddenly increases, the team must scale quickly enough to keep up. The team also owns more of the operating system, runtime, patching, monitoring, deployment, and capacity lifecycle.

Serverless separates these two lifecycles more aggressively:

```text
An event, request, or schedule arrives
        ↓
The platform allocates execution resources
        ↓
The execution completes and capacity can be released
```

The application still runs on infrastructure. The application team simply does not have to operate every machine as a continuously held application resource.

![Fixed capacity compared with on-demand execution](M_SLS_A_01_serverless-capacity-model.png)

*Capacity model: the important change is when resources are allocated, not whether infrastructure exists.*

## The Serverless architecture has a recognizable shape

Serverless is not a programming language and does not introduce a universal syntax. Python, JavaScript, Java, and other runtimes can implement Serverless workloads.

At a conceptual level, a Serverless architecture usually has five parts:

1. An event, request, or schedule that starts work.
2. On-demand compute, such as a function or managed container execution.
3. Managed capabilities for storage, databases, messaging, APIs, or workflows.
4. Identity and permissions that define what each execution can access.
5. Observability and cost controls that make the distributed system measurable.

The shape can be summarized as:

```text
Event, request, or schedule
        ↓
On-demand compute
        ↓
Managed data, messaging, storage, or workflow services
        ↘
   Identity, observability, and cost controls
```

It is also broader than Function as a Service. FaaS is an important implementation pattern, but Serverless can include managed APIs, storage, messaging, databases, workflow engines, and managed container runtimes.

The common idea is that the platform manages more of the underlying resource lifecycle and exposes a capability that the application can use on demand.

This is why “Serverless application” does not tell us enough about the architecture. We still need to ask:

- What event or request starts the work?
- Where is state stored?
- How are retries and duplicate events handled?
- What permissions does the execution receive?
- What happens when a timeout or concurrency limit is reached?
- How will the team observe a distributed execution?

Serverless changes the infrastructure boundary. It does not remove the need for architectural decisions.

## What problem does it solve?

Serverless is especially useful when the workload is intermittent, bursty, event-driven, or easy to separate into independent execution units.

Examples include:

- APIs with irregular traffic;
- webhooks and message consumers;
- scheduled jobs and batch processing;
- file conversion after an upload;
- image resizing or metadata extraction;
- IoT events and data pipeline stages;
- early products whose stable demand is not yet known.

In these cases, the team may value the ability to allocate capacity around actual demand instead of keeping a large amount of capacity ready at all times. The platform can also reduce the amount of infrastructure work the application team must perform directly.

That does not automatically make the system cheaper. A Serverless cost model depends on invocation volume, execution duration, memory allocation, data transfer, managed-service usage, retries, and traffic shape. A sudden surge can produce a different kind of cost surprise than idle servers.

## What does Serverless not solve?

Long-running jobs, consistently high utilization, extremely strict latency requirements, resident-memory workloads, specialized hardware, and systems that require extensive runtime control may be better served by virtual machines, containers, dedicated clusters, or a hybrid design.

Even a good Serverless fit introduces its own boundaries:

- cold starts can affect first-request latency;
- timeouts constrain execution design;
- concurrency can create downstream pressure;
- retries require idempotent behavior;
- distributed tracing becomes more important;
- provider-specific services can increase dependency;
- cost becomes harder to predict without representative measurements.

The decision is therefore not “Serverless or no Serverless” in the abstract. It is a workload decision.

## A more useful question

Instead of asking whether Serverless is better than servers, ask:

> Is this workload worth handing more resource provisioning and infrastructure lifecycle responsibility to the platform?

That question makes the trade-off visible. The benefit is not the disappearance of infrastructure. The benefit is a different allocation of responsibility that may fit the workload more closely.

Serverless is best understood as demand-shaped computing combined with a platform-managed responsibility boundary. Once that is clear, the architecture can be evaluated with ordinary engineering criteria: latency, reliability, state, security, operational capability, portability, and measured cost.

## Sources

- [AWS: What is Serverless Computing?](https://aws.amazon.com/what-is/serverless-computing/)
- [AWS: Introducing AWS Lambda](https://aws.amazon.com/jp/about-aws/whats-new/2014/11/13/introducing-aws-lambda/)
- [Adzic and Chatley: Serverless Computing: Economic and Architectural Impact](https://doi.org/10.1145/3106237.3117767)
