# Observability

**Understanding Observability :** 
Observability setup help us get info about the internal state of a system. 
System (Application + Infrastructure + Networking). It’s like having a detailed map and tools requried to explore and diagnose issues. Also help understand why is a system in that particular state. Can also help fixing these issues. 

**Ex:** -  With Observability we can se -> What's the disk utilization on a particular Node Over the Kubernetes cluster in last 24 hours. Cause we need to understand if the disk utilization is 100% at any point of time? or is the disk under utilized?   
- CPU utilization of a particular node in Kubernetes cluster. Same with the memory, memory leak.
- Let's say, out of 1000 api calls/requests, how many were success/failure ?, if failed it will help understand why did the request fail, in that part of the application is the request failing.


**The Three Pillars of Observabilities are:**
- Metrix
- Logging
- Traces

<img width="1280" height="1664" alt="Introduction-to-Observability" src="https://github.com/user-attachments/assets/cfbb0dfe-cbf3-44c0-8659-5582917a71cf" />

- **Monitoring**(Metrics): involves tracking system metrics like CPU usage, memory usage, and network performance. Provides alerts based on predefined thresholds and conditions

`Monitoring tells us what is happening.`
- **Logging**(Logs): involves the collection of log data from various components of a system.

`Logging explains why it is happening.`
- **Tracing**(Traces): involves tracking the flow of a request or transaction as it moves through different services and components within a system.

`Tracing shows how it is happening.`
____________

### Why Monitoring?
Monitoring helps us keep an eye on our systems to ensure they are working properly.

**Perpose**: maintaining the health, performance, and security of IT environments.

It enables early detection of issues, ensuring that they can be addressed before causing significant downtime or data loss.
We use monitoring to: Detect Problems Early, Measure Performance and Ensure Availability
____________________

### Why Observability?
Observability helps us understand why our systems are behaving the way they are.

It’s like having a detailed map and tools to explore and diagnose issues.

We use observability to: Diagnose Issues, Understand Behavior and Improve Systems









Tools and Implementation: 
EXP--------------
