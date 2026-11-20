![](bbox=[0.19, 0.11, 0.84, 0.36])

**Figure 7.3:** Without autoscaling, inference systems waste resources during traffic lulls and miss SLAs during traffic spikes.

![](bbox=[0.19, 0.47, 0.84, 0.72])

**Figure 7.4:** A strong autoscaling system for inference matches resources to demand.

Autoscaling systems use Kubernetes, an open-source container orchestration system, along with a cluster-level system for provisioning and deallocating compute. Kubernetes can run one or more replicas of a model container, each on its own instance. An instance includes the GPUs and other hardware resources that the container requires.