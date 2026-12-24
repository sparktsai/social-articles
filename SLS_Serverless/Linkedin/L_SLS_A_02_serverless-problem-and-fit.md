# Serverless Did Not Begin with Lambda

![Serverless history and workload fit illustration](L_SLS_A_02_serverless-problem-and-fit.png)

Many explanations of Serverless begin with AWS Lambda.

But Lambda is better understood as a product milestone that made a long-standing engineering problem easy to use.

The underlying question is:

> Why should computing resources remain allocated when there are no requests?

Traditional architecture ties an application to a server.

To keep a service available, the team provisions machines, runtimes, capacity, and networking in advance. When traffic rises, the system must scale. When traffic falls, the system must shrink. This works well for stable workloads, but it creates two recurring problems for intermittent or unpredictable work:

- resources remain idle while capacity is reserved for a possible peak;
- scaling may arrive too late when the peak actually occurs.

The Serverless abstraction is:

```text
The lifecycle of an application
does not have to equal
the lifecycle of a continuously owned server
```

The path did not begin in 2014.

Google App Engine provided a managed application platform in 2008. Ken Fromm's 2012 article helped make “Serverless” an early public concept. AWS Lambda, introduced in 2014, brought event-triggered function execution and usage-based billing into a mainstream cloud product.

That is why Serverless does not have one inventor who can represent its complete history. It formed through the convergence of managed platforms, cloud computing, event-driven systems, and resource-efficiency concerns.

## What is it a good fit for?

Workloads worth evaluating usually have several of these characteristics:

- requests or events are not continuous;
- the work can be divided into clear execution units;
- the platform can handle scaling and isolation;
- the team would rather manage business behavior than operating systems and capacity;
- usage and cost need a more direct relationship.

Webhooks, file processing, scheduled jobs, message consumers, IoT events, and APIs with highly variable traffic are common candidates.

But “Serverless” does not mean “always cheaper.” Long-running workloads, stable high utilization, strict low-latency requirements, resident memory, or specialized GPUs may be better suited to containers, VMs, or hybrid architectures.

The real architecture question is not the name of the technology. It is the workload comparison:

```text
Resources provisioned in advance
vs.
Resources started when demand occurs
```

That is why the history of Serverless matters in the AI era. It was not a fashionable label added to an existing system. It began with a resource problem, then became a new abstraction, architecture, and product category.

References: [AWS Lambda announcement](https://aws.amazon.com/jp/about-aws/whats-new/2014/11/13/introducing-aws-lambda/) and [Serverless Computing: Economic and Architectural Impact](https://doi.org/10.1145/3106237.3117767).

#Serverless #CloudComputing #CloudArchitecture #SoftwareArchitecture #AIEngineering
