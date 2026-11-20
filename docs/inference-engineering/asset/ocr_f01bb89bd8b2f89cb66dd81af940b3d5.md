You should know your:

+   • **Model requirements:** Which model(s) do you need to run inference on?
+   • **Application interface:** How will inputs be delivered to the model, and how is the output expected to be formatted?
+   • **Latency budget:** End-to-end, how fast does your product need to respond to a user action?
+   • **Unit economics:** What does it make sense to spend on a per-request, per-user, or per-month basis?
+   • **Usage patterns:** How many concurrent users are you serving, and is there any pattern to their usage (e.g., more activity during business hours)?

Early on in building an AI product, the answers to these questions may not be clear. At this early stage, it's often better to use off-the-shelf APIs whenever possible rather than investing in dedicated inference. As the product scales, requirements become clear and inference engineering becomes a worthwhile pursuit.

# ## 1.1 Scale and Specialization

There are two ways that you can add AI models to your product:

+   • **Shared inference:** Send your traffic to a public API endpoint for a given model and pay per million tokens or some other consumption-based metric.
+   • **Dedicated deployments:** Rent GPUs and set up an inference service exclusively for your application, paying per hour of GPU time (or purchase and install GPUs on-premises).

Shared versus dedicated inference is not exactly the same conversation as closed versus open models – there are plenty of shared endpoints for open models and many model labs offer large customers some kind of dedicated setup for their closed models. However, one of the key motivations for adopting open models is that it unlocks unrestricted dedicated inference.