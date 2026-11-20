Most AI products start with pay-per-token APIs because the tradeoffs make sense while looking for product-market fit or in the early stages of growth.

| Pros of shared inference | Cons of shared inference |
| :--- | :--- |
| Zero overhead, only pay for consumption | Cost scales linearly with usage |
| No cold start times, model is always available | Provider uptime caps product uptime, noisy neighbors |
| Minimal engineering work, just need an API key | No control over latency, model quality, or rate limits |

Over time, shifting AI products to dedicated deployments is essential for three reasons:

+   - **Scale:** You are processing enough volume of traffic that it's more economical to pay per GPU than per million tokens.
+   - **Specialization:** You are running a custom or fine-tuned model, or you have specific latency or uptime requirements.
+   - **Orchestration:** Your product relies on multiple models and multi-step pipelines and you need to minimize network latency and deployment complexity.

The switch to dedicated deployments puts you in charge of your own inference engineering. This gives you flexibility and control but adds to your engineering surface area and increases the floor of your monthly spend on inference. Only switch once there is a clear and immediate business need.

# 1.2 About Your App

Every inference engineering decision you make will be downstream of your use case.

Imagine a sports coach recruiting at a school. Which students would they want to talk to? It would depend entirely on which sport they're coaching – the basketball coach would want the tallest kids in the class, but the gymnastics coach would select among the shortest.