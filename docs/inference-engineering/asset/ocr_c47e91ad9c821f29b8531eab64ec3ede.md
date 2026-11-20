each other. Like Kubernetes within a single cluster, multi-cloud capacity management must take a global view, enabling self-healing and global scheduling.

![](bbox=[0.188, 0.19, 0.843, 0.465])

Figure 7.11: A multi-cloud approach extends the idea of control and workload planes to a multi-cluster, multi-region system.

Running true multi-cloud inference unlocks:

+   - **Capacity:** Pool capacity from multiple providers for greater and more flexible GPU access.
+   - **Redundancy:** Split inference across providers for resiliency against outages.
+   - **Latency:** Run inference close to your end users to reduce network latency overhead.
+   - **Compliance:** Run inference in compliance with data sovereignty and other regulatory requirements.

Scaling from one cluster in one cloud to many clusters in many clouds requires a new coordination layer. A multi-cloud architecture contains:

+   - **Control plane:** Handles model deployment and global scaling decisions, receives real-time event streams.