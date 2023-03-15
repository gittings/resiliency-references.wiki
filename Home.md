Welcome to the resiliency-references wiki!

Summary: Creating a resilience practice for information technology is critical to ensure business continuity and minimize the impact of IT outages. It involves identifying critical IT services, determining the risks, developing a plan, testing the plan, and continuous improvement. By following these steps, organizations can create a resilient IT environment that can withstand disruptions and continue to deliver critical services to the business.This wiki is a placeholder to capture references which help provide education, clarity and opinions on the following resiliency topics. 

* Identify Critical IT Services
* Determine the Risks
* Test the Plan
* Continuous Improvement

Observability: 

[Advanced Multi-AZ Resilience Patterns](https://docs.aws.amazon.com/whitepapers/latest/advanced-multi-az-resilience-patterns/advanced-multi-az-resilience-patterns.html)
Many customers run their workloads in highly available, multi-Availability Zone (AZ) configurations. These architectures perform well during binary failure events, but often encounter problems with “gray” failures. The manifestations of this type of failure can be subtle, and defy quick and definitive detection. This paper provides guidance on how to instrument workloads to detect impact from gray failures that are isolated to a single Availability Zone, and then take action to mitigate that impact in the Availability Zone. 

Business metrics representing the ability of the workload to meet the defined SLO. 
We should have the ability to observe errors, availability, and latency from a workload from the client, local, and system's perspective. 

Testing: 

[Laurent Domb Library of Chaos](https://github.com/ldomb/ChaosEngineeringPublicStories/blob/main/README.md)

[Experimenting across AWS accounts](https://blog.domb.net/?p=2707)